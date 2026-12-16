-- VUX Aim Skill + FOV Circle (No Camera Lock)
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")
local Camera = workspace.CurrentCamera

-- Cấu hình
local Config = {
	Enabled = false,
	ShowFOV = true,
	FOVRadius = 150, -- Bán kính vòng tròn aim (pixel)
	MaxDistance = 300,
	SmoothTurn = false,
	TurnSpeed = 30,
	TeamCheck = true,
}

-- Tạo ScreenGui
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "VUX_UI"
ScreenGui.ResetOnSpawn = false
ScreenGui.IgnoreGuiInset = true
ScreenGui.Parent = PlayerGui

-- Vòng tròn FOV ở giữa màn hình
local FOVFrame = Instance.new("Frame")
FOVFrame.Name = "FOVCircle"
FOVFrame.AnchorPoint = Vector2.new(0.5, 0.5)
FOVFrame.Position = UDim2.new(0.5, 0, 0.5, 0)
FOVFrame.Size = UDim2.new(0, Config.FOVRadius * 2, 0, Config.FOVRadius * 2)
FOVFrame.BackgroundTransparency = 1
FOVFrame.Visible = Config.ShowFOV
FOVFrame.Parent = ScreenGui

local FOVCorner = Instance.new("UICorner")
FOVCorner.CornerRadius = UDim.new(1, 0)
FOVCorner.Parent = FOVFrame

local FOVStroke = Instance.new("UIStroke")
FOVStroke.Color = Color3.fromRGB(0, 220, 255)
FOVStroke.Thickness = 1.5
FOVStroke.Transparency = 0.2
FOVStroke.Parent = FOVFrame

-- Bảng điều khiển VUX
local MainFrame = Instance.new("Frame")
MainFrame.Name = "VUXMain"
MainFrame.Size = UDim2.new(0, 185, 0, 114)
MainFrame.Position = UDim2.new(1, -200, 0.16, 0)
MainFrame.BackgroundColor3 = Color3.fromRGB(20, 22, 28)
MainFrame.BorderSizePixel = 0
MainFrame.Active = true
MainFrame.Draggable = true
MainFrame.Parent = ScreenGui

local MainCorner = Instance.new("UICorner")
MainCorner.CornerRadius = UDim.new(0, 8)
MainCorner.Parent = MainFrame

local MainStroke = Instance.new("UIStroke")
MainStroke.Color = Color3.fromRGB(0, 220, 255)
MainStroke.Thickness = 1
MainStroke.Transparency = 0.6
MainStroke.Parent = MainFrame

-- Tiêu đề VUX + nút thu gọn
local TitleLabel = Instance.new("TextLabel")
TitleLabel.Name = "Title"
TitleLabel.Size = UDim2.new(1, -40, 0, 26)
TitleLabel.Position = UDim2.new(0, 10, 0, 4)
TitleLabel.BackgroundTransparency = 1
TitleLabel.Text = "VUX"
TitleLabel.TextColor3 = Color3.fromRGB(0, 220, 255)
TitleLabel.Font = Enum.Font.GothamBold
TitleLabel.TextSize = 15
TitleLabel.TextXAlignment = Enum.TextXAlignment.Left
TitleLabel.Parent = MainFrame

local MinimizeBtn = Instance.new("TextButton")
MinimizeBtn.Name = "MinimizeBtn"
MinimizeBtn.Size = UDim2.new(0, 24, 0, 22)
MinimizeBtn.Position = UDim2.new(1, -30, 0, 6)
MinimizeBtn.BackgroundColor3 = Color3.fromRGB(35, 39, 48)
MinimizeBtn.Text = "-"
MinimizeBtn.TextColor3 = Color3.fromRGB(230, 230, 230)
MinimizeBtn.Font = Enum.Font.GothamBold
MinimizeBtn.TextSize = 14
MinimizeBtn.Parent = MainFrame

local MinCorner = Instance.new("UICorner")
MinCorner.CornerRadius = UDim.new(0, 5)
MinCorner.Parent = MinimizeBtn

-- Nút 1: Bật/Tắt Aim Skill
local AimToggleBtn = Instance.new("TextButton")
AimToggleBtn.Name = "AimToggleBtn"
AimToggleBtn.Size = UDim2.new(1, -16, 0, 32)
AimToggleBtn.Position = UDim2.new(0, 8, 0, 36)
AimToggleBtn.BackgroundColor3 = Color3.fromRGB(45, 50, 62)
AimToggleBtn.Text = "Aim Skill: OFF"
AimToggleBtn.TextColor3 = Color3.fromRGB(245, 245, 245)
AimToggleBtn.Font = Enum.Font.GothamSemibold
AimToggleBtn.TextSize = 13
AimToggleBtn.Parent = MainFrame

local AimCorner = Instance.new("UICorner")
AimCorner.CornerRadius = UDim.new(0, 6)
AimCorner.Parent = AimToggleBtn

-- Nút 2: Bật/Tắt Vòng Tròn FOV
local FOVToggleBtn = Instance.new("TextButton")
FOVToggleBtn.Name = "FOVToggleBtn"
FOVToggleBtn.Size = UDim2.new(1, -16, 0, 32)
FOVToggleBtn.Position = UDim2.new(0, 8, 0, 74)
FOVToggleBtn.BackgroundColor3 = Color3.fromRGB(0, 135, 175)
FOVToggleBtn.Text = "Vong FOV: ON"
FOVToggleBtn.TextColor3 = Color3.fromRGB(245, 245, 245)
FOVToggleBtn.Font = Enum.Font.GothamSemibold
FOVToggleBtn.TextSize = 13
FOVToggleBtn.Parent = MainFrame

local FOVBtnCorner = Instance.new("UICorner")
FOVBtnCorner.CornerRadius = UDim.new(0, 6)
FOVBtnCorner.Parent = FOVToggleBtn

-- Cập nhật giao diện các nút
local function updateUI()
	if Config.Enabled then
		AimToggleBtn.Text = "Aim Skill: ON"
		AimToggleBtn.BackgroundColor3 = Color3.fromRGB(0, 155, 110)
	else
		AimToggleBtn.Text = "Aim Skill: OFF"
		AimToggleBtn.BackgroundColor3 = Color3.fromRGB(45, 50, 62)
	end

	if Config.ShowFOV then
		FOVToggleBtn.Text = "Vong FOV: ON"
		FOVToggleBtn.BackgroundColor3 = Color3.fromRGB(0, 135, 175)
		FOVFrame.Visible = true
	else
		FOVToggleBtn.Text = "Vong FOV: OFF"
		FOVToggleBtn.BackgroundColor3 = Color3.fromRGB(45, 50, 62)
		FOVFrame.Visible = false
	end
end

AimToggleBtn.MouseButton1Click:Connect(function()
	Config.Enabled = not Config.Enabled
	updateUI()
end)

FOVToggleBtn.MouseButton1Click:Connect(function()
	Config.ShowFOV = not Config.ShowFOV
	updateUI()
end)

local isMinimized = false
MinimizeBtn.MouseButton1Click:Connect(function()
	isMinimized = not isMinimized
	AimToggleBtn.Visible = not isMinimized
	FOVToggleBtn.Visible = not isMinimized
	if isMinimized then
		MinimizeBtn.Text = "+"
		MainFrame.Size = UDim2.new(0, 185, 0, 34)
	else
		MinimizeBtn.Text = "-"
		MainFrame.Size = UDim2.new(0, 185, 0, 114)
	end
end)

-- Tìm người chơi gần tâm vòng tròn FOV nhất (trong bán kính FOVRadius)
local function getClosestTargetInFOV()
	local char = LocalPlayer.Character
	local root = char and char:FindFirstChild("HumanoidRootPart")
	if not root then return nil end

	local cam = workspace.CurrentCamera
	if not cam then return nil end

	local viewportSize = cam.ViewportSize
	local screenCenter = Vector2.new(viewportSize.X / 2, viewportSize.Y / 2)

	local bestTarget = nil
	local shortestScreenDist = Config.FOVRadius

	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer then
			if Config.TeamCheck and LocalPlayer.Team
