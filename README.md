local TweenService = game:GetService("TweenService")

local ScreenGui = Instance.new("ScreenGui")
local Frame = Instance.new("Frame")
local UICorner = Instance.new("UICorner")
local UIStroke = Instance.new("UIStroke")
local Title = Instance.new("TextLabel")

local TeamButton = Instance.new("TextButton")
local DribbleButton = Instance.new("TextButton")
local CloseButton = Instance.new("TextButton")

ScreenGui.Name = "KilluADAS"
ScreenGui.Parent = game.CoreGui

Frame.Parent = ScreenGui
Frame.BackgroundColor3 = Color3.fromRGB(15,15,15)
Frame.Position = UDim2.new(0.35,0,0.3,0)
Frame.Size = UDim2.new(0,260,0,210)
Frame.Active = true
Frame.Draggable = true

UICorner.Parent = Frame
UICorner.CornerRadius = UDim.new(0,18)

UIStroke.Parent = Frame
UIStroke.Thickness = 2
UIStroke.Color = Color3.fromRGB(0,170,255)

Title.Parent = Frame
Title.BackgroundTransparency = 1
Title.Size = UDim2.new(1,0,0,35)
Title.Text = "KilluADAS"
Title.Font = Enum.Font.GothamBold
Title.TextScaled = true
Title.TextColor3 = Color3.fromRGB(255,255,255)

CloseButton.Parent = Frame
CloseButton.Size = UDim2.new(0,30,0,30)
CloseButton.Position = UDim2.new(0.86,0,0.02,0)
CloseButton.Text = "X"
CloseButton.TextScaled = true
CloseButton.Font = Enum.Font.GothamBold
CloseButton.BackgroundColor3 = Color3.fromRGB(255,50,50)
CloseButton.TextColor3 = Color3.fromRGB(255,255,255)

TeamButton.Parent = Frame
TeamButton.Size = UDim2.new(0,210,0,45)
TeamButton.Position = UDim2.new(0.1,0,0.28,0)
TeamButton.Text = "Entrar Blue"
TeamButton.TextScaled = true
TeamButton.Font = Enum.Font.GothamBold
TeamButton.BackgroundColor3 = Color3.fromRGB(0,170,255)
TeamButton.TextColor3 = Color3.fromRGB(255,255,255)

DribbleButton.Parent = Frame
DribbleButton.Size = UDim2.new(0,210,0,45)
DribbleButton.Position = UDim2.new(0.1,0,0.58,0)
DribbleButton.Text = "Auto Dribble OFF"
DribbleButton.TextScaled = true
DribbleButton.Font = Enum.Font.GothamBold
DribbleButton.BackgroundColor3 = Color3.fromRGB(80,80,80)
DribbleButton.TextColor3 = Color3.fromRGB(255,255,255)

local autoDribble = false

spawn(function()
	while true do
		for i = 0,255,5 do
			UIStroke.Color = Color3.fromRGB(0,i,255)
			wait()
		end
		
		for i = 255,0,-5 do
			UIStroke.Color = Color3.fromRGB(0,i,255)
			wait()
		end
	end
end)

TeamButton.MouseButton1Click:Connect(function()
	for i,v in pairs(game:GetDescendants()) do
		if v:IsA("RemoteEvent") then
			pcall(function()
				v:FireServer("Blue")
			end)
		end
	end
end)

DribbleButton.MouseButton1Click:Connect(function()
	autoDribble = not autoDribble
	
	if autoDribble then
		DribbleButton.Text = "Auto Dribble ON"
		DribbleButton.BackgroundColor3 = Color3.fromRGB(0,170,0)
	else
		DribbleButton.Text = "Auto Dribble OFF"
		DribbleButton.BackgroundColor3 = Color3.fromRGB(80,80,80)
	end
end)

spawn(function()
	while wait() do
		if autoDribble then
			keypress(0x45)
			wait(0.1)
			keyrelease(0x45)
		end
	end
end)

CloseButton.MouseButton1Click:Connect(function()
	Frame.Visible = false
	
	local OpenButton = Instance.new("TextButton")
	OpenButton.Parent = ScreenGui
	OpenButton.Size = UDim2.new(0,60,0,60)
	OpenButton.Position = UDim2.new(0.02,0,0.5,0)
	OpenButton.Text = "GUI"
	OpenButton.TextScaled = true
	OpenButton.BackgroundColor3 = Color3.fromRGB(0,170,255)
	OpenButton.TextColor3 = Color3.fromRGB(255,255,255)
	OpenButton.Font = Enum.Font.GothamBold
	
	local OpenCorner = Instance.new("UICorner")
	OpenCorner.Parent = OpenButton
	OpenCorner.CornerRadius = UDim.new(1,0)
	
	OpenButton.MouseButton1Click:Connect(function()
		Frame.Visible = true
		OpenButton:Destroy()
	end)
end)
```
