--[[
    BENTO HUB - BLOX FRUITS
    Versão: 1.0.0
    Interface moderna com tema escuro/vermelho
    Totalmente otimizado para performance
]]

-- Serviços
local Players = game:GetService("Players")
local VirtualUser = game:GetService("VirtualUser")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local CoreGui = game:GetService("CoreGui")
local HttpService = game:GetService("HttpService")

-- Variáveis principais
local LocalPlayer = Players.LocalPlayer
local Mouse = LocalPlayer:GetMouse()
local Camera = workspace.CurrentCamera
local BENTO_HUB = Instance.new("ScreenGui")
local Config = {}
local Connections = {}
local isVisible = true
local currentTab = "Main"

-- Configuração inicial do GUI
BENTO_HUB.Name = "BENTO_HUB"
BENTO_HUB.Parent = CoreGui
BENTO_HUB.ResetOnSpawn = false
BENTO_HUB.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

-- Proteção contra erros
setfenv(1, setmetatable({}, {
    __index = function(t, k)
        local success, result = pcall(function() return getfenv()[k] end)
        return success and result or nil
    end
}))

-- Funções utilitárias
local function Create(class, props)
    local obj = Instance.new(class)
    for prop, value in pairs(props) do
        if prop == "Parent" then
            obj.Parent = value
        else
            obj[prop] = value
        end
    end
    return obj
end

local function Notify(title, message, duration)
    duration = duration or 3
    local notifFrame = Create("Frame", {
        Parent = BENTO_HUB,
        BackgroundColor3 = Color3.fromRGB(20, 20, 20),
        BorderSizePixel = 0,
        Position = UDim2.new(1, -320, 0, 50),
        Size = UDim2.new(0, 300, 0, 80),
        BackgroundTransparency = 0.1
    })
    
    local corner = Create("UICorner", {
        Parent = notifFrame,
        CornerRadius = UDim.new(0, 8)
    })
    
    local stroke = Create("UIStroke", {
        Parent = notifFrame,
        Color = Color3.fromRGB(255, 50, 50),
        Thickness = 1.5
    })
    
    local titleLabel = Create("TextLabel", {
        Parent = notifFrame,
        BackgroundTransparency = 1,
        Size = UDim2.new(1, -20, 0, 30),
        Position = UDim2.new(0, 10, 0, 5),
        Text = title,
        TextColor3 = Color3.fromRGB(255, 255, 255),
        TextSize = 18,
        Font = Enum.Font.GothamBold,
        TextXAlignment = Enum.TextXAlignment.Left
    })
    
    local messageLabel = Create("TextLabel", {
        Parent = notifFrame,
        BackgroundTransparency = 1,
        Size = UDim2.new(1, -20, 0, 30),
        Position = UDim2.new(0, 10, 0, 35),
        Text = message,
        TextColor3 = Color3.fromRGB(200, 200, 200),
        TextSize = 14,
        Font = Enum.Font.Gotham,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextWrapped = true
    })
    
    -- Animação de entrada
    local tweenInfo = TweenInfo.new(0.5, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
    local goal = {Position = UDim2.new(1, -320, 0, 50)}
    local tween = TweenService:Create(notifFrame, tweenInfo, goal)
    tween:Play()
    
    -- Remover após duração
    task.wait(duration)
    local fadeOut = TweenService:Create(notifFrame, TweenInfo.new(0.3), {BackgroundTransparency = 1})
    fadeOut:Play()
    task.wait(0.3)
    notifFrame:Destroy()
end

-- Criar Toggle
local function CreateToggle(parent, title, default, callback)
    local frame = Create("Frame", {
        Parent = parent,
        BackgroundColor3 = Color3.fromRGB(30, 30, 30),
        BorderSizePixel = 0,
        Size = UDim2.new(1, -10, 0, 35),
        Position = UDim2.new(0, 5, 0, 0)
    })
    
    local corner = Create("UICorner", {
        Parent = frame,
        CornerRadius = UDim.new(0, 6)
    })
    
    local label = Create("TextLabel", {
        Parent = frame,
        BackgroundTransparency = 1,
        Size = UDim2.new(0.7, -5, 1, 0),
        Position = UDim2.new(0, 10, 0, 0),
        Text = title,
        TextColor3 = Color3.fromRGB(255, 255, 255),
        TextSize = 14,
        Font = Enum.Font.Gotham,
        TextXAlignment = Enum.TextXAlignment.Left
    })
    
    local toggleBtn = Create("Frame", {
        Parent = frame,
        BackgroundColor3 = default and Color3.fromRGB(255, 50, 50) or Color3.fromRGB(50, 50, 50),
        Size = UDim2.new(0, 40, 0, 20),
        Position = UDim2.new(1, -45, 0.5, -10),
        BackgroundTransparency = 0.2
    })
    
    local toggleCorner = Create("UICorner", {
        Parent = toggleBtn,
        CornerRadius = UDim.new(1, 0)
    })
    
    local toggleIndicator = Create("Frame", {
        Parent = toggleBtn,
        BackgroundColor3 = Color3.fromRGB(255, 255, 255),
        Size = UDim2.new(0, 16, 0, 16),
        Position = default and UDim2.new(1, -18, 0.5, -8) or UDim2.new(0, 2, 0.5, -8)
    })
    
    local indicatorCorner = Create("UICorner", {
        Parent = toggleIndicator,
        CornerRadius = UDim.new(1, 0)
    })
    
    local toggled = default
    
    local button = Create("TextButton", {
        Parent = frame,
        BackgroundTransparency = 1,
        Size = UDim2.new(1, 0, 1, 0),
        Text = ""
    })
    
    button.MouseButton1Click:Connect(function()
        toggled = not toggled
        toggleBtn.BackgroundColor3 = toggled and Color3.fromRGB(255, 50, 50) or Color3.fromRGB(50, 50, 50)
        
        local goal = {Position = toggled and UDim2.new(1, -18, 0.5, -8) or UDim2.new(0, 2, 0.5, -8)}
        local tween = TweenService:Create(toggleIndicator, TweenInfo.new(0.2), goal)
        tween:Play()
        
        pcall(callback, toggled)
    end)
    
    return frame
end

-- Criar Slider
local function CreateSlider(parent, title, min, max, default, callback)
    local frame = Create("Frame", {
        Parent = parent,
        BackgroundColor3 = Color3.fromRGB(30, 30, 30),
        BorderSizePixel = 0,
        Size = UDim2.new(1, -10, 0, 45),
        Position = UDim2.new(0, 5, 0, 0)
    })
    
    local corner = Create("UICorner", {
        Parent = frame,
        CornerRadius = UDim.new(0, 6)
    })
    
    local label = Create("TextLabel", {
        Parent = frame,
        BackgroundTransparency = 1,
        Size = UDim2.new(0.7, -5, 0, 20),
        Position = UDim2.new(0, 10, 0, 5),
        Text = title,
        TextColor3 = Color3.fromRGB(255, 255, 255),
        TextSize = 14,
        Font = Enum.Font.Gotham,
        TextXAlignment = Enum.TextXAlignment.Left
    })
    
    local valueLabel = Create("TextLabel", {
        Parent = frame,
        BackgroundTransparency = 1,
        Size = UDim2.new(0.3, -5, 0, 20),
        Position = UDim2.new(0.7, 0, 0, 5),
        Text = tostring(default),
        TextColor3 = Color3.fromRGB(255, 50, 50),
        TextSize = 14,
        Font = Enum.Font.GothamBold,
        TextXAlignment = Enum.TextXAlignment.Right
    })
    
    local sliderBg = Create("Frame", {
        Parent = frame,
        BackgroundColor3 = Color3.fromRGB(50, 50, 50),
        BorderSizePixel = 0,
        Size = UDim2.new(0.9, 0, 0, 4),
        Position = UDim2.new(0.05, 0, 1, -12)
    })
    
    local sliderCorner = Create("UICorner", {
        Parent = sliderBg,
        CornerRadius = UDim.new(1, 0)
    })
    
    local sliderFill = Create("Frame", {
        Parent = sliderBg,
        BackgroundColor3 = Color3.fromRGB(255, 50, 50),
        BorderSizePixel = 0,
        Size = UDim2.new((default - min) / (max - min), 0, 1, 0)
    })
    
    local fillCorner = Create("UICorner", {
        Parent = sliderFill,
        CornerRadius = UDim.new(1, 0)
    })
    
    local sliderButton = Create("TextButton", {
        Parent = sliderBg,
        BackgroundTransparency = 1,
        Size = UDim2.new(1, 0, 1, 0),
        Text = ""
    })
    
    local dragging = false
    
    sliderButton.MouseButton1Down:Connect(function()
        dragging = true
    end)
    
    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = false
        end
    end)
    
    sliderButton.MouseMoved:Connect(function()
        if dragging then
            local mousePos = UserInputService:GetMouseLocation()
            local absPos = sliderBg.AbsolutePosition
            local size = sliderBg.AbsoluteSize.X
            local relative = math.clamp((mousePos.X - absPos.X) / size, 0, 1)
            local value = math.floor(min + (max - min) * relative)
            
            sliderFill.Size = UDim2.new(relative, 0, 1, 0)
            valueLabel.Text = tostring(value)
            pcall(callback, value)
        end
    end)
    
    return frame
end

-- Criar Dropdown
local function CreateDropdown(parent, title, options, default, callback)
    local frame = Create("Frame", {
        Parent = parent,
        BackgroundColor3 = Color3.fromRGB(30, 30, 30),
        BorderSizePixel = 0,
        Size = UDim2.new(1, -10, 0, 35),
        Position = UDim2.new(0, 5, 0, 0)
    })
    
    local corner = Create("UICorner", {
        Parent = frame,
        CornerRadius = UDim.new(0, 6)
    })
    
    local label = Create("TextLabel", {
        Parent = frame,
        BackgroundTransparency = 1,
        Size = UDim2.new(0.5, -5, 1, 0),
        Position = UDim2.new(0, 10, 0, 0),
        Text = title,
        TextColor3 = Color3.fromRGB(255, 255, 255),
        TextSize = 14,
        Font = Enum.Font.Gotham,
        TextXAlignment = Enum.TextXAlignment.Left
    })
    
    local dropdownBtn = Create("Frame", {
        Parent = frame,
        BackgroundColor3 = Color3.fromRGB(50, 50, 50),
        BorderSizePixel = 0,
        Size = UDim2.new(0.4, 0, 0.8, 0),
        Position = UDim2.new(0.55, 0, 0.1, 0)
    })
    
    local btnCorner = Create("UICorner", {
        Parent = dropdownBtn,
        CornerRadius = UDim.new(0, 4)
    })
    
    local selectedLabel = Create("TextLabel", {
        Parent = dropdownBtn,
        BackgroundTransparency = 1,
        Size = UDim2.new(1, -20, 1, 0),
        Position = UDim2.new(0, 5, 0, 0),
        Text = default or options[1],
        TextColor3 = Color3.fromRGB(255, 255, 255),
        TextSize = 13,
        Font = Enum.Font.Gotham,
        TextXAlignment = Enum.TextXAlignment.Left
    })
    
    local arrow = Create("TextLabel", {
        Parent = dropdownBtn,
        BackgroundTransparency = 1,
        Size = UDim2.new(0, 20, 1, 0),
        Position = UDim2.new(1, -20, 0, 0),
        Text = "▼",
        TextColor3 = Color3.fromRGB(255, 50, 50),
        TextSize = 12,
        Font = Enum.Font.Gotham
    })
    
    local dropdownList = Create("ScrollingFrame", {
        Parent = BENTO_HUB,
        BackgroundColor3 = Color3.fromRGB(30, 30, 30),
        BorderSizePixel = 0,
        Size = UDim2.new(0, dropdownBtn.AbsoluteSize.X, 0, 120),
        Position = UDim2.new(0, dropdownBtn.AbsolutePosition.X, 0, dropdownBtn.AbsolutePosition.Y + dropdownBtn.AbsoluteSize.Y),
        Visible = false,
        CanvasSize = UDim2.new(0, 0, 0, #options * 30),
        ScrollBarThickness = 4
    })
    
    local listCorner = Create("UICorner", {
        Parent = dropdownList,
        CornerRadius = UDim.new(0, 4)
    })
    
    for i, option in ipairs(options) do
        local optionBtn = Create("TextButton", {
            Parent = dropdownList,
            BackgroundColor3 = Color3.fromRGB(40, 40, 40),
            Size = UDim2.new(1, 0, 0, 30),
            Position = UDim2.new(0, 0, 0, (i-1) * 30),
            Text = option,
            TextColor3 = Color3.fromRGB(255, 255, 255),
            TextSize = 13,
            Font = Enum.Font.Gotham,
            AutoButtonColor = false
        })
        
        optionBtn.MouseButton1Click:Connect(function()
            selectedLabel.Text = option
            dropdownList.Visible = false
            pcall(callback, option)
        end)
    end
    
    dropdownBtn.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dropdownList.Visible = not dropdownList.Visible
        end
    end)
    
    return frame
end

-- Interface principal
local MainFrame = Create("Frame", {
    Parent = BENTO_HUB,
    BackgroundColor3 = Color3.fromRGB(15, 15, 15),
    BorderSizePixel = 0,
    Position = UDim2.new(0.5, -300, 0.5, -250),
    Size = UDim2.new(0, 600, 0, 500),
    BackgroundTransparency = 0.05,
    Active = true,
    Draggable = true
})

-- Efeito de vidro
local corner = Create("UICorner", {
    Parent = MainFrame,
    CornerRadius = UDim.new(0, 12)
})

local stroke = Create("UIStroke", {
    Parent = MainFrame,
    Color = Color3.fromRGB(255, 50, 50),
    Thickness = 1.5,
    Transparency = 0.5
})

-- Barra de título
local TitleBar = Create("Frame", {
    Parent = MainFrame,
    BackgroundColor3 = Color3.fromRGB(255, 50, 50),
    BorderSizePixel = 0,
    Size = UDim2.new(1, 0, 0, 40),
    BackgroundTransparency = 0.2
})

local titleCorner = Create("UICorner", {
    Parent = TitleBar,
    CornerRadius = UDim.new(0, 12)
})

local title = Create("TextLabel", {
    Parent = TitleBar,
    BackgroundTransparency = 1,
    Size = UDim2.new(0.5, 0, 1, 0),
    Position = UDim2.new(0, 15, 0, 0),
    Text = "BENTO HUB",
    TextColor3 = Color3.fromRGB(255, 255, 255),
    TextSize = 20,
    Font = Enum.Font.GothamBold,
    TextXAlignment = Enum.TextXAlignment.Left
})

-- Botões da barra
local MinimizeBtn = Create("TextButton", {
    Parent = TitleBar,
    BackgroundColor3 = Color3.fromRGB(255, 255, 255),
    Size = UDim2.new(0, 25, 0, 25),
    Position = UDim2.new(1, -60, 0.5, -12.5),
    Text = "−",
    TextColor3 = Color3.fromRGB(0, 0, 0),
    TextSize = 18,
    Font = Enum.Font.GothamBold,
    AutoButtonColor = false
})

Create("UICorner", {
    Parent = MinimizeBtn,
    CornerRadius = UDim.new(1, 0)
})

local CloseBtn = Create("TextButton", {
    Parent = TitleBar,
    BackgroundColor3 = Color3.fromRGB(255, 50, 50),
    Size = UDim2.new(0, 25, 0, 25),
    Position = UDim2.new(1, -30, 0.5, -12.5),
    Text = "×",
    TextColor3 = Color3.fromRGB(255, 255, 255),
    TextSize = 20,
    Font = Enum.Font.GothamBold,
    AutoButtonColor = false
})

Create("UICorner", {
    Parent = CloseBtn,
    CornerRadius = UDim.new(1, 0)
})

-- Painel de abas (esquerda)
local TabsPanel = Create("ScrollingFrame", {
    Parent = MainFrame,
    BackgroundColor3 = Color3.fromRGB(20, 20, 20),
    BorderSizePixel = 0,
    Size = UDim2.new(0, 150, 1, -45),
    Position = UDim2.new(0, 0, 0, 45),
    CanvasSize = UDim2.new(0, 0, 0, 480),
    ScrollBarThickness = 3,
    BackgroundTransparency = 0.1
})

-- Conteúdo principal
local ContentPanel = Create("ScrollingFrame", {
    Parent = MainFrame,
    BackgroundColor3 = Color3.fromRGB(25, 25, 25),
    BorderSizePixel = 0,
    Size = UDim2.new(1, -155, 1, -45),
    Position = UDim2.new(0, 150, 0, 45),
    CanvasSize = UDim2.new(0, 0, 0, 0),
    ScrollBarThickness = 3,
    BackgroundTransparency = 0.1
})

-- Lista de abas
local tabs = {
    "Main", "Farm", "Quest", "Combat", "Player",
    "Teleport", "Fruit", "Raid", "Sea Events",
    "Visual", "Misc", "Settings"
}

local tabButtons = {}

for i, tabName in ipairs(tabs) do
    local btn = Create("TextButton", {
        Parent = TabsPanel,
        BackgroundColor3 = Color3.fromRGB(30, 30, 30),
        Size = UDim2.new(1, -10, 0, 35),
        Position = UDim2.new(0, 5, 0, 5 + (i-1) * 40),
        Text = tabName,
        TextColor3 = tabName == currentTab and Color3.fromRGB(255, 50, 50) or Color3.fromRGB(200, 200, 200),
        TextSize = 14,
        Font = Enum.Font.GothamBold,
        AutoButtonColor = false
    })
    
    local btnCorner = Create("UICorner", {
        Parent = btn,
        CornerRadius = UDim.new(0, 6)
    })
    
    tabButtons[tabName] = btn
    
    btn.MouseButton1Click:Connect(function()
        for _, b in pairs(tabButtons) do
            b.TextColor3 = Color3.fromRGB(200, 200, 200)
        end
        btn.TextColor3 = Color3.fromRGB(255, 50, 50)
        currentTab = tabName
        UpdateContent(tabName)
    end)
end

-- Função para atualizar conteúdo das abas
function UpdateContent(tab)
    -- Limpar conteúdo
    for _, child in ipairs(ContentPanel:GetChildren()) do
        if child:IsA("Frame") then
            child:Destroy()
        end
    end
    
    local yPos = 5
    
    -- Conteúdo baseado na aba selecionada
    if tab == "Main" then
        CreateToggle(ContentPanel, "Auto Farm Level", false, function(state)
            Config.AutoFarmLevel = state
            if state then StartAutoFarm() end
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "Auto Farm Beli", false, function(state)
            Config.AutoFarmBeli = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "Auto Farm Mastery", false, function(state)
            Config.AutoFarmMastery = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateDropdown(ContentPanel, "Auto Equip", {"Melee", "Sword", "Fruit"}, "Melee", function(option)
            Config.AutoEquip = option
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
    elseif tab == "Farm" then
        CreateToggle(ContentPanel, "Auto Mob", false, function(state)
            Config.AutoMob = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "Auto Boss", false, function(state)
            Config.AutoBoss = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "Fast Attack", false, function(state)
            Config.FastAttack = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "Hitbox Expandida", false, function(state)
            Config.ExpandHitbox = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateSlider(ContentPanel, "Distância Farm", 5, 30, 15, function(value)
            Config.FarmDistance = value
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 50
        
        CreateToggle(ContentPanel, "Farm Seguro", true, function(state)
            Config.SafeFarm = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
    elseif tab == "Quest" then
        CreateToggle(ContentPanel, "Auto Accept Quest", true, function(state)
            Config.AutoAccept = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "Auto Complete Quest", true, function(state)
            Config.AutoComplete = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "Auto Next Quest", true, function(state)
            Config.AutoNext = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "Pular Diálogos", true, function(state)
            Config.SkipDialogs = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
    elseif tab == "Combat" then
        CreateToggle(ContentPanel, "Kill Aura", false, function(state)
            Config.KillAura = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "Auto Skill", false, function(state)
            Config.AutoSkill = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "Aim Assist", true, function(state)
            Config.AimAssist = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "Auto Dodge", true, function(state)
            Config.AutoDodge = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "Combo Automático", false, function(state)
            Config.AutoCombo = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
    elseif tab == "Player" then
        CreateSlider(ContentPanel, "WalkSpeed", 16, 120, 16, function(value)
            Config.WalkSpeed = value
            LocalPlayer.Character.Humanoid.WalkSpeed = value
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 50
        
        CreateSlider(ContentPanel, "JumpPower", 50, 200, 50, function(value)
            Config.JumpPower = value
            LocalPlayer.Character.Humanoid.JumpPower = value
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 50
        
        CreateToggle(ContentPanel, "Infinite Jump", false, function(state)
            Config.InfiniteJump = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "No Clip", false, function(state)
            Config.NoClip = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "Fly", false, function(state)
            Config.Fly = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "God Mode", false, function(state)
            Config.GodMode = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
    elseif tab == "Teleport" then
        CreateDropdown(ContentPanel, "Ilhas", {"First Sea", "Second Sea", "Third Sea"}, "First Sea", function(option)
            Config.SelectedSea = option
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateDropdown(ContentPanel, "Bosses", {"Saber Expert", "Greybeard", "Diamond", "Don Swan"}, "Saber Expert", function(option)
            Config.SelectedBoss = option
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateDropdown(ContentPanel, "Raids", {"Flame", "Ice", "Quake", "Light", "Dark", "String"}, "Flame", function(option)
            Config.SelectedRaid = option
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        local tpBtn = Create("TextButton", {
            Parent = ContentPanel,
            BackgroundColor3 = Color3.fromRGB(255, 50, 50),
            Size = UDim2.new(1, -10, 0, 35),
            Position = UDim2.new(0, 5, 0, yPos),
            Text = "TELEPORTAR",
            TextColor3 = Color3.fromRGB(255, 255, 255),
            TextSize = 14,
            Font = Enum.Font.GothamBold
        })
        
        Create("UICorner", {
            Parent = tpBtn,
            CornerRadius = UDim.new(0, 6)
        })
        
        tpBtn.MouseButton1Click:Connect(function()
            Notify("Teleporte", "Teleportando...", 2)
            -- Implementar teleporte
        end)
        yPos = yPos + 45
        
    elseif tab == "Fruit" then
        CreateToggle(ContentPanel, "Auto Store Fruit", true, function(state)
            Config.AutoStore = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "Auto Drop Fruit", false, function(state)
            Config.AutoDrop = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "Auto Eat Fruit", true, function(state)
            Config.AutoEat = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "Fruit Sniper", false, function(state)
            Config.FruitSniper = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateDropdown(ContentPanel, "Fruta Alvo", {"Dragon", "Leopard", "Venom", "Dough", "Buddha"}, "Dragon", function(option)
            Config.TargetFruit = option
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
    elseif tab == "Raid" then
        CreateToggle(ContentPanel, "Auto Raid", false, function(state)
            Config.AutoRaid = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "Auto Awaken", false, function(state)
            Config.AutoAwaken = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "Auto Buy Chip", true, function(state)
            Config.AutoBuyChip = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "Auto Start Raid", true, function(state)
            Config.AutoStartRaid = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
    elseif tab == "Sea Events" then
        CreateToggle(ContentPanel, "Auto Sea Beast", false, function(state)
            Config.AutoSeaBeast = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "Auto Leviathan", false, function(state)
            Config.AutoLeviathan = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "Auto Ship Farm", false, function(state)
            Config.AutoShip = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "Auto Detect Events", true, function(state)
            Config.AutoDetect = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
    elseif tab == "Visual" then
        CreateToggle(ContentPanel, "ESP Player", true, function(state)
            Config.ESPPlayer = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "ESP NPC", true, function(state)
            Config.ESPNPC = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "ESP Boss", true, function(state)
            Config.ESPBoss = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "ESP Fruit", true, function(state)
            Config.ESPFruit = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "ESP Chest", true, function(state)
            Config.ESPChest = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "Tracers", false, function(state)
            Config.Tracers = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
    elseif tab == "Misc" then
        CreateToggle(ContentPanel, "Anti-AFK", true, function(state)
            Config.AntiAFK = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "Auto Rejoin", false, function(state)
            Config.AutoRejoin = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "Server Hop (Low Player)", false, function(state)
            Config.ServerHop = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        CreateToggle(ContentPanel, "FPS Boost", true, function(state)
            Config.FPSBoost = state
            if state then
                -- Remover efeitos gráficos
                workspace.DescendantAdded:Connect(function(desc)
                    if desc:IsA("ParticleEmitter") or desc:IsA("Trail") or desc:IsA("Smoke") then
                        desc.Enabled = false
                    end
                end)
            end
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
    elseif tab == "Settings" then
        CreateToggle(ContentPanel, "Salvar Configurações", true, function(state)
            Config.SaveConfig = state
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 40
        
        local resetBtn = Create("TextButton", {
            Parent = ContentPanel,
            BackgroundColor3 = Color3.fromRGB(255, 50, 50),
            Size = UDim2.new(1, -10, 0, 35),
            Position = UDim2.new(0, 5, 0, yPos),
            Text = "RESETAR CONFIG",
            TextColor3 = Color3.fromRGB(255, 255, 255),
            TextSize = 14,
            Font = Enum.Font.GothamBold
        })
        
        Create("UICorner", {
            Parent = resetBtn,
            CornerRadius = UDim.new(0, 6)
        })
        
        resetBtn.MouseButton1Click:Connect(function()
            Config = {}
            Notify("Configurações", "Resetadas com sucesso!", 2)
        end)
        yPos = yPos + 45
        
        CreateSlider(ContentPanel, "Transparência UI", 0, 100, 0, function(value)
            MainFrame.BackgroundTransparency = value / 100
            TitleBar.BackgroundTransparency = 0.2 + (value / 100)
        end):Position = UDim2.new(0, 0, 0, yPos)
        yPos = yPos + 50
    end
    
    -- Atualizar canvas size
    ContentPanel.CanvasSize = UDim2.new(0, 0, 0, yPos + 10)
end

-- Controles da janela
MinimizeBtn.MouseButton1Click:Connect(function()
    ContentPanel.Visible = not ContentPanel.Visible
    TabsPanel.Visible = not TabsPanel.Visible
    MainFrame.Size = ContentPanel.Visible and UDim2.new(0, 600, 0, 500) or UDim2.new(0, 600, 0, 45)
    MinimizeBtn.Text = ContentPanel.Visible and "−" or "+"
end)

CloseBtn.MouseButton1Click:Connect(function()
    MainFrame.Visible = false
    isVisible = false
end)

-- Keybind para abrir/fechar (Insert)
UserInputService.InputBegan:Connect(function(input)
    if input.KeyCode == Enum.KeyCode.Insert then
        isVisible = not isVisible
        MainFrame.Visible = isVisible
    end
end)

-- Funções principais
function StartAutoFarm()
    Notify("Auto Farm", "Iniciando farm automático...", 2)
    -- Implementar lógica de farm
    task.spawn(function()
        while Config.AutoFarmLevel do
            task.wait()
            -- Procurar NPCs próximos e atacar
            for _, npc in pairs(workspace:GetDescendants()) do
                if npc:IsA("Model") and npc:FindFirstChild("Humanoid") and npc:FindFirstChild("HumanoidRootPart") then
                    if npc.Name:find("NPC") or npc.Name:find("Boss") then
                        local distance = (npc.HumanoidRootPart.Position - LocalPlayer.Character.HumanoidRootPart.Position).Magnitude
                        if distance < (Config.FarmDistance or 15) then
                            LocalPlayer.Character.HumanoidRootPart.CFrame = npc.HumanoidRootPart.CFrame * CFrame.new(0, 0, 5)
                            -- Atacar
                            for _, tool in pairs(LocalPlayer.Character:GetChildren()) do
                                if tool:IsA("Tool") then
                                    tool:Activate()
                                end
                            end
                        end
                    end
                end
            end
        end
    end)
end

-- Anti-AFK
LocalPlayer.Idled:Connect(function()
    VirtualUser:CaptureController()
    VirtualUser:ClickButton2(Vector2.new())
end)

-- Infinite Jump
UserInputService.JumpRequest:Connect(function()
    if Config.InfiniteJump and LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid") then
        LocalPlayer.Character.Humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
    end
end)

-- No Clip
RunService.Stepped:Connect(function()
    if Config.NoClip and LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid") then
        for _, part in pairs(LocalPlayer.Character:GetDescendants()) do
            if part:IsA("BasePart") then
                part.CanCollide = false
            end
        end
    end
end)

-- Auto Dodge
RunService.Heartbeat:Connect(function()
    if Config.AutoDodge and LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid") then
        -- Detectar ataques próximos
        for _, v in pairs(workspace:GetDescendants()) do
            if v:IsA("Part") and v.Name:find("Attack") or v.Name:find("Hitbox") then
                local distance = (v.Position - LocalPlayer.Character.HumanoidRootPart.Position).Magnitude
                if distance < 10 then
                    -- Pular para desviar
                    LocalPlayer.Character.Humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
                end
            end
        end
    end
end)

-- Auto Accept Quest
LocalPlayer.PlayerGui.ChildAdded:Connect(function(child)
    if Config.AutoAccept and child.Name == "Quest" then
        task.wait(0.5)
        for _, btn in pairs(child:GetDescendants()) do
            if btn:IsA("TextButton") and btn.Text:find("Accept") or btn.Text:find("Start") then
                btn:Click()
                Notify("Quest", "Quest aceita automaticamente", 1.5)
            end
        end
    end
end)

-- ESP System
local ESPObjects = {}

function CreateESP(obj, color)
    if not obj:FindFirstChild("HumanoidRootPart") then return end
    
    local esp = Instance.new("BillboardGui")
    esp.Name = "BENTO_ESP"
    esp.Adornee = obj:FindFirstChild("HumanoidRootPart")
    esp.Size = UDim2.new(0, 200, 0, 50)
    esp.StudsOffset = Vector3.new(0, 3, 0)
    esp.AlwaysOnTop = true
    
    local nameLabel = Instance.new("TextLabel")
    nameLabel.Parent = esp
    nameLabel.BackgroundTransparency = 1
    nameLabel.Size = UDim2.new(1, 0, 0.5, 0)
    nameLabel.Text = obj.Name
    nameLabel.TextColor3 = color
    nameLabel.TextStrokeColor3 = Color3.new(0, 0, 0)
    nameLabel.TextStrokeTransparency = 0.5
    nameLabel.TextSize = 14
    nameLabel.Font = Enum.Font.GothamBold
    
    if obj:FindFirstChild("Humanoid") then
        local healthLabel = Instance.new("TextLabel")
        healthLabel.Parent = esp
        healthLabel.BackgroundTransparency = 1
        healthLabel.Size = UDim2.new(1, 0, 0.5, 0)
        healthLabel.Position = UDim2.new(0, 0, 0.5, 0)
        healthLabel.Text = "HP: " .. math.floor(obj.Humanoid.Health) .. "/" .. math.floor(obj.Humanoid.MaxHealth)
        healthLabel.TextColor3 = Color3.new(1, 1, 1)
        healthLabel.TextStrokeColor3 = Color3.new(0, 0, 0)
        healthLabel.TextStrokeTransparency = 0.5
        healthLabel.TextSize = 12
        healthLabel.Font = Enum.Font.Gotham
        
        obj.Humanoid.HealthChanged:Connect(function()
            healthLabel.Text = "HP: " .. math.floor(obj.Humanoid.Health) .. "/" .. math.floor(obj.Humanoid.MaxHealth)
        end)
    end
    
    esp.Parent = obj
    table.insert(ESPObjects, esp)
end

workspace.DescendantAdded:Connect(function(desc)
    task.wait(0.1)
    if Config.ESPPlayer and desc:IsA("Model") and Players:GetPlayerFromCharacter(desc) then
        CreateESP(desc, Color3.new(0, 1, 0))
    elseif Config.ESPNPC and desc:IsA("Model") and desc.Name:find("NPC") then
        CreateESP(desc, Color3.new(1, 1, 0))
    elseif Config.ESPBoss and desc:IsA("Model") and desc.Name:find("Boss") then
        CreateESP(desc, Color3.new(1, 0, 0))
    elseif Config.ESPFruit and desc:IsA("Tool") and desc.Name:find("Fruit") then
        CreateESP(desc, Color3.new(1, 0, 1))
    elseif Config.ESPChest and desc:IsA("Part") and desc.Name:find("Chest") then
        CreateESP(desc, Color3.new(0, 1, 1))
    end
end)

-- Inicializar
Notify("BENTO HUB", "Carregado com sucesso! Pressione Insert para abrir/fechar", 3)
UpdateContent("Main")

-- Carregar configurações salvas
pcall(function()
    local success, data = pcall(HttpService.GetAsync, HttpService, "https://pastebin.com/raw/yourconfig")
    if success then
        Config = HttpService:JSONDecode(data)
        Notify("Config", "Configurações carregadas!", 2)
    end
end)

-- Salvar configurações
LocalPlayer.OnTeleport:Connect(function()
    if Config.SaveConfig then
        local success, data = pcall(HttpService.JSONEncode, HttpService, Config)
        if success then
            pcall(HttpService.PostAsync, HttpService, "https://your-api.com/save", data)
        end
    end
end)

print("✅ BENTO HUB carregado com sucesso!")
