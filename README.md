-- Pixel Hub | Steal a Brainrot Completo
local Players = game:GetService("Players")
local TeleportService = game:GetService("TeleportService")
local LocalPlayer = Players.LocalPlayer

-- ScreenGui
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Parent = game.CoreGui

-- Main Frame
local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, 260, 0, 270)
MainFrame.Position = UDim2.new(0.3, 0, 0.3, 0)
MainFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
MainFrame.BorderSizePixel = 0
MainFrame.Active = true
MainFrame.Draggable = true
MainFrame.Parent = ScreenGui

local UICorner = Instance.new("UICorner")
UICorner.CornerRadius = UDim.new(0, 12)
UICorner.Parent = MainFrame

local UIStroke = Instance.new("UIStroke")
UIStroke.Thickness = 2
UIStroke.Color = Color3.fromRGB(200, 0, 0)
UIStroke.Parent = MainFrame

-- Título
local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, 0, 0, 25)
Title.BackgroundTransparency = 1
Title.Text = "Pixel Hub | Steal a Brainrot"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.Font = Enum.Font.GothamBold
Title.TextSize = 14
Title.Parent = MainFrame

-- Caixa de texto para teleport
local TextBox = Instance.new("TextBox")
TextBox.Size = UDim2.new(0, 220, 0, 30)
TextBox.Position = UDim2.new(0, 20, 0, 35)
TextBox.PlaceholderText = "-412, -6, 106"
TextBox.TextColor3 = Color3.fromRGB(255, 255, 255)
TextBox.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
TextBox.BorderSizePixel = 0
TextBox.Parent = MainFrame

local CornerBox = Instance.new("UICorner")
CornerBox.CornerRadius = UDim.new(0, 8)
CornerBox.Parent = TextBox

-- Botão teleport
local TeleportBtn = Instance.new("TextButton")
TeleportBtn.Size = UDim2.new(0, 220, 0, 30)
TeleportBtn.Position = UDim2.new(0, 20, 0, 75)
TeleportBtn.Text = "Teleport"
TeleportBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
TeleportBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
TeleportBtn.Parent = MainFrame

local CornerBtn = Instance.new("UICorner")
CornerBtn.CornerRadius = UDim.new(0, 8)
CornerBtn.Parent = TeleportBtn

TeleportBtn.MouseButton1Click:Connect(function()
	local coords = string.split(TextBox.Text, ",")
	if #coords == 3 and LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
		local x, y, z = tonumber(coords[1]), tonumber(coords[2]), tonumber(coords[3])
		if x and y and z then
			LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(x, y, z)
		end
	end
end)

-- Toggle Speed
local SpeedToggle = Instance.new("TextButton")
SpeedToggle.Size = UDim2.new(0, 220, 0, 30)
SpeedToggle.Position = UDim2.new(0, 20, 0, 115)
SpeedToggle.Text = "Speed OFF"
SpeedToggle.TextColor3 = Color3.fromRGB(255, 255, 255)
SpeedToggle.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
SpeedToggle.Parent = MainFrame

local CornerToggle = Instance.new("UICorner")
CornerToggle.CornerRadius = UDim.new(0, 8)
CornerToggle.Parent = SpeedToggle

local running = false
SpeedToggle.MouseButton1Click:Connect(function()
	running = not running
	SpeedToggle.Text = running and "Speed ON" or "Speed OFF"
end)

task.spawn(function()
	while true do
		task.wait(0.1)
		if running and LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid") then
			LocalPlayer.Character.Humanoid.WalkSpeed = 57
		end
	end
end)

-- Toggle Noclip
local NoclipToggle = Instance.new("TextButton")
NoclipToggle.Size = UDim2.new(0, 220, 0, 30)
NoclipToggle.Position = UDim2.new(0, 20, 0, 155)
NoclipToggle.Text = "Noclip OFF"
NoclipToggle.TextColor3 = Color3.fromRGB(255, 255, 255)
NoclipToggle.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
NoclipToggle.Parent = MainFrame

local CornerNoclip = Instance.new("UICorner")
CornerNoclip.CornerRadius = UDim.new(0, 8)
CornerNoclip.Parent = NoclipToggle

local noclipping = false
NoclipToggle.MouseButton1Click:Connect(function()
	noclipping = not noclipping
	NoclipToggle.Text = noclipping and "Noclip ON" or "Noclip OFF"
end)

task.spawn(function()
	while true do
		task.wait(0.1)
		if noclipping and LocalPlayer.Character then
			for _, part in pairs(LocalPlayer.Character:GetDescendants()) do
				if part:IsA("BasePart") and part.CanCollide == true then
					part.CanCollide = false
				end
			end
		end
	end
end)

-- Botão Rejoin
local RejoinBtn = Instance.new("TextButton")
RejoinBtn.Size = UDim2.new(0, 220, 0, 30)
RejoinBtn.Position = UDim2.new(0, 20, 0, 195)
RejoinBtn.Text = "Rejoin"
RejoinBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
RejoinBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
RejoinBtn.Parent = MainFrame

local CornerRejoin = Instance.new("UICorner")
CornerRejoin.CornerRadius = UDim.new(0, 8)
CornerRejoin.Parent = RejoinBtn

RejoinBtn.MouseButton1Click:Connect(function()
	TeleportService:TeleportToPlaceInstance(game.PlaceId, game.JobId, LocalPlayer)
end)

-- Botão Server Hop
local HopBtn = Instance.new("TextButton")
HopBtn.Size = UDim2.new(0, 220, 0, 30)
HopBtn.Position = UDim2.new(0, 20, 0, 235)
HopBtn.Text = "Server Hop"
HopBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
HopBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
HopBtn.Parent = MainFrame

local CornerHop = Instance.new("UICorner")
CornerHop.CornerRadius = UDim.new(0, 8)
CornerHop.Parent = HopBtn

HopBtn.MouseButton1Click:Connect(function()
	TeleportService:Teleport(game.PlaceId, LocalPlayer)
end)

-- Botão Minimizar / Abrir
local MinBtn = Instance.new("TextButton")
MinBtn.Size = UDim2.new(0, 50, 0, 30)
MinBtn.Position = UDim2.new(0.3, 0, 0.25, 0)
MinBtn.Text = "─"
MinBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
MinBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
MinBtn.BorderSizePixel = 0
MinBtn.Active = true
MinBtn.Draggable = true
MinBtn.Parent = ScreenGui

local CornerMin = Instance.new("UICorner")
CornerMin.CornerRadius = UDim.new(0, 8)
CornerMin.Parent = MinBtn

local guiVisible = true
MinBtn.MouseButton1Click:Connect(function()
	guiVisible = not guiVisible
	MainFrame.Visible = guiVisible
end)
