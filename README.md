local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Workspace = game:GetService("Workspace")

local LocalPlayer = Players.LocalPlayer
local Camera = Workspace.CurrentCamera

-- Cấu hình hệ thống Lock-on
local Config = {
	Enabled = false,
	FOVRadius = 150, -- Bán kính vòng tròn định vị (pixel)
	Smoothness = 0.2, -- Độ mượt khi xoay camera (0.1 -> 1)
	MaxDistance = 200 -- Khoảng cách tối đa (studs)
}

-- 1. KHỞI TẠO GIAO DIỆN (UI - VUX)
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "VUX_LockOn_UI"
ScreenGui.ResetOnSpawn = false
ScreenGui.IgnoreGuiInset = true
ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")

-- Khung điều khiển chính
local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Size = UDim2.new(0, 180, 0, 85)
MainFrame.Position = UDim2.new(0, 20, 0.5, -42)
MainFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
MainFrame.BorderSizePixel = 0
MainFrame.Parent = ScreenGui

local UICorner = Instance.new("UICorner")
UICorner.CornerRadius = UDim.new(0, 8)
UICorner.Parent = MainFrame

-- Tiêu đề VUX
local TitleLabel = Instance.new("TextLabel")
TitleLabel.Size = UDim2.new(1, 0, 0, 35)
TitleLabel.BackgroundTransparency = 1
TitleLabel.Text = "VUX SYSTEM"
TitleLabel.TextColor3 = Color3.fromRGB(0, 255, 170)
TitleLabel.Font = Enum.Font.GothamBold
TitleLabel.TextSize = 16
TitleLabel.Parent = MainFrame

-- Nút Bật/Tắt
local ToggleButton = Instance.new("TextButton")
ToggleButton.Size = UDim2.new(0.85, 0, 0, 35)
ToggleButton.Position = UDim2.new(0.075, 0, 0, 40)
ToggleButton.BackgroundColor3 = Color3.fromRGB(200, 60, 60)
ToggleButton.Text = "Lock-on: TẮT"
ToggleButton.TextColor3 = Color3.fromRGB(255, 255, 255)
ToggleButton.Font = Enum.Font.GothamSemibold
ToggleButton.TextSize = 14
ToggleButton.Parent = MainFrame

local BtnCorner = Instance.new("UICorner")
BtnCorner.CornerRadius = UDim.new(0, 6)
BtnCorner.Parent = ToggleButton

-- Vòng tròn FOV ở giữa màn hình
local FOVCircle = Instance.new("Frame")
FOVCircle.Name = "FOVCircle"
FOVCircle.Size = UDim2.new(0, Config.FOVRadius * 2, 0, Config.FOVRadius * 2)
FOVCircle.AnchorPoint = Vector2.new(0.5, 0.5)
FOVCircle.Position = UDim2.new(0.5, 0, 0.5, 0)
FOVCircle.BackgroundTransparency = 1
FOVCircle.Visible = false
FOVCircle.Parent = ScreenGui

local CircleCorner = Instance.new("UICorner")
CircleCorner.CornerRadius = UDim.new(1, 0)
CircleCorner.Parent = FOVCircle

local CircleStroke = Instance.new("UIStroke")
CircleStroke.Color = Color3.fromRGB(0, 255, 170)
CircleStroke.Thickness = 1.5
CircleStroke.Parent = FOVCircle

-- Đường chỉ mục tiêu (Tracer Line)
local TargetLine = Instance.new("Frame")
TargetLine.Name = "TargetLine"
TargetLine.AnchorPoint = Vector2.new(0.5, 0.5)
TargetLine.BackgroundColor3 = Color3.fromRGB(255, 220, 0)
TargetLine.BorderSizePixel = 0
TargetLine.Visible = false
TargetLine.Parent = ScreenGui

-- Nhãn hiển thị tên mục tiêu đang khóa
local TargetNameLabel = Instance.new("TextLabel")
TargetNameLabel.Size = UDim2.new(0, 200, 0, 20)
TargetNameLabel.AnchorPoint = Vector2.new(0.5, 1)
TargetNameLabel.BackgroundTransparency = 1
TargetNameLabel.TextColor3 = Color3.fromRGB(255, 220, 0)
TargetNameLabel.Font = Enum.Font.GothamBold
TargetNameLabel.TextSize = 13
TargetNameLabel.Visible = false
TargetNameLabel.Parent = ScreenGui

-- 2. XỬ LÝ SỰ KIỆN NÚT BẤM
ToggleButton.MouseButton1Click:Connect(function()
	Config.Enabled = not Config.Enabled
	FOVCircle.Visible = Config.Enabled
	
	if Config.Enabled then
		ToggleButton.Text = "Lock-on: BẬT"
		ToggleButton.BackgroundColor3 = Color3.fromRGB(45, 180, 100)
	else
		ToggleButton.Text = "Lock-on: TẮT"
		ToggleButton.BackgroundColor3 = Color3.fromRGB(200, 60, 60)
		TargetLine.Visible = false
		TargetNameLabel.Visible = false
	end
end)

-- 3. HÀM TÌM MỤC TIÊU NPC / DUMMY TRONG VÒNG TRÒN
local function GetClosestTarget()
	local closestTarget = nil
	local shortestScreenDist = Config.FOVRadius
	local screenCenter = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)

	for _, obj in ipairs(Workspace:GetChildren()) do
		-- Chỉ tìm các Model có Humanoid và không phải nhân vật của chính bạn
		if obj:IsA("Model") and obj ~= LocalPlayer.Character then
			local humanoid = obj:FindFirstChildOfClass("Humanoid")
			local head = obj:FindFirstChild("Head")
			
			if humanoid and humanoid.Health > 0 and head then
				local worldDist = (head.Position - Camera.CFrame.Position).Magnitude
				if worldDist <= Config.MaxDistance then
					local screenPos, onScreen = Camera:WorldToViewportPoint(head.Position)
					if onScreen then
						local screenDist = (Vector2.new(screenPos.X, screenPos.Y) - screenCenter).Magnitude
						if screenDist < shortestScreenDist then
							shortestScreenDist = screenDist
							closestTarget = head
						end
					end
				end
			end
		end
	end

	return closestTarget
end

-- 4. VÒNG LẶP CẬP NHẬT CAMERA VÀ ĐƯỜNG CHỈ MỤC TIÊU
RunService.RenderStepped:Connect(function()
	if not Config.Enabled then return end

	local targetHead = GetClosestTarget()
	
	if targetHead then
		local screenPos, onScreen = Camera:WorldToViewportPoint(targetHead.Position)
		local screenCenter = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
		local targetVec = Vector2.new(screenPos.X, screenPos.Y)

		-- Vẽ đường nối từ tâm vòng tròn đến đầu mục tiêu
		local distance = (targetVec - screenCenter).Magnitude
		local midPoint = (screenCenter + targetVec) / 2
		local angle = math.atan2(targetVec.Y - screenCenter.Y, targetVec.X - screenCenter.X)

		TargetLine.Size = UDim2.new(0, distance, 0, 2)
		TargetLine.Position = UDim2.new(0, midPoint.X, 0, midPoint.Y)
		TargetLine.Rotation = math.deg(angle)
		TargetLine.Visible = true

		-- Hiển thị tên mục tiêu phía trên đầu
		TargetNameLabel.Text = "Mục tiêu: " .. targetHead.Parent.Name
		TargetNameLabel.Position = UDim2.new(0, targetVec.X, 0, targetVec.Y - 15)
		TargetNameLabel.Visible = true

		-- Xoay nhẹ Camera hướng về mục tiêu
		local targetCFrame = CFrame.new(Camera.CFrame.Position, targetHead.Position)
		Camera.CFrame = Camera.CFrame:Lerp(targetCFrame, Config.Smoothness)
	else
		TargetLine.Visible = false
		TargetNameLabel.Visible = false
	end
end)
