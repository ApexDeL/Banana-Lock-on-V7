
--==================================================
-- LOCK ON BANANA V7
-- Criadores: Mano chatos e ApexDel
-- LocalScript - StarterPlayerScripts
--==================================================

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer
local camera = workspace.CurrentCamera

--==================================================
-- CONFIGURAÇÕES
--==================================================

local CONFIG = {
    LockKey = Enum.KeyCode.F5,
    PanelKey = Enum.KeyCode.F6,
    HubKey = Enum.KeyCode.F7,

    MarkerVisible = true,
    Range = 100,

    CameraDistance = 9,
    CameraHeight = 4,
    CameraSide = 3,

    CameraSmooth = 50,
    RotationSmooth = 15,
}

-- Coloque aqui o ID da imagem enviada ao Roblox.
local BANANA_IMAGE = "rbxassetid://0"

--==================================================
-- ESTADO
--==================================================

local enabled = false
local destroyed = false
local hubOpen = true
local panelOpen = true

local target = nil
local character
local humanoid
local root

local capturing = nil
local oldAutoRotate = true
local oldCameraType
local oldCameraSubject

local GUI_NAME = "LockOnBANANA_GUI"

--==================================================
-- INTERFACE PRINCIPAL
--==================================================

local gui = Instance.new("ScreenGui")
gui.Name = GUI_NAME
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true
gui.Parent = player:WaitForChild("PlayerGui")

local function create(class, props, parent)
    local obj = Instance.new(class)

    for key, value in pairs(props) do
        obj[key] = value
    end

    obj.Parent = parent
    return obj
end

local function corner(parent, radius)
    create("UICorner", {
        CornerRadius = UDim.new(0, radius or 8)
    }, parent)
end

local function stroke(parent, color, thickness)
    create("UIStroke", {
        Color = color or Color3.fromRGB(70, 255, 100),
        Thickness = thickness or 1.5
    }, parent)
end

local function makeLabel(parent, text, size, position, textSize)
    return create("TextLabel", {
        BackgroundTransparency = 1,
        Size = size,
        Position = position,
        Text = text,
        TextColor3 = Color3.fromRGB(240, 240, 240),
        TextSize = textSize or 14,
        Font = Enum.Font.Gotham,
        TextWrapped = true,
    }, parent)
end

local function makeButton(parent, text, size, position)
    local button = create("TextButton", {
        Size = size,
        Position = position,
        BackgroundColor3 = Color3.fromRGB(38, 42, 48),
        Text = text,
        TextColor3 = Color3.new(1, 1, 1),
        TextSize = 13,
        Font = Enum.Font.GothamSemibold,
        AutoButtonColor = true,
    }, parent)

    corner(button, 7)
    return button
end

--==================================================
-- ARRASTAR JANELAS
--==================================================



local function makeDraggable(frame, handle)
    local dragging = false
    local dragInput
    local dragStart
    local startPosition
    local moved = false

    handle.Active = true

    handle.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.Touch
        or input.UserInputType == Enum.UserInputType.MouseButton1 then

            dragging = true
            moved = false
            dragStart = input.Position
            startPosition = frame.Position
            dragInput = input

            input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then
                    dragging = false
                    dragInput = nil
                end
            end)
        end
    end)

    UIS.InputChanged:Connect(function(input)
        if not dragging then return end

        local valid = false

        if dragInput.UserInputType == Enum.UserInputType.Touch then
            valid = input == dragInput
                or input.UserInputType == Enum.UserInputType.Touch
        elseif dragInput.UserInputType == Enum.UserInputType.MouseButton1 then
            valid = input.UserInputType == Enum.UserInputType.MouseMovement
        end

        if not valid then return end

        local delta = input.Position - dragStart

        if delta.Magnitude > 3 then
            moved = true
        end

        frame.Position = UDim2.new(
            startPosition.X.Scale,
            startPosition.X.Offset + delta.X,
            startPosition.Y.Scale,
            startPosition.Y.Offset + delta.Y
        )
    end)

    return function()
        return moved
    end
end

--==================================================
-- BOTÃO FLUTUANTE BANANA CAT
--==================================================

local launcher = create("TextButton", {
    Name = "BananaCatLauncher",
    Size = UDim2.fromOffset(62, 62),
    Position = UDim2.new(0, 25, 0.5, -31),
    BackgroundColor3 = Color3.fromRGB(255, 220, 60),
    Text = "",
    AutoButtonColor = true,
}, gui)

corner(launcher, 18)
stroke(launcher, Color3.fromRGB(255, 245, 150), 2)

local bananaImage = create("ImageLabel", {
    Size = UDim2.fromScale(0.9, 0.9),
    Position = UDim2.fromScale(0.05, 0.05),
    BackgroundTransparency = 1,
    Image = "rbxassetid://5113188427",
    ScaleType = Enum.ScaleType.Fit,
}, launcher)

local bananaFallback = makeLabel(
bananaFallback.Visible = false
    launcher,
    "🍌",
    UDim2.fromScale(1, 1),
    UDim2.fromScale(0, 0),
    34
)

bananaFallback.Visible = BANANA_IMAGE == "rbxassetid://0"
bananaImage.Visible = not bananaFallback.Visible

--==================================================
-- HUB
--==================================================

local main = create("Frame", {
    Name = "MainHub",
    Size = UDim2.fromOffset(440, 310),
    Position = UDim2.new(0.5, -220, 0.5, -155),
    BackgroundColor3 = Color3.fromRGB(22, 25, 30),
    Visible = true,
}, gui)

corner(main, 12)
stroke(main, Color3.fromRGB(75, 255, 110), 1.5)

local header = create("Frame", {
    Size = UDim2.new(1, 0, 0, 42),
    BackgroundColor3 = Color3.fromRGB(32, 37, 43),
}, main)

corner(header, 12)

makeLabel(
    header,
    "🍌  LOCK ON BANANA V7",
    UDim2.new(1, -55, 1, 0),
    UDim2.fromOffset(12, 0),
    16
).TextXAlignment = Enum.TextXAlignment.Left

local closeButton = makeButton(
    header,
    "X",
    UDim2.fromOffset(32, 28),
    UDim2.new(1, -39, 0, 7)
)

local sidebar = create("Frame", {
    Size = UDim2.new(0, 115, 1, -52),
    Position = UDim2.fromOffset(8, 48),
    BackgroundColor3 = Color3.fromRGB(29, 33, 39),
}, main)

corner(sidebar, 8)

local content = create("Frame", {
    Size = UDim2.new(1, -140, 1, -58),
    Position = UDim2.fromOffset(132, 51),
    BackgroundColor3 = Color3.fromRGB(27, 30, 36),
}, main)

corner(content, 8)

makeDraggable(main, header)

local pages = {}

local function newPage(name)
    local page = create("Frame", {
        Name = name,
        Size = UDim2.fromScale(1, 1),
        BackgroundTransparency = 1,
        Visible = false,
    }, content)

    pages[name] = page
    return page
end

local function showPage(name)
    for pageName, page in pairs(pages) do
        page.Visible = pageName == name
    end
end

local function addTab(name, order)
    local button = makeButton(
        sidebar,
        name,
        UDim2.new(1, -12, 0, 36),
        UDim2.fromOffset(6, 8 + (order - 1) * 43)
    )

    button.Activated:Connect(function()
        showPage(name)
    end)
end

--==================================================
-- PÁGINA INÍCIO
--==================================================

local homePage = newPage("Início")

makeLabel(
    homePage,
    "Bem-vindo ao Lock On BANANA!",
    UDim2.new(1, -20, 0, 38),
    UDim2.fromOffset(10, 12),
    18
)

makeLabel(
    homePage,
    "Um sistema de Lock On com painel independente e configurações personalizáveis.",
    UDim2.new(1, -25, 0, 75),
    UDim2.fromOffset(12, 60),
    14
)

makeLabel(
    homePage,
    "Atalho padrão: F5\nPainel: F6\nHub: F7",
    UDim2.new(1, -20, 0, 75),
    UDim2.fromOffset(12, 155),
    15
)

--==================================================
-- PAINEL AIMLOCK INDEPENDENTE
--==================================================

local aimPanel = create("Frame", {
    Name = "AimlockPanel",
    Size = UDim2.fromOffset(205, 165),
    Position = UDim2.new(0, 20, 0.65, 0),
    BackgroundColor3 = Color3.fromRGB(20, 25, 29),
}, gui)

corner(aimPanel, 10)
stroke(aimPanel, Color3.fromRGB(65, 255, 100), 1.5)

local aimHeader = create("Frame", {
    Size = UDim2.new(1, 0, 0, 30),
    BackgroundColor3 = Color3.fromRGB(35, 42, 38),
}, aimPanel)

corner(aimHeader, 9)

makeLabel(
    aimHeader,
    "MIRA DE HITLER",
    UDim2.new(1, -10, 1, 0),
    UDim2.fromOffset(7, 0),
    13
).TextXAlignment = Enum.TextXAlignment.Left

makeDraggable(aimPanel, aimHeader)

local targetLabel = makeLabel(
    aimPanel,
    "Alvo: Nenhum",
    UDim2.new(1, -14, 0, 25),
    UDim2.fromOffset(7, 37),
    12
)

local stateLabel = makeLabel(
    aimPanel,
    "STATUS: OFF",
    UDim2.new(1, -14, 0, 22),
    UDim2.fromOffset(7, 62),
    13
)

local panelLockButton = makeButton(
    aimPanel,
    "ATIVAR MIRA DE HITLER",
    UDim2.new(1, -14, 0, 30),
    UDim2.fromOffset(7, 88)
)

local watermark = makeLabel(
    aimPanel,
    "Criador:\nApexDel",
    UDim2.new(1, -12, 0, 36),
    UDim2.fromOffset(6, 127),
    10
)

watermark.TextColor3 = Color3.fromRGB(75, 255, 105)

--==================================================
-- PÁGINA AIMLOCK
--==================================================

local lockPage = newPage("Aimlock")

local lockStatus = makeLabel(
    lockPage,
    "Aimlock: DESLIGADO",
    UDim2.new(1, -20, 0, 30),
    UDim2.fromOffset(10, 12),
    16
)

local function setLock(value)
    if destroyed then return end

    if value == enabled then return end

    if value then
        character = player.Character
        humanoid = character and character:FindFirstChildOfClass("Humanoid")
        root = character and character:FindFirstChild("HumanoidRootPart")

        if not humanoid or not root then
            targetLabel.Text = "Alvo: Personagem indisponível"
            return
        end

        oldAutoRotate = humanoid.AutoRotate
        oldCameraType = camera.CameraType
        oldCameraSubject = camera.CameraSubject

        target = nil

        local viewport = camera.ViewportSize
        local center = Vector2.new(viewport.X / 2, viewport.Y / 2)

        local bestScore = math.huge

        for _, model in ipairs(workspace:GetDescendants()) do
            if model:IsA("Model") and model ~= character then
                local h = model:FindFirstChildOfClass("Humanoid")
                local r = model:FindFirstChild("HumanoidRootPart")

                if h and r and h.Health > 0 then
                    local distance = (r.Position - root.Position).Magnitude

                    if distance <= CONFIG.Range then
                        local screenPos, visible =
                            camera:WorldToViewportPoint(r.Position)

                        if visible and screenPos.Z > 0 then
                            local score = (
                                Vector2.new(screenPos.X, screenPos.Y) - center
                            ).Magnitude

                            if score < bestScore then
                                bestScore = score
                                target = model
                            end
                        end
                    end
                end
            end
        end

        if not target then
            targetLabel.Text = "Alvo: Nenhum encontrado"
            return
        end

        humanoid.AutoRotate = false
        enabled = true

        camera.CameraType = Enum.CameraType.Scriptable

    else
        enabled = false

        if humanoid and humanoid.Parent then
            humanoid.AutoRotate = oldAutoRotate
        end

        camera.CameraType = oldCameraType or Enum.CameraType.Custom
        camera.CameraSubject = oldCameraSubject or humanoid

        target = nil
    end

    stateLabel.Text = enabled and "STATUS: ON" or "STATUS: OFF"
    lockStatus.Text = enabled and "Aimlock: LIGADO" or "Aimlock: DESLIGADO"
end

panelLockButton.Text = enabled and "DESATIVAR LOCK ON" or "ATIVAR LOCK ON"

panelLockButton.Activated:Connect(function()
    setLock(not enabled)
end)

local lockButton = makeButton(
    lockPage,
    "OCULTAR / MOSTRAR PAINEL",
    UDim2.new(1, -20, 0, 40),
    UDim2.fromOffset(10, 55)
)

lockButton.Activated:Connect(function()
    aimPanel.Visible = not aimPanel.Visible
    panelOpen = aimPanel.Visible
end)

makeLabel(
    lockPage,
    "O alvo é escolhido uma vez ao ativar. Se ele desaparecer ou morrer, o Aimlock será desligado.",
    UDim2.new(1, -20, 0, 85),
    UDim2.fromOffset(10, 112),
    12
)

--==================================================
-- MARCADOR FIXO NA TELA
--==================================================

local marker = create("Frame", {
    Name = "FixedTargetMarker",
    Size = UDim2.fromOffset(100, 100),
    AnchorPoint = Vector2.new(0.5, 0.5),
    BackgroundTransparency = 1,
    Visible = false,
}, gui)

local function makeCorner(x, y, xSign, ySign)
    local thickness = 3
    local length = 19

    create("Frame", {
        Size = UDim2.fromOffset(length, thickness),
        Position = UDim2.fromOffset(
            xSign < 0 and x or x - length,
            y
        ),
        BackgroundColor3 = Color3.fromRGB(55, 255, 90),
        BorderSizePixel = 0,
    }, marker)

    create("Frame", {
        Size = UDim2.fromOffset(thickness, length),
        Position = UDim2.fromOffset(
            x,
            ySign < 0 and y or y - length
        ),
        BackgroundColor3 = Color3.fromRGB(55, 255, 90),
        BorderSizePixel = 0,
    }, marker)
end

makeCorner(0, 0, -1, -1)
makeCorner(100, 0, 1, -1)
makeCorner(0, 100, -1, 1)
makeCorner(100, 100, 1, 1)

--==================================================
-- CONFIGURAÇÕES
--==================================================

local settingsPage = newPage("Configurações")

local function addKeySetting(labelText, configName, y)
    makeLabel(
        settingsPage,
        labelText,
        UDim2.fromOffset(105, 32),
        UDim2.fromOffset(10, y),
        12
    ).TextXAlignment = Enum.TextXAlignment.Left

    local button = makeButton(
        settingsPage,
        CONFIG[configName].Name,
        UDim2.fromOffset(105, 30),
        UDim2.fromOffset(120, y)
    )

    button.Activated:Connect(function()
        capturing = configName
        button.Text = "Pressione..."
    end)

    return button
end

local lockKeyButton = addKeySetting("Tecla Aimlock:", "LockKey", 15)
local panelKeyButton = addKeySetting("Tecla Painel:", "PanelKey", 58)
local hubKeyButton = addKeySetting("Tecla Hub:", "HubKey", 101)

local markerButton = makeButton(
    settingsPage,
    "Marcador: ON",
    UDim2.new(1, -20, 0, 32),
    UDim2.fromOffset(10, 150)
)

markerButton.Activated:Connect(function()
    CONFIG.MarkerVisible = not CONFIG.MarkerVisible
    markerButton.Text = CONFIG.MarkerVisible and "Marcador: ON" or "Marcador: OFF"
end)

makeLabel(
    settingsPage,
    "Alcance do alvo: 100 studs",
    UDim2.new(1, -20, 0, 25),
    UDim2.fromOffset(10, 195),
    12
)

--==================================================
-- PÁGINA SOBRE
--==================================================

local aboutPage = newPage("Sobre")

makeLabel(
    aboutPage,
    "LOCK ON BANANA V7\n\nCriadores:\nMano chatos e ApexDel\n\nObrigado por utilizar!",
    UDim2.new(1, -20, 0, 140),
    UDim2.fromOffset(10, 15),
    15
)

local destroyButton = makeButton(
    aboutPage,
    "DESTRUIR SCRIPT",
    UDim2.new(1, -20, 0, 38),
    UDim2.fromOffset(10, 190)
)

--==================================================
-- ABAS
--==================================================

addTab("Início", 1)
addTab("Aimlock", 2)
addTab("Configurações", 3)
addTab("Sobre", 4)

showPage("Início")

--==================================================
-- CONTROLES DO HUB
--==================================================

local function toggleHub()
    if destroyed then return end

    main.Visible = not main.Visible
    hubOpen = main.Visible
end

local function togglePanel()
    if destroyed then return end

    aimPanel.Visible = not aimPanel.Visible
    panelOpen = aimPanel.Visible
end

closeButton.Activated:Connect(function()
    main.Visible = false
    hubOpen = false
end)

-- O botão flutuante pode ser arrastado e clicado.
local launcherMoved = makeDraggable(launcher, launcher)

launcher.Activated:Connect(function()
    if not launcherMoved() then
        toggleHub()
    end
end)

--==================================================
-- TECLAS
--==================================================

UIS.InputBegan:Connect(function(input, processed)
    if destroyed then return end
    if input.UserInputType ~= Enum.UserInputType.Keyboard then return end
    if UIS:GetFocusedTextBox() then return end

    if capturing then
        CONFIG[capturing] = input.KeyCode

        lockKeyButton.Text = CONFIG.LockKey.Name
        panelKeyButton.Text = CONFIG.PanelKey.Name
        hubKeyButton.Text = CONFIG.HubKey.Name

        capturing = nil
        return
    end

    if input.KeyCode == CONFIG.LockKey then
        setLock(not enabled)
    end

    if input.KeyCode == CONFIG.PanelKey then
        togglePanel()
    end

    if input.KeyCode == CONFIG.HubKey then
        toggleHub()
    end
end)

--==================================================
-- CÂMERA E ROTAÇÃO
--==================================================

local function isStunned()
    if not humanoid then return true end

    return humanoid.WalkSpeed <= 0.1
        or humanoid.PlatformStand
        or humanoid:GetAttribute("Stunned") == true
end

RunService:BindToRenderStep(
    "LockOnBANANA_Render",
    Enum.RenderPriority.Camera.Value + 1,
    function(dt)
        if destroyed or not enabled then
            marker.Visible = false
            return
        end

        if not target or not target.Parent then
            setLock(false)
            return
        end

        local targetHumanoid = target:FindFirstChildOfClass("Humanoid")
        local targetRoot = target:FindFirstChild("HumanoidRootPart")

        if not targetHumanoid or not targetRoot or targetHumanoid.Health <= 0 then
            setLock(false)
            return
        end

        if not character or not character.Parent then
            setLock(false)
            return
        end

        root = character:FindFirstChild("HumanoidRootPart")
        humanoid = character:FindFirstChildOfClass("Humanoid")

        if not root or not humanoid then
            setLock(false)
            return
        end

        -- Marcador de tamanho fixo em pixels.
        local screenPosition, onScreen =
            camera:WorldToViewportPoint(targetRoot.Position)

        marker.Visible =
            CONFIG.MarkerVisible
            and onScreen
            and screenPosition.Z > 0

        if marker.Visible then
            marker.Size = UDim2.fromOffset(100, 100)
            marker.Position = UDim2.fromOffset(
                screenPosition.X,
                screenPosition.Y
            )
        end

        targetLabel.Text = "Alvo: " .. target.Name

        -- Rotação do personagem.
        local targetPosition = targetRoot.Position
        local flatTarget = Vector3.new(
            targetPosition.X,
            root.Position.Y,
            targetPosition.Z
        )

        if not isStunned() then
            local direction = flatTarget - root.Position

            if direction.Magnitude > 0.01 then
                local desiredRotation = CFrame.lookAt(
                    root.Position,
                    flatTarget
                )

                local alpha = 1 - math.exp(
                    -CONFIG.RotationSmooth * dt
                )

                root.CFrame = root.CFrame:Lerp(
                    desiredRotation,
                    alpha
                )
            end
        end

        -- Câmera estilo Shift Lock.
        local lookDirection = (
            targetPosition - root.Position
        ).Unit

        local right = root.CFrame.RightVector
        local back = -root.CFrame.LookVector

        local SIDE = CONFIG.CameraSide

        local cameraPosition =
            root.Position
            + Vector3.new(0, CONFIG.CameraHeight, 0)
            + back * CONFIG.CameraDistance
            + right * (SIDE - 3.0)

        local desiredCamera = CFrame.lookAt(
            cameraPosition,
            targetPosition
        )

        local cameraAlpha = 1 - math.exp(
            -CONFIG.CameraSmooth * dt
        )

        camera.CFrame = camera.CFrame:Lerp(
            desiredCamera,
            cameraAlpha
        )
    end
)

--==================================================
-- DESTRUIR SISTEMA
--==================================================

local function destroySystem()
    if destroyed then return end

    setLock(false)
    destroyed = true

    pcall(function()
        RunService:UnbindFromRenderStep("LockOnBANANA_Render")
    end)

    gui:Destroy()

    script:Destroy()
end

destroyButton.Activated:Connect(destroySystem)

--==================================================
-- RESPAWN
--==================================================

player.CharacterAdded:Connect(function(newCharacter)
    if destroyed then return end

    if enabled then
        setLock(false)
    end

    character = newCharacter
    humanoid = newCharacter:WaitForChild("Humanoid")
    root = newCharacter:WaitForChild("HumanoidRootPart")
end)

print("LOCK ON BANANA V7 carregado!")
