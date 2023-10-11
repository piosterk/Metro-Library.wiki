```lua
local LocalPlayer = game.Players.LocalPlayer
local TargetPlayer = nil

local MetroLibrary = loadstring(game:HttpGet("https://github.com/piosterk/Metro-Library/raw/main/source.lua"))()

local Window = MetroLibrary:Window({
	Name = "Trollex Panel",
	Size = UDim2.new(0, 450, 0, 350)
})

local MainTab = Window:Tab({
	Name = "Main",
	Image = "rbxassetid://7072707514"
})

local PlayersTab = Window:Tab({
	Name = "Players",
	Image = "rbxassetid://7072988037"
})

local CharacterSection = MainTab:Section({
	Name = "Character"
})

local CharacterSubSection = CharacterSection:SubSection({
	Name = "Character"
})

local TargetSection = PlayersTab:Section({
	Name = "Target"
})

local TargetSubSection = TargetSection:SubSection({
	Name = "Target",
	Size = UDim2.new(1, 0, 0, 0)
})

local WalkSpeedSlider = CharacterSubSection:Slider({
	Name = "WalkSpeed",
	Minimum = 8,
	Maximum = 1000,
	Default = math.floor(LocalPlayer.Character.Humanoid.WalkSpeed * 100) / 100,
	Callback = function(Value)
		LocalPlayer.Character.Humanoid.WalkSpeed = Value
	end
})

local JumpPowerSlider = CharacterSubSection:Slider({
	Name = "JumpPower",
	Minimum = 45,
	Maximum = 1000,
	Default = LocalPlayer.Character.Humanoid.JumpPower,
	Callback = function(Value)
		LocalPlayer.Character.Humanoid.JumpPower = Value
	end
})

local HipHeightSlider = CharacterSubSection:Slider({
	Name = "HipHeight",
	Minimum = 1,
	Maximum = 1000,
	Default = LocalPlayer.Character.Humanoid.HipHeight,
	Callback = function(Value)
		LocalPlayer.Character.Humanoid.HipHeight = Value
	end
})


local TargetPlayerfield = TargetSubSection:Playerfield({
	Callback = function(Value)
		TargetPlayer = Value
	end
})

local TargetHorizontalAlignment = TargetSubSection:HorizontalAlignment()

TargetHorizontalAlignment:Button({
	Name = "Goto",
	Callback = function()
		if TargetPlayer then
			LocalPlayer.Character.Humanoid.RootPart.CFrame = TargetPlayer.Character.PrimaryPart.CFrame
		end
	end
})

TargetHorizontalAlignment:Button({
	Name = "View",
	Callback = function()
		if workspace.CurrentCamera.CameraSubject ~= TargetPlayer.Character.Humanoid then
			workspace.CurrentCamera.CameraSubject = TargetPlayer.Character.Humanoid
		else
			workspace.CurrentCamera.CameraSubject = LocalPlayer.Character.Humanoid
		end
	end
})

TargetHorizontalAlignment:Button({
	Name = "Fling",
	Callback = function()
		-- Code it yourself
	end
})
```
