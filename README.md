local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local UserInputService = game:GetService("UserInputService")

-- Permitted User IDs
local PermittedUserIDs = {
  [5614850516] = true,
  [7043969758] = true
}

-- Check if current player is permitted
local function IsPermittedUser(player)
  return PermittedUserIDs[player.UserId] or false
end

-- Create Admin GUI
local function CreateAdminGUI()
  local ScreenGui = Instance.new("ScreenGui")
  ScreenGui.Name = "ArizenCv Hub"
  ScreenGui.Parent = LocalPlayer.PlayerGui
  ScreenGui.Enabled = false

  local Frame = Instance.new("Frame")
  Frame.Size = UDim2.new(0.5, 0, 0.5, 0)
  Frame.Position = UDim2.new(0.25, 0, 0.25, 0)
  Frame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
  Frame.Parent = ScreenGui

  local Title = Instance.new("TextLabel")
  Title.Text = "ArizenCv Hub"
  Title.Size = UDim2.new(1, 0, 0.1, 0)
  Title.Position = UDim2.new(0, 0, 0, 0)
  Title.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
  Title.TextColor3 = Color3.fromRGB(255, 255, 255)
  Title.Parent = Frame

  return ScreenGui
end

-- Initialize Admin GUI
local AdminGUI = CreateAdminGUI()

-- Toggle GUI Function
local function ToggleAdminGUI()
  if not IsPermittedUser(LocalPlayer) then
    print("You are not authorized to use this GUI")
    return
  end

  AdminGUI.Enabled = not AdminGUI.Enabled
end

-- Keybind for GUI
UserInputService.InputBegan:Connect(function(input, gameProcessed)
  if input.KeyCode == Enum.KeyCode.B and not gameProcessed then
    ToggleAdminGUI()
  end
end)

-- Custom Admin Commands
local function ExecuteAdminCommand(command)
  if not IsPermittedUser(LocalPlayer) then
    return
  end

  local commands = {
    ["kill"] = function(target)
      if target then
        target.Character:BreakJoints()
      end
    end,
    ["teleport"] = function(target, destination)
      if target and destination then
        target.Character:SetPrimaryPartCFrame(destination.CFrame)
      end
    end,
    ["god"] = function(target)
      if target then
        local humanoid = target.Character:FindFirstChildOfClass("Humanoid")
        if humanoid then
          humanoid.MaxHealth = math.huge
          humanoid.Health = math.huge
        end
      end
    end
  }

  local args = {}
  for arg in command:gmatch("%S+") do
    table.insert(args, arg)
  end

  local commandName = table.remove(args, 1)
  local commandFunc = commands[commandName]

  if commandFunc then
    commandFunc(unpack(args))
  end
end

-- Loadstring function for remote execution
local function LoadAdminGUI()
  return AdminGUI
end

return LoadAdminGUI
