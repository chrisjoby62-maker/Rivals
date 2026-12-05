--[[
    RoChess PRO  |  Engine + GUI for your modded RoChess
    -----------------------------------------------------
    Put in a LocalScript (StarterPlayerScripts) in your own modded place.

    FEATURES
      * Built-in chess engine (alpha-beta, quiescence, move ordering)
      * Best move suggestion, Play Best, Auto Play
      * Depth slider, human-like delay, side select
      * Eval bar, nodes/time stats, move log, FEN box, copy FEN
      * Hotkeys:  RightShift = hide/show   P = play best   Q = auto play on/off

    IMPORTANT - HOOK THE ADAPTER (below)
      Every chess game stores its board / sends moves differently.
      Edit the three functions in the ADAPTER section to match your RoChess:
        Adapter.GetFEN()      -> FEN string of the current position
        Adapter.GetMySide()   -> "w" or "b" (or nil to use the Side setting)
        Adapter.SendMove(from, to, promo) -> e.g. ("e2","e4",nil)
]]

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")

local LocalPlayer = Players.LocalPlayer

----------------------------------------------------------------------
-- ADAPTER  (EDIT THIS TO MATCH YOUR GAME)
----------------------------------------------------------------------
local Adapter = {}

-- Default guess: a ValueBase called "FEN" somewhere in ReplicatedStorage / Workspace
function Adapter.GetFEN()
	for _, root in ipairs({ ReplicatedStorage, workspace }) do
		local v = root:FindFirstChild("FEN", true)
		if v and v:IsA("ValueBase") and type(v.Value) == "string" and #v.Value > 10 then
			return v.Value
		end
	end
	return nil
end

function Adapter.GetMySide()
	-- return "w" or "b" if your game exposes it, e.g.:
	-- return LocalPlayer:GetAttribute("Color") == "White" and "w" or "b"
	return nil
end

function Adapter.SendMove(from, to, promo)
	-- Default guess: a RemoteEvent named MakeMove / Move
	for _, name in ipairs({ "MakeMove", "Move", "PlayMove", "MovePiece" }) do
		local r = ReplicatedStorage:FindFirstChild(name, true)
		if r and r:IsA("RemoteEvent") then
			r:FireServer(from, to, promo)
			return true
		elseif r and r:IsA("RemoteFunction") then
			task.spawn(function() r:InvokeServer(from, to, promo) end)
			return true
		end
	end
	return false
end

----------------------------------------------------------------------
-- CHESS ENGINE
----------------------------------------------------------------------
local VALUE = { p = 100, n = 320, b = 330, r = 500, q = 900, k = 0 }
local MATE = 100000

local function isWhitePiece(p) return p ~= "" and p == p:upper() end

local function copyState(s)
	local b = table.create(64, "")
	for i = 0, 63 do b[i] = s.board[i] end
	return { board = b, turn = s.turn, castle = s.castle, ep = s.ep }
end

local function parseFEN(fen)
	local parts = string.split(fen, " ")
	local s = { board = {}, turn = parts[2] or "w", castle = parts[3] or "-", ep = -1 }
	for i = 0, 63 do s.board[i] = "" end
	local r, f = 0, 0
	for c in parts[1]:gmatch(".") do
		if c == "/" then r += 1; f = 0
		elseif c:match("%d") then f += tonumber(c)
		else s.board[r * 8 + f] = c; f += 1 end
	end
	if parts[4] and parts[4] ~= "-" then
		local file = parts[4]:byte(1) - 96
		local rank = tonumber(parts[4]:sub(2, 2))
		s.ep = (8 - rank) * 8 + (file - 1)
	end
	return s
end

local FILES = "abcdefgh"
local function sqName(sq) return FILES:sub(sq % 8 + 1, sq % 8 + 1) .. tostring(8 - sq // 8) end
local function nameSq(n) return (8 - tonumber(n:sub(2, 2))) * 8 + (n:byte(1) - 97) end

local function toFEN(s)
	local rows = {}
	for r = 0, 7 do
		local row, empty = "", 0
		for f = 0, 7 do
			local p = s.board[r * 8 + f]
			if p == "" then empty += 1
			else
				if empty > 0 then row ..= empty; empty = 0 end
				row ..= p
			end
		end
		if empty > 0 then row ..= empty end
		rows[#rows + 1] = row
	end
	return table.concat(rows, "/") .. " " .. s.turn .. " " .. (s.castle == "" and "-" or s.castle) .. " "
		.. (s.ep >= 0 and sqName(s.ep) or "-") .. " 0 1"
end

local KNIGHT = { { -2, -1 }, { -2, 1 }, { -1, -2 }, { -1, 2 }, { 1, -2 }, { 1, 2 }, { 2, -1 }, { 2, 1 } }
local KING = { { -1, -1 }, { -1, 0 }, { -1, 1 }, { 0, -1 }, { 0, 1 }, { 1, -1 }, { 1, 0 }, { 1, 1 } }
local DIAG = { { -1, -1 }, { -1, 1 }, { 1, -1 }, { 1, 1 } }
local ORTH = { { -1, 0 }, { 1, 0 }, { 0, -1 }, { 0, 1 } }

local function isAttacked(b, sq, byWhite)
	local r, f = sq // 8, sq % 8
	local pr = byWhite and r + 1 or r - 1
	if pr >= 0 and pr <= 7 then
		local pc = byWhite and "P" or "p"
		if f > 0 and b[pr * 8 + f - 1] == pc then return true end
		if f < 7 and b[pr * 8 + f + 1] == pc then return true end
	end
	local N, K = byWhite and "N" or "n", byWhite and "K" or "k"
	for _, d in ipairs(KNIGHT) do
		local rr, ff = r + d[1], f + d[2]
		if rr >= 0 and rr <= 7 and ff >= 0 and ff <= 7 and b[rr * 8 + ff] == N then return true end
	end
	for _, d in ipairs(KING) do
		local rr, ff = r + d[1], f + d[2]
		if rr >= 0 and rr <= 7 and ff >= 0 and ff <= 7 and b[rr * 8 + ff] == K then return true end
	end
	local B, R, Q = byWhite and "B" or "b", byWhite and "R" or "r", byWhite and "Q" or "q"
	for _, d in ipairs(DIAG) do
		local rr, ff = r + d[1], f + d[2]
		while rr >= 0 and rr <= 7 and ff >= 0 and ff <= 7 do
			local p = b[rr * 8 + ff]
			if p ~= "" then
				if p == B or p == Q then return true end
				break
			end
			rr += d[1]; ff += d[2]
		end
	end
	for _, d in ipairs(ORTH) do
		local rr, ff = r + d[1], f + d[2]
		while rr >= 0 and rr <= 7 and ff >= 0 and ff <= 7 do
			local p = b[rr * 8 + ff]
			if p ~= "" then
				if p == R or p == Q then return true end
				break
			end
			rr += d[1]; ff += d[2]
		end
	end
	return false
end

local function findKing(b, white)
	local k = white and "K" or "k"
	for i = 0, 63 do if b[i] == k then return i end end
	return -1
end

local function pseudoMoves(s)
	local b, white, out = s.board, s.turn == "w", {}
	local function add(from, to, extra)
		local m = { from = from, to = to }
		if extra then for k, v in pairs(extra) do m[k] = v end end
		out[#out + 1] = m
	end
	for from = 0, 63 do
		local p = b[from]
		if p ~= "" and isWhitePiece(p) == white then
			local t = p:lower()
			local r, f = from // 8, from % 8
			if t == "p" then
				local dir = white and -1 or 1
				local startR = white and 6 or 1
				local promoR = white and 0 or 7
				local nr = r + dir
				if nr >= 0 and nr <= 7 then
					local function pushTo(to, capture)
						if nr == promoR then
							for _, pr in ipairs({ "q", "r", "b", "n" }) do add(from, to, { promo = pr, cap = capture }) end
						else add(from, to, { cap = capture }) end
					end
					if b[nr * 8 + f] == "" then
						pushTo(nr * 8 + f, false)
						if r == startR and b[(r + 2 * dir) * 8 + f] == "" then
							add(from, (r + 2 * dir) * 8 + f, { double = true })
						end
					end
					for _, df in ipairs({ -1, 1 }) do
						local ff = f + df
						if ff >= 0 and ff <= 7 then
							local to = nr * 8 + ff
							local tp = b[to]
							if tp ~= "" and isWhitePiece(tp) ~= white then pushTo(to, true)
							elseif to == s.ep then add(from, to, { ep = true, cap = true }) end
						end
					end
				end
			elseif t == "n" or t == "k" then
				for _, d in ipairs(t == "n" and KNIGHT or KING) do
					local rr, ff = r + d[1], f + d[2]
					if rr >= 0 and rr <= 7 and ff >= 0 and ff <= 7 then
						local to = rr * 8 + ff
						local tp = b[to]
						if tp == "" then add(from, to)
						elseif isWhitePiece(tp) ~= white then add(from, to, { cap = true }) end
					end
				end
				if t == "k" then
					local base = white and 60 or 4
					if from == base and not isAttacked(b, from, not white) then
						local ks, qs = white and "K" or "k", white and "Q" or "q"
						local rook = white and "R" or "r"
						if s.castle:find(ks, 1, true) and b[base + 1] == "" and b[base + 2] == ""
							and b[base + 3] == rook
							and not isAttacked(b, base + 1, not white) and not isAttacked(b, base + 2, not white) then
							add(from, base + 2, { castle = "k" })
						end
						if s.castle:find(qs, 1, true) and b[base - 1] == "" and b[base - 2] == "" and b[base - 3] == ""
							and b[base - 4] == rook
							and not isAttacked(b, base - 1, not white) and not isAttacked(b, base - 2, not white) then
							add(from, base - 2, { castle = "q" })
						end
					end
				end
			else
				local dirs = {}
				if t == "b" or t == "q" then for _, d in ipairs(DIAG) do dirs[#dirs + 1] = d end end
				if t == "r" or t == "q" then for _, d in ipairs(ORTH) do dirs[#dirs + 1] = d end end
				for _, d in ipairs(dirs) do
					local rr, ff = r + d[1], f + d[2]
					while rr >= 0 and rr <= 7 and ff >= 0 and ff <= 7 do
						local to = rr * 8 + ff
						local tp = b[to]
						if tp == "" then add(from, to)
						else
							if isWhitePiece(tp) ~= white then add(from, to, { cap = true }) end
							break
						end
						rr += d[1]; ff += d[2]
					end
				end
			end
		end
	end
	return out
end

local function applyMove(s, m)
	local n = copyState(s)
	local b = n.board
	local p = b[m.from]
	local white = isWhitePiece(p)
	b[m.to] = p
	b[m.from] = ""
	if m.ep then b[m.to + (white and 8 or -8)] = "" end
	if m.promo then b[m.to] = white and m.promo:upper() or m.promo end
	if m.castle == "k" then b[m.to - 1] = b[m.to + 1]; b[m.to + 1] = ""
	elseif m.castle == "q" then b[m.to + 1] = b[m.to - 2]; b[m.to - 2] = "" end
	n.ep = m.double and (m.from + m.to) // 2 or -1
	local c = n.castle
	local function strip(chars) c = c:gsub("[" .. chars .. "]", "") end
	if m.from == 60 or m.to == 60 then strip("KQ") end
	if m.from == 4 or m.to == 4 then strip("kq") end
	if m.from == 63 or m.to == 63 then strip("K") end
	if m.from == 56 or m.to == 56 then strip("Q") end
	if m.from == 7 or m.to == 7 then strip("k") end
	if m.from == 0 or m.to == 0 then strip("q") end
	n.castle = c == "" and "-" or c
	n.turn = white and "b" or "w"
	return n
end

local function legalMoves(s)
	local out, white = {}, s.turn == "w"
	for _, m in ipairs(pseudoMoves(s)) do
		local n = applyMove(s, m)
		local ks = findKing(n.board, white)
		if ks >= 0 and not isAttacked(n.board, ks, not white) then out[#out + 1] = m end
	end
	return out
end

local function inCheck(s)
	local white = s.turn == "w"
	local ks = findKing(s.board, white)
	return ks >= 0 and isAttacked(s.board, ks, not white)
end

-- evaluation (centipawns, side-to-move perspective)
local function evaluate(s)
	local score = 0
	local b = s.board
	for i = 0, 63 do
		local p = b[i]
		if p ~= "" then
			local t = p:lower()
			local r, f = i // 8, i % 8
			local white = isWhitePiece(p)
			local v = VALUE[t]
			local centre = 7 - (math.abs(r - 3.5) + math.abs(f - 3.5)) -- 1..7
			if t == "p" then
				v += (white and (6 - r) or (r - 1)) * 6
				if f >= 2 and f <= 5 then v += centre end
			elseif t == "n" or t == "b" then
				v += centre * 5
			elseif t == "q" then
				v += centre
			elseif t == "k" then
				-- prefer castled / back rank in middlegame
				local back = white and r == 7 or (not white and r == 0)
				if back then v += 12 end
			end
			score += white and v or -v
		end
	end
	return s.turn == "w" and score or -score
end

local Engine = { token = 0, nodes = 0 }

local function orderMoves(s, moves)
	local b = s.board
	for _, m in ipairs(moves) do
		local sc = 0
		local victim = b[m.to]
		if victim ~= "" then sc += VALUE[victim:lower()] * 10 - VALUE[b[m.from]:lower()] end
		if m.ep then sc += 900 end
		if m.promo then sc += 800 end
		if m.castle then sc += 30 end
		m.sc = sc
	end
	table.sort(moves, function(a, c) return a.sc > c.sc end)
end

local function checkYield(token)
	Engine.nodes += 1
	if Engine.nodes % 1500 == 0 then task.wait() end
	return token ~= Engine.token
end

local function quiesce(s, alpha, beta, token, qd)
	if checkYield(token) then return 0 end
	local stand = evaluate(s)
	if stand >= beta then return beta end
	if stand > alpha then alpha = stand end
	if qd <= 0 then return alpha end
	local moves = {}
	for _, m in ipairs(legalMoves(s)) do
		if m.cap or m.promo then moves[#moves + 1] = m end
	end
	orderMoves(s, moves)
	for _, m in ipairs(moves) do
		local sc = -quiesce(applyMove(s, m), -beta, -alpha, token, qd - 1)
		if sc >= beta then return beta end
		if sc > alpha then alpha = sc end
	end
	return alpha
end

local function negamax(s, depth, alpha, beta, ply, token)
	if checkYield(token) then return 0 end
	if depth <= 0 then return quiesce(s, alpha, beta, token, 4) end
	local moves = legalMoves(s)
	if #moves == 0 then
		return inCheck(s) and (-MATE + ply) or 0
	end
	orderMoves(s, moves)
	for _, m in ipairs(moves) do
		local sc = -negamax(applyMove(s, m), depth - 1, -beta, -alpha, ply + 1, token)
		if sc >= beta then return beta end
		if sc > alpha then alpha = sc end
	end
	return alpha
end

-- returns best move, score (cp, side-to-move perspective), nodes, seconds
function Engine.search(s, depth)
	Engine.token += 1
	local token = Engine.token
	Engine.nodes = 0
	local t0 = os.clock()
	local moves = legalMoves(s)
	if #moves == 0 then return nil, inCheck(s) and -MATE or 0, 0, 0 end
	orderMoves(s, moves)
	local best, bestScore = moves[1], -math.huge
	local alpha = -math.huge
	for _, m in ipairs(moves) do
		local sc = -negamax(applyMove(s, m), depth - 1, -math.huge, -alpha, 1, token)
		if token ~= Engine.token then return nil end
		if sc > bestScore then bestScore = sc; best = m end
		if sc > alpha then alpha = sc end
	end
	return best, bestScore, Engine.nodes, os.clock() - t0
end

function Engine.cancel() Engine.token += 1 end

local function moveText(m)
	return sqName(m.from) .. sqName(m.to) .. (m.promo or "")
end

----------------------------------------------------------------------
-- SETTINGS
----------------------------------------------------------------------
local Settings = {
	Depth = 3,
	AutoPlay = false,
	AutoSuggest = true,
	Humanize = true,
	DelayMin = 0.6,
	DelayMax = 1.8,
	Side = "Auto", -- Auto / White / Black
	Sounds = false,
}

----------------------------------------------------------------------
-- GUI
----------------------------------------------------------------------
local YELLOW = Color3.fromRGB(255, 196, 0)
local BLACK = Color3.fromRGB(10, 10, 10)
local PANEL = Color3.fromRGB(22, 22, 22)
local PANEL2 = Color3.fromRGB(34, 34, 34)
local WHITE = Color3.fromRGB(245, 245, 245)
local MUTED = Color3.fromRGB(150, 150, 150)

local FONT_BOLD = Enum.Font.GothamBold
local FONT = Enum.Font.Gotham
local FONT_SEMI = Enum.Font.GothamMedium

local guiParent = (gethui and gethui()) or LocalPlayer:WaitForChild("PlayerGui")
local old = guiParent:FindFirstChild("RoChessPro")
if old then old:Destroy() end

local Screen = Instance.new("ScreenGui")
Screen.Name = "RoChessPro"
Screen.ResetOnSpawn = false
Screen.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
Screen.Parent = guiParent

local function new(class, props, parent)
	local o = Instance.new(class)
	for k, v in pairs(props) do o[k] = v end
	if parent then o.Parent = parent end
	return o
end

local function corner(o, r) new("UICorner", { CornerRadius = UDim.new(0, r or 8) }, o) end
local function stroke(o, c, t) return new("UIStroke", { Color = c or YELLOW, Thickness = t or 1, ApplyStrokeMode = Enum.ApplyStrokeMode.Border }, o) end

local Main = new("Frame", {
	Name = "Main", Size = UDim2.fromOffset(370, 470), Position = UDim2.new(0.5, -185, 0.5, -235),
	BackgroundColor3 = BLACK, BorderSizePixel = 0, Active = true,
}, Screen)
corner(Main, 14)
stroke(Main, YELLOW, 2)

-- title bar
local Title = new("Frame", { Size = UDim2.new(1, 0, 0, 46), BackgroundColor3 = PANEL, BorderSizePixel = 0 }, Main)
corner(Title, 14)
new("Frame", { Size = UDim2.new(1, 0, 0, 14), Position = UDim2.new(0, 0, 1, -14), BackgroundColor3 = PANEL, BorderSizePixel = 0 }, Title)
new("Frame", { Size = UDim2.new(0, 4, 0, 24), Position = UDim2.new(0, 14, 0.5, -12), BackgroundColor3 = YELLOW, BorderSizePixel = 0 }, Title)
new("TextLabel", {
	Text = "ROCHESS  PRO", Font = FONT_BOLD, TextSize = 19, TextColor3 = WHITE, BackgroundTransparency = 1,
	Position = UDim2.fromOffset(26, 0), Size = UDim2.new(1, -120, 1, 0), TextXAlignment = Enum.TextXAlignment.Left,
}, Title)
local statusDot = new("Frame", { Size = UDim2.fromOffset(9, 9), Position = UDim2.new(1, -86, 0.5, -4), BackgroundColor3 = MUTED, BorderSizePixel = 0 }, Title)
corner(statusDot, 5)
local Close = new("TextButton", {
	Text = "X", Font = FONT_BOLD, TextSize = 14, TextColor3 = BLACK, BackgroundColor3 = YELLOW,
	Size = UDim2.fromOffset(28, 28), Position = UDim2.new(1, -40, 0.5, -14), AutoButtonColor = false,
}, Title)
corner(Close, 8)
local Mini = new("TextButton", {
	Text = "-", Font = FONT_BOLD, TextSize = 18, TextColor3 = YELLOW, BackgroundColor3 = PANEL2,
	Size = UDim2.fromOffset(28, 28), Position = UDim2.new(1, -72, 0.5, -14), AutoButtonColor = false,
}, Title)
corner(Mini, 8)
statusDot.Position = UDim2.new(1, -92, 0.5, -4)

-- dragging
do
	local dragging, dragStart, startPos
	Title.InputBegan:Connect(function(i)
		if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
			dragging, dragStart, startPos = true, i.Position, Main.Position
			i.Changed:Connect(function() if i.UserInputState == Enum.UserInputState.End then dragging = false end end)
		end
	end)
	UIS.InputChanged:Connect(function(i)
		if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
			local d = i.Position - dragStart
			Main.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X, startPos.Y.Scale, startPos.Y.Offset + d.Y)
		end
	end)
end

-- tabs
local TabBar = new("Frame", { Position = UDim2.fromOffset(12, 56), Size = UDim2.new(1, -24, 0, 34), BackgroundTransparency = 1 }, Main)
new("UIListLayout", { FillDirection = Enum.FillDirection.Horizontal, Padding = UDim.new(0, 6) }, TabBar)
local Pages, TabButtons = {}, {}

local function makePage(name)
	local p = new("ScrollingFrame", {
		Name = name, Position = UDim2.fromOffset(12, 98), Size = UDim2.new(1, -24, 1, -110),
		BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 3, ScrollBarImageColor3 = YELLOW,
		CanvasSize = UDim2.new(), AutomaticCanvasSize = Enum.AutomaticSize.Y, Visible = false,
	}, Main)
	new("UIListLayout", { Padding = UDim.new(0, 8), SortOrder = Enum.SortOrder.LayoutOrder }, p)
	new("UIPadding", { PaddingRight = UDim.new(0, 6) }, p)
	Pages[name] = p
	return p
end

local function selectTab(name)
	for n, p in pairs(Pages) do p.Visible = (n == name) end
	for n, b in pairs(TabButtons) do
		local on = n == name
		b.BackgroundColor3 = on and YELLOW or PANEL2
		b.TextColor3 = on and BLACK or WHITE
	end
end

local function makeTab(name)
	local b = new("TextButton", {
		Text = name, Font = FONT_BOLD, TextSize = 13, BackgroundColor3 = PANEL2, TextColor3 = WHITE,
		Size = UDim2.new(0.25, -5, 1, 0), AutoButtonColor = false,
	}, TabBar)
	corner(b, 8)
	TabButtons[name] = b
	b.MouseButton1Click:Connect(function() selectTab(name) end)
	return makePage(name)
end

-- widgets
local order = 0
local function nextOrder() order += 1; return order end

local function section(page, text)
	new("TextLabel", {
		Text = string.upper(text), Font = FONT_BOLD, TextSize = 11, TextColor3 = YELLOW, BackgroundTransparency = 1,
		Size = UDim2.new(1, 0, 0, 16), TextXAlignment = Enum.TextXAlignment.Left, LayoutOrder = nextOrder(),
	}, page)
end

local function card(page, h)
	local f = new("Frame", { Size = UDim2.new(1, 0, 0, h or 40), BackgroundColor3 = PANEL, BorderSizePixel = 0, LayoutOrder = nextOrder() }, page)
	corner(f, 10)
	stroke(f, PANEL2, 1)
	return f
end

local function toggle(page, text, key, default, callback)
	local c = card(page, 40)
	new("TextLabel", {
		Text = text, Font = FONT_SEMI, TextSize = 14, TextColor3 = WHITE, BackgroundTransparency = 1,
		Position = UDim2.fromOffset(12, 0), Size = UDim2.new(1, -70, 1, 0), TextXAlignment = Enum.TextXAlignment.Left,
	}, c)
	local sw = new("TextButton", { Text = "", Size = UDim2.fromOffset(44, 22), Position = UDim2.new(1, -56, 0.5, -11), AutoButtonColor = false, BackgroundColor3 = PANEL2 }, c)
	corner(sw, 11)
	local knob = new("Frame", { Size = UDim2.fromOffset(16, 16), Position = UDim2.fromOffset(3, 3), BackgroundColor3 = WHITE, BorderSizePixel = 0 }, sw)
	corner(knob, 8)
	local function render(v)
		TweenService:Create(sw, TweenInfo.new(0.15), { BackgroundColor3 = v and YELLOW or PANEL2 }):Play()
		TweenService:Create(knob, TweenInfo.new(0.15), {
			Position = v and UDim2.fromOffset(25, 3) or UDim2.fromOffset(3, 3),
			BackgroundColor3 = v and BLACK or WHITE,
		}):Play()
	end
	Settings[key] = default
	render(default)
	local api = {}
	function api.set(v) Settings[key] = v; render(v); if callback then callback(v) end end
	sw.MouseButton1Click:Connect(function() api.set(not Settings[key]) end)
	return api
end

local function slider(page, text, key, min, max, default, step, fmt, callback)
	local c = card(page, 56)
	local lbl = new("TextLabel", {
		Text = text, Font = FONT_SEMI, TextSize = 14, TextColor3 = WHITE, BackgroundTransparency = 1,
		Position = UDim2.fromOffset(12, 6), Size = UDim2.new(1, -90, 0, 18), TextXAlignment = Enum.TextXAlignment.Left,
	}, c)
	local val = new("TextLabel", {
		Font = FONT_BOLD, TextSize = 14, TextColor3 = YELLOW, BackgroundTransparency = 1,
		Position = UDim2.new(1, -80, 0, 6), Size = UDim2.fromOffset(68, 18), TextXAlignment = Enum.TextXAlignment.Right,
	}, c)
	local bar = new("TextButton", { Text = "", AutoButtonColor = false, Position = UDim2.fromOffset(12, 36), Size = UDim2.new(1, -24, 0, 6), BackgroundColor3 = PANEL2 }, c)
	corner(bar, 3)
	local fill = new("Frame", { Size = UDim2.new(0, 0, 1, 0), BackgroundColor3 = YELLOW, BorderSizePixel = 0 }, bar)
	corner(fill, 3)
	local function set(v)
		v = math.clamp(math.round(v / step) * step, min, max)
		Settings[key] = v
		fill.Size = UDim2.new((v - min) / (max - min), 0, 1, 0)
		val.Text = string.format(fmt or "%d", v)
		if callback then callback(v) end
	end
	set(default)
	local dragging = false
	local function fromInput(x) set(min + (max - min) * math.clamp((x - bar.AbsolutePosition.X) / bar.AbsoluteSize.X, 0, 1)) end
	bar.InputBegan:Connect(function(i)
		if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
			dragging = true; fromInput(i.Position.X)
		end
	end)
	UIS.InputChanged:Connect(function(i)
		if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then fromInput(i.Position.X) end
	end)
	UIS.InputEnded:Connect(function(i)
		if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then dragging = false end
	end)
end

local function button(page, text, callback, filled)
	local b = new("TextButton", {
		Text = text, Font = FONT_BOLD, TextSize = 14, AutoButtonColor = false,
		BackgroundColor3 = filled and YELLOW or PANEL, TextColor3 = filled and BLACK or YELLOW,
		Size = UDim2.new(1, 0, 0, 40), LayoutOrder = nextOrder(),
	}, page)
	corner(b, 10)
	if not filled then stroke(b, YELLOW, 1) end
	b.MouseEnter:Connect(function() TweenService:Create(b, TweenInfo.new(0.12), { BackgroundColor3 = filled and Color3.fromRGB(255, 215, 70) or PANEL2 }):Play() end)
	b.MouseLeave:Connect(function() TweenService:Create(b, TweenInfo.new(0.12), { BackgroundColor3 = filled and YELLOW or PANEL }):Play() end)
	b.MouseButton1Click:Connect(callback)
	return b
end

local function chooser(page, text, key, options, default)
	local c = card(page, 40)
	new("TextLabel", {
		Text = text, Font = FONT_SEMI, TextSize = 14, TextColor3 = WHITE, BackgroundTransparency = 1,
		Position = UDim2.fromOffset(12, 0), Size = UDim2.new(0.4, 0, 1, 0), TextXAlignment = Enum.TextXAlignment.Left,
	}, c)
	local holder = new("Frame", { Position = UDim2.new(0.4, 0, 0.5, -14), Size = UDim2.new(0.6, -10, 0, 28), BackgroundTransparency = 1 }, c)
	new("UIListLayout", { FillDirection = Enum.FillDirection.Horizontal, Padding = UDim.new(0, 4) }, holder)
	local btns = {}
	local function render()
		for o, b in pairs(btns) do
			local on = Settings[key] == o
			b.BackgroundColor3 = on and YELLOW or PANEL2
			b.TextColor3 = on and BLACK or WHITE
		end
	end
	Settings[key] = default
	for _, o in ipairs(options) do
		local b = new("TextButton", {
			Text = o, Font = FONT_BOLD, TextSize = 11, AutoButtonColor = false,
			Size = UDim2.new(1 / #options, -4, 1, 0), BackgroundColor3 = PANEL2, TextColor3 = WHITE,
		}, holder)
		corner(b, 6)
		btns[o] = b
		b.MouseButton1Click:Connect(function() Settings[key] = o; render() end)
	end
	render()
end

-- toast
local Toast = new("TextLabel", {
	Text = "", Font = FONT_BOLD, TextSize = 13, TextColor3 = BLACK, BackgroundColor3 = YELLOW,
	Size = UDim2.fromOffset(260, 32), Position = UDim2.new(0.5, -130, 1, -60), Visible = false, BorderSizePixel = 0,
}, Screen)
corner(Toast, 16)
local toastId = 0
local function notify(text)
	toastId += 1
	local id = toastId
	Toast.Text = text
	Toast.Visible = true
	task.delay(2.2, function() if id == toastId then Toast.Visible = false end end)
end

----------------------------------------------------------------------
-- PAGES
----------------------------------------------------------------------
local PageMain = makeTab("Main")
local PageEngine = makeTab("Engine")
local PageLog = makeTab("Log")
local PageInfo = makeTab("Info")

-- MAIN PAGE: best move display + eval bar
section(PageMain, "Best move")
local best = card(PageMain, 92)
local bestMove = new("TextLabel", {
	Text = "----", Font = FONT_BOLD, TextSize = 38, TextColor3 = YELLOW, BackgroundTransparency = 1,
	Position = UDim2.fromOffset(12, 6), Size = UDim2.new(1, -24, 0, 46), TextXAlignment = Enum.TextXAlignment.Left,
}, best)
local bestSub = new("TextLabel", {
	Text = "Waiting for a position...", Font = FONT, TextSize = 12, TextColor3 = MUTED, BackgroundTransparency = 1,
	Position = UDim2.fromOffset(12, 52), Size = UDim2.new(1, -24, 0, 16), TextXAlignment = Enum.TextXAlignment.Left,
}, best)
local evalBack = new("Frame", { Position = UDim2.fromOffset(12, 74), Size = UDim2.new(1, -24, 0, 8), BackgroundColor3 = BLACK, BorderSizePixel = 0 }, best)
corner(evalBack, 4)
local evalFill = new("Frame", { Size = UDim2.new(0.5, 0, 1, 0), BackgroundColor3 = WHITE, BorderSizePixel = 0 }, evalBack)
corner(evalFill, 4)
local evalLabel = new("TextLabel", {
	Text = "0.00", Font = FONT_BOLD, TextSize = 12, TextColor3 = WHITE, BackgroundTransparency = 1,
	Position = UDim2.new(1, -62, 0, 50), Size = UDim2.fromOffset(50, 18), TextXAlignment = Enum.TextXAlignment.Right,
}, best)

section(PageMain, "Controls")
local autoToggle -- forward
local analyzeNow, playBest -- forward

button(PageMain, "ANALYSE POSITION", function() analyzeNow(true) end, false)
button(PageMain, "PLAY BEST MOVE   [P]", function() playBest() end, true)
autoToggle = toggle(PageMain, "Auto Play   [Q]", "AutoPlay", false, function(v)
	statusDot.BackgroundColor3 = v and YELLOW or MUTED
	notify(v and "Auto Play ON" or "Auto Play OFF")
end)
toggle(PageMain, "Auto Suggest (analyse every turn)", "AutoSuggest", true)

-- ENGINE PAGE
section(PageEngine, "Strength")
slider(PageEngine, "Search depth", "Depth", 1, 5, 3, 1, "%d")
chooser(PageEngine, "My side", "Side", { "Auto", "White", "Black" }, "Auto")
section(PageEngine, "Human-like play")
toggle(PageEngine, "Humanize delay", "Humanize", true)
slider(PageEngine, "Min delay", "DelayMin", 0, 5, 0.6, 0.1, "%.1fs")
slider(PageEngine, "Max delay", "DelayMax", 0, 8, 1.8, 0.1, "%.1fs")
section(PageEngine, "Position")
local fenCard = card(PageEngine, 44)
local fenBox = new("TextBox", {
	Text = "", PlaceholderText = "Paste FEN to analyse...", Font = FONT, TextSize = 12, TextColor3 = WHITE,
	PlaceholderColor3 = MUTED, BackgroundTransparency = 1, ClearTextOnFocus = false, TextXAlignment = Enum.TextXAlignment.Left,
	Position = UDim2.fromOffset(12, 0), Size = UDim2.new(1, -24, 1, 0),
}, fenCard)
button(PageEngine, "ANALYSE PASTED FEN", function() analyzeNow(true, fenBox.Text) end, false)
button(PageEngine, "COPY CURRENT FEN", function()
	local fen = Adapter.GetFEN()
	if fen and setclipboard then setclipboard(fen); notify("FEN copied")
	elseif fen then fenBox.Text = fen; notify("FEN placed in box")
	else notify("No FEN available") end
end, false)

-- LOG PAGE
section(PageLog, "Move log")
local logCard = card(PageLog, 250)
local logText = new("TextLabel", {
	Text = "", Font = FONT, TextSize = 13, TextColor3 = WHITE, BackgroundTransparency = 1, TextWrapped = true,
	TextXAlignment = Enum.TextXAlignment.Left, TextYAlignment = Enum.TextYAlignment.Top,
	Position = UDim2.fromOffset(12, 8), Size = UDim2.new(1, -24, 1, -16), RichText = true,
}, logCard)
local logLines = {}
local function log(text)
	table.insert(logLines, 1, text)
	while #logLines > 14 do table.remove(logLines) end
	logText.Text = table.concat(logLines, "\n")
end
button(PageLog, "CLEAR LOG", function() logLines = {}; logText.Text = "" end, false)

-- INFO PAGE
section(PageInfo, "Stats")
local statsCard = card(PageInfo, 70)
local statsText = new("TextLabel", {
	Text = "Nodes: 0\nTime: 0.00s\nDepth: -", Font = FONT_SEMI, TextSize = 13, TextColor3 = WHITE, BackgroundTransparency = 1,
	TextXAlignment = Enum.TextXAlignment.Left, TextYAlignment = Enum.TextYAlignment.Top,
	Position = UDim2.fromOffset(12, 8), Size = UDim2.new(1, -24, 1, -16),
}, statsCard)
section(PageInfo, "Hotkeys")
local hk = card(PageInfo, 84)
new("TextLabel", {
	Text = "RightShift  -  hide / show window\nP  -  play best move\nQ  -  auto play on / off",
	Font = FONT_SEMI, TextSize = 13, TextColor3 = WHITE, BackgroundTransparency = 1,
	TextXAlignment = Enum.TextXAlignment.Left, TextYAlignment = Enum.TextYAlignment.Top,
	Position = UDim2.fromOffset(12, 8), Size = UDim2.new(1, -24, 1, -16),
}, hk)
section(PageInfo, "Adapter")
local ad = card(PageInfo, 70)
local adText = new("TextLabel", {
	Text = "", Font = FONT, TextSize = 12, TextColor3 = MUTED, BackgroundTransparency = 1, TextWrapped = true,
	TextXAlignment = Enum.TextXAlignment.Left, TextYAlignment = Enum.TextYAlignment.Top,
	Position = UDim2.fromOffset(12, 8), Size = UDim2.new(1, -24, 1, -16),
}, ad)

selectTab("Main")

----------------------------------------------------------------------
-- LOGIC
----------------------------------------------------------------------
local currentBest, currentState, busy = nil, nil, false
local lastFEN = ""

local function setEval(cp, turn)
	local white = turn == "w" and cp or -cp
	local txt
	if math.abs(white) > MATE - 200 then
		txt = white > 0 and "M+" or "M-"
	else
		txt = string.format("%+.2f", white / 100)
	end
	evalLabel.Text = txt
	local frac = 0.5 + math.clamp(white / 1000, -1, 1) * 0.5
	TweenService:Create(evalFill, TweenInfo.new(0.25), { Size = UDim2.new(frac, 0, 1, 0) }):Play()
end

local function mySide(state)
	local a = Adapter.GetMySide()
	if a then return a end
	if Settings.Side == "White" then return "w" end
	if Settings.Side == "Black" then return "b" end
	return state.turn -- Auto: assume it's my turn whenever asked
end

function analyzeNow(force, fenOverride)
	if busy then return end
	local fen = fenOverride or Adapter.GetFEN()
	if not fen or fen == "" then
		bestSub.Text = "No FEN - hook Adapter.GetFEN()"
		if force then notify("Hook the adapter first") end
		return
	end
	local ok, state = pcall(parseFEN, fen)
	if not ok then notify("Bad FEN"); return end
	currentState = state
	busy = true
	bestMove.Text = "..."
	bestSub.Text = "Thinking (depth " .. Settings.Depth .. ")"
	task.spawn(function()
		local mv, score, nodes, secs = Engine.search(state, Settings.Depth)
		busy = false
		if not mv then
			currentBest = nil
			bestMove.Text = "----"
			bestSub.Text = (score <= -MATE + 10) and "Checkmate" or "No legal moves"
			return
		end
		currentBest = mv
		bestMove.Text = sqName(mv.from) .. "  >  " .. sqName(mv.to) .. (mv.promo and ("=" .. mv.promo:upper()) or "")
		bestSub.Text = (state.turn == "w" and "White" or "Black") .. " to move"
		setEval(score, state.turn)
		statsText.Text = string.format("Nodes: %d\nTime: %.2fs\nDepth: %d", nodes, secs, Settings.Depth)
		log(string.format("<font color='#FFC400'>%s</font>  %s", moveText(mv), state.turn == "w" and "(W)" or "(B)"))
	end)
end

function playBest()
	if not currentBest then analyzeNow(true); notify("Analysing... press again"); return end
	local m = currentBest
	local ok = Adapter.SendMove(sqName(m.from), sqName(m.to), m.promo)
	if ok then
		notify("Played " .. moveText(m))
		currentBest = nil
	else
		notify("SendMove not hooked")
	end
end

-- auto loop: detect new position on my turn, think, wait, play
task.spawn(function()
	while Screen.Parent do
		task.wait(0.35)
		local fen = Adapter.GetFEN()
		adText.Text = fen and "FEN source found." or "Adapter.GetFEN() returned nothing.\nEdit the ADAPTER section at the top of the script."
		if fen and fen ~= lastFEN and not busy then
			lastFEN = fen
			local ok, st = pcall(parseFEN, fen)
			if ok and (Settings.AutoSuggest or Settings.AutoPlay) then
				local myTurn = mySide(st) == st.turn
				if myTurn then
					analyzeNow(false)
					-- wait for result
					local t = 0
					while busy and t < 60 do task.wait(0.1); t += 0.1 end
					if Settings.AutoPlay and currentBest then
						if Settings.Humanize then
							local lo, hi = Settings.DelayMin, math.max(Settings.DelayMin, Settings.DelayMax)
							task.wait(lo + math.random() * (hi - lo))
						end
						if Settings.AutoPlay and lastFEN == fen then playBest() end
					end
				else
					bestMove.Text = "----"
					bestSub.Text = "Opponent's turn"
				end
			end
		end
	end
end)

----------------------------------------------------------------------
-- INPUT / WINDOW
----------------------------------------------------------------------
local minimized = false
Mini.MouseButton1Click:Connect(function()
	minimized = not minimized
	TabBar.Visible = not minimized
	for _, p in pairs(Pages) do p.Visible = false end
	if not minimized then selectTab("Main") end
	TweenService:Create(Main, TweenInfo.new(0.2), { Size = minimized and UDim2.fromOffset(370, 46) or UDim2.fromOffset(370, 470) }):Play()
end)
Close.MouseButton1Click:Connect(function() Engine.cancel(); Screen:Destroy() end)

UIS.InputBegan:Connect(function(input, processed)
	if processed then return end
	if input.KeyCode == Enum.KeyCode.RightShift then
		Main.Visible = not Main.Visible
	elseif input.KeyCode == Enum.KeyCode.P then
		playBest()
	elseif input.KeyCode == Enum.KeyCode.Q then
		autoToggle.set(not Settings.AutoPlay)
	end
end)

notify("RoChess PRO loaded")
----------------------------------------------------------------------
-- GUI
----------------------------------------------------------------------
local YELLOW = Color3.fromRGB(255, 196, 0)
local BLACK = Color3.fromRGB(10, 10, 10)
local PANEL = Color3.fromRGB(22, 22, 22)
local PANEL2 = Color3.fromRGB(34, 34, 34)
local WHITE = Color3.fromRGB(245, 245, 245)
local MUTED = Color3.fromRGB(150, 150, 150)

local FONT_BOLD = Enum.Font.GothamBold
local FONT = Enum.Font.Gotham
local FONT_SEMI = Enum.Font.GothamMedium

local guiParent = (gethui and gethui()) or LocalPlayer:WaitForChild("PlayerGui")
local old = guiParent:FindFirstChild("RoChessPro")
if old then old:Destroy() end

local Screen = Instance.new("ScreenGui")
Screen.Name = "RoChessPro"
Screen.ResetOnSpawn = false
Screen.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
Screen.DisplayOrder = 999
Screen.Parent = guiParent

local function new(class, props, parent)
	local o = Instance.new(class)
	for k, v in pairs(props) do o[k] = v end
	if parent then o.Parent = parent end
	return o
end

local function corner(o, r) new("UICorner", { CornerRadius = UDim.new(0, r or 8) }, o) end
local function stroke(o, c, t) return new("UIStroke", { Color = c or YELLOW, Thickness = t or 1, ApplyStrokeMode = Enum.ApplyStrokeMode.Border }, o) end

local function makeDraggable(handle, target, onClick)
	local dragging, dragStart, startPos, moved = false, nil, nil, false
	handle.InputBegan:Connect(function(i)
		if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
			dragging, moved = true, false
			dragStart, startPos = i.Position, target.Position
			i.Changed:Connect(function()
				if i.UserInputState == Enum.UserInputState.End then
					dragging = false
					if not moved and onClick then onClick() end
				end
			end)
		end
	end)
	UIS.InputChanged:Connect(function(i)
		if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
			local d = i.Position - dragStart
			if d.Magnitude > 5 then moved = true end
			if moved then
				target.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X, startPos.Y.Scale, startPos.Y.Offset + d.Y)
			end
		end
	end)
end

local Main = new("Frame", {
	Name = "Main", Size = UDim2.fromOffset(370, 470), Position = UDim2.new(0.5, -185, 0.5, -235),
	BackgroundColor3 = BLACK, BorderSizePixel = 0, Active = true, ClipsDescendants = true,
}, Screen)
corner(Main, 14)
stroke(Main, YELLOW, 2)

local Opener = new("TextButton", {
	Text = "RC", Font = FONT_BOLD, TextSize = 17, TextColor3 = BLACK, BackgroundColor3 = YELLOW,
	Size = UDim2.fromOffset(50, 50), Position = UDim2.new(0, 16, 0.5, -25), AutoButtonColor = false,
	Visible = false, BorderSizePixel = 0,
}, Screen)
corner(Opener, 25)
stroke(Opener, BLACK, 2)

local function setOpen(v)
	Main.Visible = v
	Opener.Visible = not v
end
makeDraggable(Opener, Opener, function() setOpen(true) end)

local Title = new("Frame", { Size = UDim2.new(1, 0, 0, 46), BackgroundColor3 = PANEL, BorderSizePixel = 0, Active = true }, Main)
new("Frame", { Size = UDim2.new(0, 4, 0, 24), Position = UDim2.new(0, 14, 0.5, -12), BackgroundColor3 = YELLOW, BorderSizePixel = 0 }, Title)
new("TextLabel", {
	Text = "ROCHESS  PRO", Font = FONT_BOLD, TextSize = 19, TextColor3 = WHITE, BackgroundTransparency = 1,
	Position = UDim2.fromOffset(26, 0), Size = UDim2.new(1, -130, 1, 0), TextXAlignment = Enum.TextXAlignment.Left,
}, Title)
local statusDot = new("Frame", { Size = UDim2.fromOffset(9, 9), Position = UDim2.new(1, -96, 0.5, -4), BackgroundColor3 = MUTED, BorderSizePixel = 0 }, Title)
corner(statusDot, 5)
local Close = new("TextButton", {
	Text = "X", Font = FONT_BOLD, TextSize = 14, TextColor3 = BLACK, BackgroundColor3 = YELLOW,
	Size = UDim2.fromOffset(28, 28), Position = UDim2.new(1, -40, 0.5, -14), AutoButtonColor = false,
}, Title)
corner(Close, 8)
local Mini = new("TextButton", {
	Text = "-", Font = FONT_BOLD, TextSize = 18, TextColor3 = YELLOW, BackgroundColor3 = PANEL2,
	Size = UDim2.fromOffset(28, 28), Position = UDim2.new(1, -72, 0.5, -14), AutoButtonColor = false,
}, Title)
corner(Mini, 8)
makeDraggable(Title, Main)

local TabBar = new("Frame", { Position = UDim2.fromOffset(12, 56), Size = UDim2.new(1, -24, 0, 32), BackgroundTransparency = 1 }, Main)
new("UIListLayout", { FillDirection = Enum.FillDirection.Horizontal, Padding = UDim.new(0, 4) }, TabBar)
local Pages, TabButtons = {}, {}

local function makePage(name)
	local p = new("ScrollingFrame", {
		Name = name, Position = UDim2.fromOffset(12, 98), Size = UDim2.new(1, -24, 1, -110),
		BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 5, ScrollBarImageColor3 = YELLOW,
		CanvasSize = UDim2.new(), AutomaticCanvasSize = Enum.AutomaticSize.Y, Visible = false,
		ScrollingEnabled = true, ScrollingDirection = Enum.ScrollingDirection.Y, ElasticBehavior = Enum.ElasticBehavior.Never,
	}, Main)
	new("UIListLayout", { Padding = UDim.new(0, 8), SortOrder = Enum.SortOrder.LayoutOrder }, p)
	new("UIPadding", { PaddingRight = UDim.new(0, 8), PaddingBottom = UDim.new(0, 8) }, p)
	Pages[name] = p
	return p
end

local function selectTab(name)
	for n, p in pairs(Pages) do p.Visible = (n == name) end
	for n, b in pairs(TabButtons) do
		local on = n == name
		b.BackgroundColor3 = on and YELLOW or PANEL2
		b.TextColor3 = on and BLACK or WHITE
	end
end

local function makeTab(name)
	local b = new("TextButton", {
		Text = name, Font = FONT_BOLD, TextSize = 12, BackgroundColor3 = PANEL2, TextColor3 = WHITE,
		Size = UDim2.new(0.2, -4, 1, 0), AutoButtonColor = false,
	}, TabBar)
	corner(b, 8)
	TabButtons[name] = b
	b.MouseButton1Click:Connect(function() selectTab(name) end)
	return makePage(name)
end

local order = 0
local function nextOrder() order += 1; return order end

local function section(page, text)
	new("TextLabel", {
		Text = string.upper(text), Font = FONT_BOLD, TextSize = 11, TextColor3 = YELLOW, BackgroundTransparency = 1,
		Size = UDim2.new(1, 0, 0, 16), TextXAlignment = Enum.TextXAlignment.Left, LayoutOrder = nextOrder(),
	}, page)
end

local function card(page, h)
	local f = new("Frame", { Size = UDim2.new(1, 0, 0, h or 40), BackgroundColor3 = PANEL, BorderSizePixel = 0, LayoutOrder = nextOrder() }, page)
	corner(f, 10)
	stroke(f, PANEL2, 1)
	return f
end

local function toggle(page, text, key, default, callback)
	local c = card(page, 40)
	new("TextLabel", {
		Text = text, Font = FONT_SEMI, TextSize = 14, TextColor3 = WHITE, BackgroundTransparency = 1,
		Position = UDim2.fromOffset(12, 0), Size = UDim2.new(1, -70, 1, 0), TextXAlignment = Enum.TextXAlignment.Left,
	}, c)
	local sw = new("TextButton", { Text = "", Size = UDim2.fromOffset(44, 22), Position = UDim2.new(1, -56, 0.5, -11), AutoButtonColor = false, BackgroundColor3 = PANEL2 }, c)
	corner(sw, 11)
	local knob = new("Frame", { Size = UDim2.fromOffset(16, 16), Position = UDim2.fromOffset(3, 3), BackgroundColor3 = WHITE, BorderSizePixel = 0 }, sw)
	corner(knob, 8)
	local function render(v)
		TweenService:Create(sw, TweenInfo.new(0.15), { BackgroundColor3 = v and YELLOW or PANEL2 }):Play()
		TweenService:Create(knob, TweenInfo.new(0.15), {
			Position = v and UDim2.fromOffset(25, 3) or UDim2.fromOffset(3, 3),
			BackgroundColor3 = v and BLACK or WHITE,
		}):Play()
	end
	Settings[key] = default
	render(default)
	local api = {}
	function api.set(v) Settings[key] = v; render(v); if callback then callback(v) end end
	sw.MouseButton1Click:Connect(function() api.set(not Settings[key]) end)
	return api
end

local function slider(page, text, key, min, max, default, step, fmt)
	local c = card(page, 56)
	new("TextLabel", {
		Text = text, Font = FONT_SEMI, TextSize = 14, TextColor3 = WHITE, BackgroundTransparency = 1,
		Position = UDim2.fromOffset(12, 6), Size = UDim2.new(1, -90, 0, 18), TextXAlignment = Enum.TextXAlignment.Left,
	}, c)
	local val = new("TextLabel", {
		Font = FONT_BOLD, TextSize = 14, TextColor3 = YELLOW, BackgroundTransparency = 1,
		Position = UDim2.new(1, -80, 0, 6), Size = UDim2.fromOffset(68, 18), TextXAlignment = Enum.TextXAlignment.Right,
	}, c)
	local bar = new("TextButton", { Text = "", AutoButtonColor = false, Position = UDim2.fromOffset(12, 36), Size = UDim2.new(1, -24, 0, 8), BackgroundColor3 = PANEL2 }, c)
	corner(bar, 4)
	local fill = new("Frame", { Size = UDim2.new(0, 0, 1, 0), BackgroundColor3 = YELLOW, BorderSizePixel = 0 }, bar)
	corner(fill, 4)
	local function set(v)
		v = math.clamp(math.round(v / step) * step, min, max)
		Settings[key] = v
		fill.Size = UDim2.new((v - min) / (max - min), 0, 1, 0)
		val.Text = string.format(fmt or "%d", v)
	end
	set(default)
	local dragging = false
	local function fromInput(x) set(min + (max - min) * math.clamp((x - bar.AbsolutePosition.X) / bar.AbsoluteSize.X, 0, 1)) end
	bar.InputBegan:Connect(function(i)
		if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
			dragging = true; fromInput(i.Position.X)
		end
	end)
	UIS.InputChanged:Connect(function(i)
		if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then fromInput(i.Position.X) end
	end)
	UIS.InputEnded:Connect(function(i)
		if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then dragging = false end
	end)
end

local function button(page, text, callback, filled)
	local b = new("TextButton", {
		Text = text, Font = FONT_BOLD, TextSize = 14, AutoButtonColor = false,
		BackgroundColor3 = filled and YELLOW or PANEL, TextColor3 = filled and BLACK or YELLOW,
		Size = UDim2.new(1, 0, 0, 40), LayoutOrder = nextOrder(),
	}, page)
	corner(b, 10)
	if not filled then stroke(b, YELLOW, 1) end
	b.MouseEnter:Connect(function() TweenService:Create(b, TweenInfo.new(0.12), { BackgroundColor3 = filled and Color3.fromRGB(255, 215, 70) or PANEL2 }):Play() end)
	b.MouseLeave:Connect(function() TweenService:Create(b, TweenInfo.new(0.12), { BackgroundColor3 = filled and YELLOW or PANEL }):Play() end)
	b.MouseButton1Click:Connect(callback)
	return b
end

local function chooser(page, text, key, options, default)
	local c = card(page, 40)
	new("TextLabel", {
		Text = text, Font = FONT_SEMI, TextSize = 14, TextColor3 = WHITE, BackgroundTransparency = 1,
		Position = UDim2.fromOffset(12, 0), Size = UDim2.new(0.4, 0, 1, 0), TextXAlignment = Enum.TextXAlignment.Left,
	}, c)
	local holder = new("Frame", { Position = UDim2.new(0.4, 0, 0.5, -14), Size = UDim2.new(0.6, -10, 0, 28), BackgroundTransparency = 1 }, c)
	new("UIListLayout", { FillDirection = Enum.FillDirection.Horizontal, Padding = UDim.new(0, 4) }, holder)
	local btns = {}
	local function render()
		for o, b in pairs(btns) do
			local on = Settings[key] == o
			b.BackgroundColor3 = on and YELLOW or PANEL2
			b.TextColor3 = on and BLACK or WHITE
		end
	end
	Settings[key] = default
	for _, o in ipairs(options) do
		local b = new("TextButton", {
			Text = o, Font = FONT_BOLD, TextSize = 11, AutoButtonColor = false,
			Size = UDim2.new(1 / #options, -4, 1, 0), BackgroundColor3 = PANEL2, TextColor3 = WHITE,
		}, holder)
		corner(b, 6)
		btns[o] = b
		b.MouseButton1Click:Connect(function() Settings[key] = o; render() end)
	end
	render()
end

local Toast = new("TextLabel", {
	Text = "", Font = FONT_BOLD, TextSize = 13, TextColor3 = BLACK, BackgroundColor3 = YELLOW,
	Size = UDim2.fromOffset(280, 32), Position = UDim2.new(0.5, -140, 1, -60), Visible = false, BorderSizePixel = 0,
}, Screen)
corner(Toast, 16)
local toastId = 0
local function notify(text)
	toastId += 1
	local id = toastId
	Toast.Text = text
	Toast.Visible = true
	task.delay(2.4, function() if id == toastId then Toast.Visible = false end end)
end

local function inputRow(page, text, key, placeholder)
	local c = card(page, 44)
	new("TextLabel", {
		Text = text, Font = FONT_SEMI, TextSize = 14, TextColor3 = WHITE, BackgroundTransparency = 1,
		Position = UDim2.fromOffset(12, 0), Size = UDim2.new(0.4, 0, 1, 0), TextXAlignment = Enum.TextXAlignment.Left,
	}, c)
	local box = new("TextBox", {
		Text = Settings[key] or "", PlaceholderText = placeholder, Font = FONT_SEMI, TextSize = 13,
		TextColor3 = YELLOW, PlaceholderColor3 = MUTED, BackgroundColor3 = PANEL2, ClearTextOnFocus = false,
		Position = UDim2.new(0.4, 0, 0.5, -14), Size = UDim2.new(0.6, -10, 0, 28),
	}, c)
	corner(box, 6)
	box.FocusLost:Connect(function()
		Settings[key] = box.Text
		remoteCache = nil
		fenSource, lastFenScan = nil, 0
		notify("Saved")
	end)
end

----------------------------------------------------------------------
-- PAGES
----------------------------------------------------------------------
local PageMain = makeTab("Main")
local PageEngine = makeTab("Engine")
local PageSetup = makeTab("Setup")
local PageLog = makeTab("Log")
local PageInfo = makeTab("Info")

-- MAIN
section(PageMain, "Best move")
local best = card(PageMain, 92)
local bestMove = new("TextLabel", {
	Text = "----", Font = FONT_BOLD, TextSize = 38, TextColor3 = YELLOW, BackgroundTransparency = 1,
	Position = UDim2.fromOffset(12, 6), Size = UDim2.new(1, -24, 0, 46), TextXAlignment = Enum.TextXAlignment.Left,
}, best)
local bestSub = new("TextLabel", {
	Text = "Waiting for a position...", Font = FONT, TextSize = 12, TextColor3 = MUTED, BackgroundTransparency = 1,
	Position = UDim2.fromOffset(12, 52), Size = UDim2.new(1, -90, 0, 16), TextXAlignment = Enum.TextXAlignment.Left,
}, best)
local evalBack = new("Frame", { Position = UDim2.fromOffset(12, 74), Size = UDim2.new(1, -24, 0, 8), BackgroundColor3 = BLACK, BorderSizePixel = 0 }, best)
corner(evalBack, 4)
local evalFill = new("Frame", { Size = UDim2.new(0.5, 0, 1, 0), BackgroundColor3 = WHITE, BorderSizePixel = 0 }, evalBack)
corner(evalFill, 4)
local evalLabel = new("TextLabel", {
	Text = "0.00", Font = FONT_BOLD, TextSize = 12, TextColor3 = WHITE, BackgroundTransparency = 1,
	Position = UDim2.new(1, -62, 0, 50), Size = UDim2.fromOffset(50, 18), TextXAlignment = Enum.TextXAlignment.Right,
}, best)

local autoToggle
local think, playBest
local lastHandled = ""

section(PageMain, "Controls")
button(PageMain, "ANALYSE POSITION", function()
	task.spawn(function() think() end)
end, false)
button(PageMain, "PLAY BEST MOVE   [P]", function() playBest() end, true)
autoToggle = toggle(PageMain, "Auto Play   [Q]", "AutoPlay", false, function(v)
	statusDot.BackgroundColor3 = v and YELLOW or MUTED
	notify(v and "Auto Play ON" or "Auto Play OFF")
	lastHandled = "" -- act on the current position right away
end)
toggle(PageMain, "Auto Suggest (every turn)", "AutoSuggest", true)

-- ENGINE
section(PageEngine, "Strength")
slider(PageEngine, "Search depth", "Depth", 1, 5, 3, 1, "%d")
chooser(PageEngine, "My side", "Side", { "Auto", "White", "Black" }, "Auto")
section(PageEngine, "Human-like play")
toggle(PageEngine, "Humanize delay", "Humanize", true)
slider(PageEngine, "Min delay", "DelayMin", 0, 5, 0.6, 0.1, "%.1fs")
slider(PageEngine, "Max delay", "DelayMax", 0, 8, 1.8, 0.1, "%.1fs")
section(PageEngine, "Manual position")
local fenCard = card(PageEngine, 44)
local fenBox = new("TextBox", {
	Text = "", PlaceholderText = "Paste a FEN to analyse...", Font = FONT, TextSize = 12, TextColor3 = WHITE,
	PlaceholderColor3 = MUTED, BackgroundTransparency = 1, ClearTextOnFocus = false, TextXAlignment = Enum.TextXAlignment.Left,
	Position = UDim2.fromOffset(12, 0), Size = UDim2.new(1, -24, 1, 0),
}, fenCard)
button(PageEngine, "ANALYSE PASTED FEN", function()
	task.spawn(function() think(fenBox.Text) end)
end, false)
button(PageEngine, "COPY CURRENT FEN", function()
	local fen = Adapter.GetFEN()
	if fen and setclipboard then setclipboard(fen); notify("FEN copied")
	elseif fen then fenBox.Text = fen; notify("FEN placed in box")
	else notify("No FEN found") end
end, false)

-- SETUP
section(PageSetup, "Connect to your game (optional)")
inputRow(PageSetup, "FEN value", "FenName", "auto-detect")
inputRow(PageSetup, "Move remote", "RemoteName", "auto-detect")
chooser(PageSetup, "Move format", "ArgMode", { "A,B", "e2e4", "Table" }, "A,B")
local scanCard = card(PageSetup, 60)
scanCard.AutomaticSize = Enum.AutomaticSize.Y
local scanText = new("TextLabel", {
	Text = "Tap SCAN GAME to list remotes and FEN values.", Font = FONT, TextSize = 12, TextColor3 = MUTED,
	BackgroundTransparency = 1, TextWrapped = true, AutomaticSize = Enum.AutomaticSize.Y,
	Size = UDim2.new(1, 0, 0, 0), TextXAlignment = Enum.TextXAlignment.Left, TextYAlignment = Enum.TextYAlignment.Top,
}, scanCard)
new("UIPadding", { PaddingTop = UDim.new(0, 8), PaddingBottom = UDim.new(0, 8), PaddingLeft = UDim.new(0, 12), PaddingRight = UDim.new(0, 12) }, scanText)
button(PageSetup, "SCAN GAME", function()
	scanText.Text = "Scanning..."
	task.spawn(function()
		scanText.Text = scanGame()
		scanText.TextColor3 = WHITE
	end)
end, true)
button(PageSetup, "TEST: SEND e2 > e4", function()
	notify(Adapter.SendMove("e2", "e4") and "Sent test move" or "Remote not found")
end, false)

-- LOG
section(PageLog, "Move log")
local logCard = card(PageLog, 250)
local logText = new("TextLabel", {
	Text = "", Font = FONT, TextSize = 13, TextColor3 = WHITE, BackgroundTransparency = 1, TextWrapped = true,
	TextXAlignment = Enum.TextXAlignment.Left, TextYAlignment = Enum.TextYAlignment.Top,
	Position = UDim2.fromOffset(12, 8), Size = UDim2.new(1, -24, 1, -16), RichText = true,
}, logCard)
local logLines = {}
local function log(text)
	table.insert(logLines, 1, text)
	while #logLines > 14 do table.remove(logLines) end
	logText.Text = table.concat(logLines, "\n")
end
button(PageLog, "CLEAR LOG", function() logLines = {}; logText.Text = "" end, false)

-- INFO
section(PageInfo, "Stats")
local statsCard = card(PageInfo, 70)
local statsText = new("TextLabel", {
	Text = "Nodes: 0\nTime: 0.00s\nDepth: -", Font = FONT_SEMI, TextSize = 13, TextColor3 = WHITE, BackgroundTransparency = 1,
	TextXAlignment = Enum.TextXAlignment.Left, TextYAlignment = Enum.TextYAlignment.Top,
	Position = UDim2.fromOffset(12, 8), Size = UDim2.new(1, -24, 1, -16),
}, statsCard)
section(PageInfo, "Connection")
local ad = card(PageInfo, 70)
local adText = new("TextLabel", {
	Text = "Checking...", Font = FONT, TextSize = 12, TextColor3 = MUTED, BackgroundTransparency = 1, TextWrapped = true,
	TextXAlignment = Enum.TextXAlignment.Left, TextYAlignment = Enum.TextYAlignment.Top,
	Position = UDim2.fromOffset(12, 8), Size = UDim2.new(1, -24, 1, -16),
}, ad)
section(PageInfo, "Hotkeys")
local hk = card(PageInfo, 84)
new("TextLabel", {
	Text = "RightShift  -  hide / show window\nP  -  play best move\nQ  -  auto play on / off",
	Font = FONT_SEMI, TextSize = 13, TextColor3 = WHITE, BackgroundTransparency = 1,
	TextXAlignment = Enum.TextXAlignment.Left, TextYAlignment = Enum.TextYAlignment.Top,
	Position = UDim2.fromOffset(12, 8), Size = UDim2.new(1, -24, 1, -16),
}, hk)

selectTab("Main")

----------------------------------------------------------------------
-- LOGIC
----------------------------------------------------------------------
local currentBest, currentFEN = nil, nil
local thinkCount = 0

local function setEval(cp, turn)
	local white = turn == "w" and cp or -cp
	local txt
	if math.abs(white) > MATE - 200 then txt = white > 0 and "M+" or "M-"
	else txt = string.format("%+.2f", white / 100) end
	evalLabel.Text = txt
	local frac = 0.5 + math.clamp(white / 1000, -1, 1) * 0.5
	TweenService:Create(evalFill, TweenInfo.new(0.25), { Size = UDim2.new(frac, 0, 1, 0) }):Play()
end

local function mySide(state)
	local a = Adapter.GetMySide()
	if a then return a end
	if Settings.Side == "White" then return "w" end
	if Settings.Side == "Black" then return "b" end
	return state.turn
end

-- Runs in its own thread. Returns move, fen (or nil).
function think(fenOverride)
	local fen = fenOverride or Adapter.GetFEN()
	if not fen or fen == "" then
		bestMove.Text = "----"
		bestSub.Text = "No board found - open Setup tab"
		notify("Board not found (see Setup tab)")
		return nil
	end
	local ok, state = pcall(parseFEN, fen)
	if not ok or not state then notify("Bad FEN"); return nil end
	thinkCount += 1
	local id = thinkCount
	bestMove.Text = "..."
	bestSub.Text = "Thinking (depth " .. Settings.Depth .. ")"
	local mv, score, nodes, secs = Engine.search(state, Settings.Depth)
	if id ~= thinkCount then return nil end
	if not mv then
		currentBest, currentFEN = nil, nil
		bestMove.Text = "----"
		bestSub.Text = (score <= -MATE + 10) and "Checkmate" or "No legal moves"
		return nil
	end
	currentBest, currentFEN = mv, fen
	bestMove.Text = sqName(mv.from) .. "  >  " .. sqName(mv.to) .. (mv.promo and ("=" .. mv.promo:upper()) or "")
	bestSub.Text = (state.turn == "w" and "White" or "Black") .. " to move"
	setEval(score, state.turn)
	statsText.Text = string.format("Nodes: %d\nTime: %.2fs\nDepth: %d", nodes, secs, Settings.Depth)
	log(string.format("<font color='#FFC400'>%s</font>  %s", moveText(mv), state.turn == "w" and "(W)" or "(B)"))
	return mv, fen
end

local function sendBest(mv)
	local ok = Adapter.SendMove(sqName(mv.from), sqName(mv.to), mv.promo)
	if ok then
		notify("Played " .. moveText(mv))
		currentBest = nil
	else
		notify("Move remote not found (Setup tab)")
	end
	return ok
end

local playing = false
function playBest()
	if playing then return end
	playing = true
	task.spawn(function()
		local fen = Adapter.GetFEN()
		local mv
		if currentBest and currentFEN == fen then
			mv = currentBest
		else
			mv = think()
		end
		if mv then sendBest(mv) end
		playing = false
	end)
end

-- connection status text
task.spawn(function()
	while Screen.Parent do
		local fen = Adapter.GetFEN()
		local r = findRemote()
		adText.Text = string.format("Board: %s\nMove remote: %s",
			fen and "found" or "NOT found (Setup tab)",
			r and r.Name or "NOT found (Setup tab)")
		adText.TextColor3 = (fen and r) and YELLOW or MUTED
		task.wait(2)
	end
end)

-- main loop: auto suggest + auto play
task.spawn(function()
	local retries = 0
	while Screen.Parent do
		task.wait(0.3)
		if (Settings.AutoPlay or Settings.AutoSuggest) and not playing then
			local fen = Adapter.GetFEN()
			if fen and fen ~= lastHandled then
				lastHandled = fen
				local ok, st = pcall(parseFEN, fen)
				if ok and st then
					if mySide(st) == st.turn then
						local mv = think(fen)
						if Settings.AutoPlay and mv then
							if Settings.Humanize then
								local lo = Settings.DelayMin
								local hi = math.max(lo, Settings.DelayMax)
								task.wait(lo + math.random() * (hi - lo))
							end
							if Settings.AutoPlay and Adapter.GetFEN() == fen then
								playing = true
								local sent = sendBest(mv)
								playing = false
								if sent then
									-- wait for the board to change; retry if move was rejected
									local t = 0
									while Settings.AutoPlay and Adapter.GetFEN() == fen and t < 4 do
										task.wait(0.2); t += 0.2
									end
									if Adapter.GetFEN() == fen then
										retries += 1
										if retries <= 2 then lastHandled = "" else retries = 0 end
									else
										retries = 0
									end
								end
							end
						end
					else
						bestMove.Text = "----"
						bestSub.Text = "Opponent's turn"
					end
				end
			end
		end
	end
end)

----------------------------------------------------------------------
-- WINDOW / INPUT
----------------------------------------------------------------------
local minimized = false
Mini.MouseButton1Click:Connect(function()
	minimized = not minimized
	TabBar.Visible = not minimized
	for _, p in pairs(Pages) do p.Visible = false end
	if not minimized then selectTab("Main") end
	TweenService:Create(Main, TweenInfo.new(0.2), { Size = minimized and UDim2.fromOffset(370, 46) or UDim2.fromOffset(370, 470) }):Play()
end)
Close.MouseButton1Click:Connect(function() setOpen(false) end)

UIS.InputBegan:Connect(function(input, processed)
	if processed then return end
	if input.KeyCode == Enum.KeyCode.RightShift then
		setOpen(not Main.Visible)
	elseif input.KeyCode == Enum.KeyCode.P then
		playBest()
	elseif input.KeyCode == Enum.KeyCode.Q then
		autoToggle.set(not Settings.AutoPlay)
	end
end)

notify("RoChess PRO loaded")
