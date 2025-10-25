
local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer

-- Limpiar GUI anterior
if game:GetService("CoreGui"):FindFirstChild("SpawnerBreirotGUI") then
    game:GetService("CoreGui").SpawnerBreirotGUI:Destroy()
end

-- Crear ScreenGui
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "SpawnerBreirotGUI"
screenGui.ResetOnSpawn = false
screenGui.Parent = game:GetService("CoreGui")

-- Crear Frame
local frame = Instance.new("Frame")
frame.Size = UDim2.fromOffset(350,250)
frame.Position = UDim2.fromScale(0.05,0.2)
frame.BackgroundColor3 = Color3.fromRGB(50,50,50)
frame.BorderSizePixel = 0
frame.Parent = screenGui

-- Título
local title = Instance.new("TextLabel")
title.Size = UDim2.fromScale(1,0.2)
title.Position = UDim2.fromScale(0,0)
title.BackgroundTransparency = 1
title.Text = "SPAWNER BREIROT EXCLUSIVO"
title.TextScaled = true
title.TextColor3 = Color3.fromRGB(255,255,255)
title.Font = Enum.Font.GothamBold
title.Parent = frame

-- Función para crear botones
local function createButton(text, posY, callback)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.fromScale(0.9,0.2)
    btn.Position = UDim2.fromScale(0.05,posY)
    btn.Text = text
    btn.TextScaled = true
    btn.BackgroundColor3 = Color3.fromRGB(100,100,100)
    btn.TextColor3 = Color3.fromRGB(255,255,255)
    btn.Parent = frame
    btn.MouseButton1Click:Connect(callback)
end

-- Botón 1: Spawner Breirot
createButton("SPAWNER BREIROT", 0.25, function()
    print("Breirot spawneado!")
end)

-- Botón 2: Eventos
createButton("EVENTOS", 0.5, function()
    local eventos = {"Evento 1: Robo", "Evento 2: Carrera", "Evento 3: Desafío"}
    for i,v in pairs(eventos) do
        print(v)
    end
end)

-- Botón 3: Dar Monedas
createButton("DAR MONEDAS", 0.75, function()
    if not LocalPlayer:FindFirstChild("leaderstats") then
        local stats = Instance.new("Folder")
        stats.Name = "leaderstats"
        stats.Parent = LocalPlayer
        local monedas = Instance.new("IntValue")
        monedas.Name = "Monedas"
        monedas.Value = 0
        monedas.Parent = stats
    end
    LocalPlayer.leaderstats.Monedas.Value += 100
    print("¡100 monedas agregadas!")
end)

print("Spawner Breirot GUI cargada correctamente!")
]])()
