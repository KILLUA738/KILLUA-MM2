local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local LP = Players.LocalPlayer

local env = getgenv and getgenv() or _G
if env.MM2EspCleanup then pcall(env.MM2EspCleanup) end

local COLORS = {
	Inocente = Color3.fromRGB(60, 220, 90),
	Murder = Color3.fromRGB(235, 50, 60),
	Sheriff = Color3.fromRGB(50, 130, 255),
	["Herói"] = Color3.fromRGB(255, 215, 40),
}

local running, espOn, showNames = true, false, true
local connections, visuals = {}, {}
local sheriff, lastKnife = nil, os.clock()
local currentRoles = {}
local aimOn, wallCheck, fov, strength = false, true, 120, 30

local function new(class, props, parent)
	local obj = Instance.new(class)
	for k, v in pairs(props) do obj[k] = v end
	obj.Parent = parent
	return obj
end

local function round(obj, r)
	new("UICorner", { CornerRadius = UDim.new(0, r) }, obj)
end

-- ===== UI =====
local gui = new("ScreenGui", { Name = "MM2Esp", ResetOnSpawn = false },
	(gethui and gethui()) or LP:WaitForChild("PlayerGui"))

local main = new("Frame", {
	Size = UDim2.fromOffset(520, 340), Position = UDim2.fromScale(0.5, 0.5),
	AnchorPoint = Vector2.new(0.5, 0.5), BackgroundColor3 = Color3.fromRGB(10, 18, 48),
	BackgroundTransparency = 0.25, BorderSizePixel = 0, Active = true,
}, gui)
round(main, 16)
new("UIStroke", { Color = Color3.fromRGB(60, 110, 230), Thickness = 1.5, Transparency = 0.3 }, main)

-- ajusta ao tamanho da tela (celular)
local scale = new("UIScale", {}, main)
local view = workspace.CurrentCamera.ViewportSize
scale.Scale = math.min(1, view.X / 600, view.Y / 420)

local top = new("Frame", { Size = UDim2.new(1, 0, 0, 46), BackgroundTransparency = 1, Active = true }, main)
new("TextLabel", {
	Size = UDim2.new(1, -110, 1, 0), Position = UDim2.fromOffset(18, 0), BackgroundTransparency = 1,
	Text = "Killua Hub  |  Murder Mystery", TextColor3 = Color3.new(1, 1, 1),
	Font = Enum.Font.GothamBold, TextSize = 18, TextXAlignment = Enum.TextXAlignment.Left,
}, top)

local function button(parent, text, size, pos)
	local b = new("TextButton", {
		Size = size, Position = pos, Text = text, TextColor3 = Color3.new(1, 1, 1),
		Font = Enum.Font.GothamBold, TextSize = 15, BorderSizePixel = 0,
		BackgroundColor3 = Color3.fromRGB(28, 50, 115), BackgroundTransparency = 0.2,
	}, parent)
	round(b, 10)
	return b
end

local minBtn = button(top, "-", UDim2.fromOffset(32, 30), UDim2.new(1, -80, 0, 8))
local closeBtn = button(top, "X", UDim2.fromOffset(32, 30), UDim2.new(1, -42, 0, 8))

local side = new("Frame", {
	Size = UDim2.new(0, 130, 1, -58), Position = UDim2.fromOffset(10, 48),
	BackgroundColor3 = Color3.fromRGB(6, 12, 34), BackgroundTransparency = 0.35, BorderSizePixel = 0,
}, main)
round(side, 12)
local mainTab = button(side, "Main", UDim2.new(1, -16, 0, 38), UDim2.fromOffset(8, 8))
local espTab = button(side, "Esp", UDim2.new(1, -16, 0, 38), UDim2.fromOffset(8, 54))

local page = new("Frame", {
	Size = UDim2.new(1, -160, 1, -58), Position = UDim2.fromOffset(150, 48), BackgroundTransparency = 1,
}, main)

local mainPage = new("Frame", {
	Size = page.Size, Position = page.Position, BackgroundTransparency = 1,
}, main)

local function showTab(isMain)
	mainPage.Visible, page.Visible = isMain, not isMain
	mainTab.BackgroundColor3 = isMain and Color3.fromRGB(45, 100, 230) or Color3.fromRGB(28, 50, 115)
	espTab.BackgroundColor3 = isMain and Color3.fromRGB(28, 50, 115) or Color3.fromRGB(45, 100, 230)
end
mainTab.Activated:Connect(function() showTab(true) end)
espTab.Activated:Connect(function() showTab(false) end)
showTab(true)

local function toggle(text, y, default, callback, parent)
	local state = default
	local b = button(parent or page, "", UDim2.new(1, 0, 0, parent and 36 or 46), UDim2.fromOffset(0, y))
	local function draw()
		b.Text = text .. (state and ":  LIGADO" or ":  DESLIGADO")
		b.BackgroundColor3 = state and Color3.fromRGB(45, 100, 230) or Color3.fromRGB(28, 50, 115)
	end
	b.Activated:Connect(function()
		state = not state
		draw()
		callback(state)
	end)
	draw()
end

toggle("ESP Jogadores", 0, false, function(v) espOn = v end)
toggle("Nomes e função", 56, true, function(v) showNames = v end)

local y = 118
for _, role in ipairs({ "Inocente", "Murder", "Sheriff", "Herói" }) do
	new("TextLabel", {
		Size = UDim2.new(1, 0, 0, 26), Position = UDim2.fromOffset(6, y), BackgroundTransparency = 1,
		Text = "●  " .. role, TextColor3 = COLORS[role], Font = Enum.Font.GothamMedium,
		TextSize = 15, TextXAlignment = Enum.TextXAlignment.Left,
	}, page)
	y += 28
end

-- ===== AIMBOT UI =====
toggle("Aimbot", 0, false, function(v) aimOn = v end, mainPage)
toggle("Wall Check", 42, true, function(v) wallCheck = v end, mainPage)

gui.IgnoreGuiInset = true
gui.ScreenInsets = Enum.ScreenInsets.None
local circle = new("Frame", {
	AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5),
	Size = UDim2.fromOffset(fov * 2, fov * 2), BackgroundTransparency = 1, Visible = false,
}, gui)
new("UICorner", { CornerRadius = UDim.new(1, 0) }, circle)
local stroke = new("UIStroke", { Color = Color3.new(1, 1, 1), Thickness = 2 }, circle)

local function slider(text, y, min, max, value, callback)
	local label = new("TextLabel", {
		Size = UDim2.new(1, 0, 0, 20), Position = UDim2.fromOffset(0, y), BackgroundTransparency = 1,
		TextColor3 = Color3.new(1, 1, 1), Font = Enum.Font.GothamMedium, TextSize = 14,
		Text = text .. ": " .. value, TextXAlignment = Enum.TextXAlignment.Left,
	}, mainPage)
	local bar = new("TextButton", {
		Size = UDim2.new(1, 0, 0, 18), Position = UDim2.fromOffset(0, y + 22), Text = "",
		AutoButtonColor = false, BorderSizePixel = 0, BackgroundColor3 = Color3.fromRGB(28, 50, 115),
	}, mainPage)
	round(bar, 9)
	local fill = new("Frame", {
		Size = UDim2.fromScale((value - min) / (max - min), 1), BorderSizePixel = 0,
		BackgroundColor3 = Color3.fromRGB(65, 130, 255),
	}, bar)
	round(fill, 9)
	local active
	local function set(x)
		local a = math.clamp((x - bar.AbsolutePosition.X) / bar.AbsoluteSize.X, 0, 1)
		local v = math.floor(min + (max - min) * a + 0.5)
		fill.Size = UDim2.fromScale(a, 1)
		label.Text = text .. ": " .. v
		callback(v)
	end
	bar.InputBegan:Connect(function(i)
		if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
			active = i
			set(i.Position.X)
		end
	end)
	table.insert(connections, UIS.InputChanged:Connect(function(i)
		if active and (i == active or i.UserInputType == Enum.UserInputType.MouseMovement) then set(i.Position.X) end
	end))
	table.insert(connections, UIS.InputEnded:Connect(function(i)
		if i == active or i.UserInputType == Enum.UserInputType.MouseButton1 then active = nil end
	end))
end

slider("FOV", 86, 30, 400, fov, function(v)
	fov = v
	circle.Size = UDim2.fromOffset(v * 2, v * 2)
end)
slider("Força do aimbot", 134, 1, 100, strength, function(v) strength = v end)

new("TextLabel", {
	Size = UDim2.new(1, 0, 0, 20), Position = UDim2.fromOffset(0, 186), BackgroundTransparency = 1,
	Text = "Cor do FOV", TextColor3 = Color3.new(1, 1, 1), Font = Enum.Font.GothamMedium,
	TextSize = 14, TextXAlignment = Enum.TextXAlignment.Left,
}, mainPage)

local fovColors = {
	Color3.fromRGB(235, 50, 60), Color3.fromRGB(50, 130, 255), Color3.fromRGB(60, 220, 90),
	Color3.fromRGB(255, 215, 40), Color3.fromRGB(165, 80, 255),
	Color3.new(0, 0, 0), Color3.new(1, 1, 1),
}
for i, color in ipairs(fovColors) do
	local b = button(mainPage, "", UDim2.fromOffset(32, 32), UDim2.fromOffset((i - 1) * 42, 212))
	b.BackgroundColor3, b.BackgroundTransparency = color, 0
	new("UIStroke", { Color = Color3.fromRGB(120, 160, 255), Thickness = 1 }, b)
	b.Activated:Connect(function() stroke.Color = color end)
end

local aimPart = "Cabeça"
local partBtn = button(mainPage, "Mirar em:  Cabeça", UDim2.new(1, 0, 0, 32), UDim2.fromOffset(0, 249))
partBtn.Activated:Connect(function()
	aimPart = aimPart == "Cabeça" and "Tronco" or "Cabeça"
	partBtn.Text = "Mirar em:  " .. aimPart
end)

local open = button(gui, "K", UDim2.fromOffset(48, 48), UDim2.new(0, 12, 0.4, 0))
open.Visible = false
open.TextSize = 24
minBtn.Activated:Connect(function() main.Visible, open.Visible = false, true end)
open.Activated:Connect(function() main.Visible, open.Visible = true, false end)

-- arrastar (mouse e toque)
local dragInput, dragStart, startPos
top.InputBegan:Connect(function(i)
	if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
		dragInput, dragStart, startPos = i, i.Position, main.Position
	end
end)
table.insert(connections, UIS.InputChanged:Connect(function(i)
	if dragInput and (i == dragInput or i.UserInputType == Enum.UserInputType.MouseMovement) then
		local d = i.Position - dragStart
		main.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X, startPos.Y.Scale, startPos.Y.Offset + d.Y)
	end
end))
table.insert(connections, UIS.InputEnded:Connect(function(i)
	if i == dragInput or i.UserInputType == Enum.UserInputType.MouseButton1 then dragInput = nil end
end))

-- ===== ESP =====
local function hasTool(player, name)
	local bag, char = player:FindFirstChild("Backpack"), player.Character
	return (bag and bag:FindFirstChild(name)) or (char and char:FindFirstChild(name))
end

local function remove(player)
	local v = visuals[player]
	if v then
		v.highlight:Destroy()
		v.tag:Destroy()
		visuals[player] = nil
	end
end

local function getRoles()
	local roles, knife, gunHolder = {}, false, nil
	for _, p in ipairs(Players:GetPlayers()) do
		if hasTool(p, "Knife") then
			roles[p], knife = "Murder", true
		elseif hasTool(p, "Gun") then
			gunHolder = p
		end
	end
	if knife then
		lastKnife = os.clock()
	elseif os.clock() - lastKnife > 3 then
		sheriff = nil -- rodada acabou
	end
	if gunHolder then
		if knife and not sheriff then sheriff = gunHolder end
		roles[gunHolder] = (sheriff == nil or sheriff == gunHolder) and "Sheriff" or "Herói"
	end
	return roles
end

local function update()
	local roles = getRoles()
	currentRoles = roles
	for _, p in ipairs(Players:GetPlayers()) do
		local char = p.Character
		local head = char and char:FindFirstChild("Head")
		if p == LP or not espOn or not head then
			remove(p)
			continue
		end
		local v = visuals[p]
		if v and (v.char ~= char or not v.highlight.Parent or not v.tag.Parent) then
			remove(p)
			v = nil
		end
		if not v then
			local hl = new("Highlight", {
				FillTransparency = 0.55, DepthMode = Enum.HighlightDepthMode.AlwaysOnTop,
			}, char)
			local tag = new("BillboardGui", {
				Size = UDim2.fromOffset(160, 34), StudsOffset = Vector3.new(0, 2.2, 0), AlwaysOnTop = true,
			}, head)
			local label = new("TextLabel", {
				Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1,
				Font = Enum.Font.GothamBold, TextSize = 13, TextStrokeTransparency = 0.3,
			}, tag)
			v = { char = char, highlight = hl, tag = tag, label = label }
			visuals[p] = v
		end
		local role = roles[p] or "Inocente"
		v.highlight.FillColor, v.highlight.OutlineColor = COLORS[role], COLORS[role]
		v.label.TextColor3 = COLORS[role]
		v.label.Text = p.DisplayName .. "\n[" .. role .. "]"
		v.tag.Enabled = showNames
	end
end

table.insert(connections, Players.PlayerRemoving:Connect(remove))

-- ===== AIMBOT =====
local function visible(camera, part, char)
	local params = RaycastParams.new()
	params.FilterType = Enum.RaycastFilterType.Exclude
	params.FilterDescendantsInstances = { LP.Character }
	local origin = camera.CFrame.Position
	local hit = workspace:Raycast(origin, part.Position - origin, params)
	return not hit or hit.Instance:IsDescendantOf(char)
end

local function findTarget(camera)
	local center = camera.ViewportSize / 2
	local best, bestDist = nil, fov
	local iHaveGun = hasTool(LP, "Gun")
	for _, p in ipairs(Players:GetPlayers()) do
		-- com a arma na mão, mira só no murder
		if p == LP or (iHaveGun and currentRoles[p] ~= "Murder") then continue end
		local char = p.Character
		local head
		if char and aimPart == "Cabeça" then
			head = char:FindFirstChild("Head")
		elseif char then
			head = char:FindFirstChild("UpperTorso") or char:FindFirstChild("Torso")
				or char:FindFirstChild("HumanoidRootPart")
		end
		local hum = char and char:FindFirstChildOfClass("Humanoid")
		if not head or not hum or hum.Health <= 0 then continue end
		local pos, onScreen = camera:WorldToViewportPoint(head.Position)
		local dist = (Vector2.new(pos.X, pos.Y) - center).Magnitude
		if onScreen and dist < bestDist and (not wallCheck or visible(camera, head, char)) then
			best, bestDist = head, dist
		end
	end
	return best
end

RunService:BindToRenderStep("KilluaAim", Enum.RenderPriority.Camera.Value + 1, function(dt)
	circle.Visible = aimOn
	if not aimOn then return end
	local camera = workspace.CurrentCamera
	local target = findTarget(camera)
	if not target then return end
	local alpha = strength >= 100 and 1 or 1 - (1 - strength / 100) ^ (dt * 60)
	local cf = camera.CFrame
	camera.CFrame = cf:Lerp(CFrame.lookAt(cf.Position, target.Position), alpha)
end)

local function cleanup()
	running = false
	RunService:UnbindFromRenderStep("KilluaAim")
	for _, c in ipairs(connections) do c:Disconnect() end
	for p in pairs(visuals) do remove(p) end
	gui:Destroy()
end
env.MM2EspCleanup = cleanup
closeBtn.Activated:Connect(cleanup)

task.spawn(function()
	while running do
		local ok, err = pcall(update)
		if not ok then warn("ESP:", err) end
		task.wait(0.3)
	end
end)
