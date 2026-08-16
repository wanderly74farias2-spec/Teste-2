-- Carrega a biblioteca Rayfield UI
local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

-- Cria a Janela Principal com o nome Raul Hub
local Window = Rayfield:CreateWindow({
   Name = "Raul Hub | Painel Principal",
   LoadingTitle = "Raul Hub",
   LoadingSubtitle = "Inicializando sistemas...",
   ConfigurationSaving = {
      Enabled = false,
   },
   Discord = {
      Enabled = false
   },
   KeySystem = false
})

-- Cria a Aba de Movimentação
local MoveTab = Window:CreateTab("Movimentação", 4483362458)

-- Lógica para alterar a velocidade
local LocalPlayer = game.Players.LocalPlayer

MoveTab:CreateInput({
   Name = "Velocidade de Caminhada (WalkSpeed)",
   PlaceholderText = "Digite a velocidade ex: 16, 50, 100",
   RemoveTextAfterFocusLost = false,
   Callback = function(Text)
      local speedNumber = tonumber(Text)
      if speedNumber then
         if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid") then
            LocalPlayer.Character.Humanoid.WalkSpeed = speedNumber
         end
      end
   end,
})

-- Botão Flutuante (Raul Hub) para Abrir e Fechar
local ScreenGui = Instance.new("ScreenGui")
local ToggleButton = Instance.new("TextButton")
local UICorner = Instance.new("UICorner")

ScreenGui.Name = "RaulHubToggleGui"
ScreenGui.Parent = game.CoreGui
ScreenGui.ResetOnSpawn = false

ToggleButton.Name = "ToggleButton"
ToggleButton.Parent = ScreenGui
ToggleButton.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
ToggleButton.Position = UDim2.new(0, 15, 0.5, -20)
ToggleButton.Size = UDim2.new(0, 100, 0, 40)
ToggleButton.Font = Enum.Font.SourceSansBold
ToggleButton.Text = "RAUL HUB"
ToggleButton.TextColor3 = Color3.fromRGB(255, 255, 255)
ToggleButton.TextSize = 14.00

UICorner.CornerRadius = UDim.new(0, 8)
UICorner.Parent = ToggleButton

-- Alternar visibilidade do painel
ToggleButton.MouseButton1Click:Connect(function()
   Rayfield:Toggle()
end)

-- Notificação de confirmação
Rayfield:Notify({
   Title = "Raul Hub",
   Content = "Script ativado com sucesso! Clique no botão lateral para abrir/fechar.",
   Duration = 5,
   Image = 4483362458,
})
