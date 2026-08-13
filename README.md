-- PAINEL EB
-- Use este código somente no seu próprio jogo.

local Players = game:GetService("Players")
local player = Players.LocalPlayer

local gui = Instance.new("ScreenGui")
gui.Name = "PainelEB"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local abrir = Instance.new("TextButton")
abrir.Size = UDim2.fromOffset(150, 45)
abrir.Position = UDim2.fromOffset(20, 200)
abrir.Text = "⭐ PAINEL EB"
abrir.TextSize = 18
abrir.BackgroundColor3 = Color3.fromRGB(10, 10, 10)
abrir.TextColor3 = Color3.new(1, 1, 1)
abrir.Parent = gui

local painel = Instance.new("Frame")
painel.Size = UDim2.fromOffset(330, 250)
painel.Position = UDim2.new(.5, -165, .5, -125)
painel.BackgroundColor3 = Color3.fromRGB(10, 10, 10)
painel.Visible = false
painel.Parent = gui

local titulo = Instance.new("TextLabel")
titulo.Size = UDim2.new(1, 0, 0, 50)
titulo.BackgroundTransparency = 1
titulo.Text = "⭐ PAINEL EB"
titulo.TextColor3 = Color3.new(1, 1, 1)
titulo.TextSize = 25
titulo.Parent = painel

local function botao(texto, y)
	local b = Instance.new("TextButton")
	b.Size = UDim2.fromOffset(260, 45)
	b.Position = UDim2.fromOffset(35, y)
	b.Text = texto
	b.TextSize = 17
	b.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
	b.TextColor3 = Color3.new(1, 1, 1)
	b.Parent = painel
	return b
end

local lixo = botao("🗑️ AUTO FARM LIXO: OFF", 65)
local grama = botao("🌱 AUTO FARM GRAMA: OFF", 120)
local fechar = botao("FECHAR", 175)

local lixoAtivo = false
local gramaAtivo = false

lixo.MouseButton1Click:Connect(function()
	lixoAtivo = not lixoAtivo
	lixo.Text = lixoAtivo
		and "🗑️ AUTO FARM LIXO: ON"
		or "🗑️ AUTO FARM LIXO: OFF"
end)

grama.MouseButton1Click:Connect(function()
	gramaAtivo = not gramaAtivo
	grama.Text = gramaAtivo
		and "🌱 AUTO FARM GRAMA: ON"
		or "🌱 AUTO FARM GRAMA: OFF"
end)

abrir.MouseButton1Click:Connect(function()
	painel.Visible = true
	abrir.Visible = false
end)

fechar.MouseButton1Click:Connect(function()
	painel.Visible = false
	abrir.Visible = true
end)
