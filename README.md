-- Serviços
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

-- Variáveis de estado
local targetPlayer = nil
local isLocked = false
local lockConnection = nil

-- Função para encontrar jogador por nome (ou parte do nome)
local function findPlayerByPartial(input)
    if not input or input == "" then return nil end
    input = input:lower()
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Name:lower():find(input, 1, true) then
            return player
        end
    end
    return nil
end

-- Função para iniciar o travamento da câmera
local function startLock(target)
    if not target or not target.Character then return end
    local humanoid = target.Character:FindFirstChild("Humanoid")
    local rootPart = target.Character:FindFirstChild("HumanoidRootPart")
    if not humanoid and not rootPart then return end

    isLocked = true
    targetPlayer = target

    -- Desconecta conexão anterior, se existir
    if lockConnection then
        lockConnection:Disconnect()
        lockConnection = nil
    end

    -- Loop para manter a câmera no alvo
    lockConnection = RunService.RenderStepped:Connect(function()
        if not isLocked or not targetPlayer or not targetPlayer.Character then
            return
        end
        local char = targetPlayer.Character
        local hrp = char:FindFirstChild("HumanoidRootPart")
        local hum = char:FindFirstChild("Humanoid")
        if not hrp or not hum or hum.Health <= 0 then
            -- Alvo morreu ou saiu
            stopLock()
            return
        end
        -- Define o CameraSubject para o Humanoid (ou HRP) do alvo
        Camera.CameraSubject = hum
        -- Opcional: forçar a câmera a olhar para o alvo (modo scriptable)
        -- Camera.CFrame = CFrame.lookAt(Camera.CFrame.Position, hrp.Position)
    end)
end

-- Função para parar o travamento
function stopLock()
    isLocked = false
    targetPlayer = nil
    if lockConnection then
        lockConnection:Disconnect()
        lockConnection = nil
    end
    -- Restaura a câmera para o próprio jogador
    if LocalPlayer.Character then
        local hum = LocalPlayer.Character:FindFirstChild("Humanoid")
        if hum then
            Camera.CameraSubject = hum
        end
    end
end

-- Criação da GUI
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "AimlockUI"
screenGui.ResetOnSpawn = false
screenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")

local mainFrame = Instance.new("Frame")
mainFrame.Size = UDim2.new(0, 300, 0, 140)
mainFrame.Position = UDim2.new(0.5, -150, 0.5, -70)
mainFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
mainFrame.BorderSizePixel = 0
mainFrame.Active = true
mainFrame.Draggable = true
mainFrame.Parent = screenGui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 8)
corner.Parent = mainFrame

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 30)
title.BackgroundTransparency = 1
title.Text = "Aimlock - Travar Câmera"
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.TextSize = 16
title.Font = Enum.Font.GothamBold
title.Parent = mainFrame

local nameBox = Instance.new("TextBox")
nameBox.Size = UDim2.new(0, 180, 0, 30)
nameBox.Position = UDim2.new(0, 15, 0, 40)
nameBox.BackgroundColor3 = Color3.fromRGB(50, 50, 65)
nameBox.TextColor3 = Color3.fromRGB(255, 255, 255)
nameBox.PlaceholderText = "Digite o nome do jogador"
nameBox.Text = ""
nameBox.ClearTextOnFocus = false
nameBox.Parent = mainFrame

local lockBtn = Instance.new("TextButton")
lockBtn.Size = UDim2.new(0, 80, 0, 30)
lockBtn.Position = UDim2.new(0, 205, 0, 40)
lockBtn.BackgroundColor3 = Color3.fromRGB(0, 170, 0)
lockBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
lockBtn.Text = "Travar"
lockBtn.Parent = mainFrame

local unlockBtn = Instance.new("TextButton")
unlockBtn.Size = UDim2.new(0, 100, 0, 30)
unlockBtn.Position = UDim2.new(0.5, -50, 0, 90)
unlockBtn.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
unlockBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
unlockBtn.Text = "Destravar"
unlockBtn.Parent = mainFrame

local statusLabel = Instance.new("TextLabel")
statusLabel.Size = UDim2.new(1, 0, 0, 20)
statusLabel.Position = UDim2.new(0, 0, 0, 120)
statusLabel.BackgroundTransparency = 1
statusLabel.Text = "Status: Destravado"
statusLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
statusLabel.TextSize = 12
statusLabel.Parent = mainFrame

-- Conexões dos botões
lockBtn.MouseButton1Click:Connect(function()
    local input = nameBox.Text
    local target = findPlayerByPartial(input)
    if target then
        nameBox.Text = target.Name
        startLock(target)
        statusLabel.Text = "Status: Travado em " .. target.Name
        statusLabel.TextColor3 = Color3.fromRGB(0, 255, 0)
    else
        statusLabel.Text = "Status: Jogador não encontrado"
        statusLabel.TextColor3 = Color3.fromRGB(255, 100, 100)
    end
end)

unlockBtn.MouseButton1Click:Connect(function()
    stopLock()
    statusLabel.Text = "Status: Destravado"
    statusLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
end)
