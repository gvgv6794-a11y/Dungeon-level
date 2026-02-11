# Dungeon-level
-- ========== GUI TOGGLE (เพิ่มอย่างเดียว ไม่แก้โค้ดเดิม) ==========
_G.ENABLED = true

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local player = Players.LocalPlayer

local gui = Instance.new("ScreenGui")
gui.Name = "ToggleMobileGui"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local btn = Instance.new("TextButton")
btn.Size = UDim2.fromOffset(180, 50)
btn.Position = UDim2.fromScale(0.5, 0.8)
btn.AnchorPoint = Vector2.new(0.5, 0.5)
btn.Text = "ออร่าคิล : เปิด"
btn.TextScaled = true
btn.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
btn.TextColor3 = Color3.fromRGB(255,255,255)
btn.BorderSizePixel = 0
btn.Parent = gui

local c = Instance.new("UICorner", btn)
c.CornerRadius = UDim.new(0, 12)

btn.MouseButton1Click:Connect(function()
	_G.ENABLED = not _G.ENABLED
	btn.Text = _G.ENABLED and "ออร่าคิล : เปิด" or "ออร่าคิล : ปิด"
end)

-- ลากได้ (รองรับมือถือ)
local dragging, dragStart, startPos
local function update(input)
	local delta = input.Position - dragStart
	btn.Position = UDim2.new(
		startPos.X.Scale,
		startPos.X.Offset + delta.X,
		startPos.Y.Scale,
		startPos.Y.Offset + delta.Y
	)
end

btn.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.Touch
	or input.UserInputType == Enum.UserInputType.MouseButton1 then
		dragging = true
		dragStart = input.Position
		startPos = btn.Position
		input.Changed:Connect(function()
			if input.UserInputState == Enum.UserInputState.End then
				dragging = false
			end
		end)
	end
end)

btn.InputChanged:Connect(function(input)
	if dragging then
		update(input)
	end
end)

-- ===============================================================
-- ===================== โค้ดเดิมของคุณ =========================
-- ===============================================================

-- สคริปของน็อตสุดหล่อ

-- ========== Settings ==========
local ATTACK_RANGE = 200
local ATTACK_INTERVAL = 0
local IGNORE_EVASION = true

-- ========== Services & References ==========
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local attackEvent = ReplicatedStorage:WaitForChild("Events"):WaitForChild("AttackV2")
local weaponsEvent = ReplicatedStorage:WaitForChild("Events"):FindFirstChild("WeaponsEvent")

local function waitForCharacter()
	local char = player.Character or player.CharacterAdded:Wait()
	local hrp = char:WaitForChild("HumanoidRootPart")
	local hum = char:WaitForChild("Humanoid")
	return char, hrp, hum
end

local char, root, humanoid = waitForCharacter()

local function hasEquippedTool(c)
	for _, obj in ipairs(c:GetChildren()) do
		if obj:IsA("Tool") then return true end
	end
	return false
end

local function getAnyBackpackTool()
	local backpack = player:WaitForChild("Backpack")
	for _, t in ipairs(backpack:GetChildren()) do
		if t:IsA("Tool") then
			return t
		end
	end
	return nil
end

local function safeEquip()
	if not weaponsEvent then return end
	task.wait(0.5)
	pcall(function() weaponsEvent:FireServer("Equip/UnEquip") end)
	task.wait(0.25)

	if not hasEquippedTool(char) then
		local tool = getAnyBackpackTool()
		if tool and humanoid then
			pcall(function() humanoid:EquipTool(tool) end)
			task.wait(0.2)
		end
	end

	if not hasEquippedTool(char) then
		pcall(function() weaponsEvent:FireServer("Equip/UnEquip") end)
		task.wait(0.25)
	end
end

safeEquip()

player.CharacterAdded:Connect(function()
	char, root, humanoid = waitForCharacter()
	task.defer(safeEquip)
end)

local function isValidTarget(model)
	if not model or not model.Parent then return false end
	if model == char then return false end
	if model.Name == "TrainingPole" or string.find(model.Name, "NPC") then return false end

	local targetPlayer = Players:GetPlayerFromCharacter(model)
	if targetPlayer and player.Team == targetPlayer.Team then
		return false
	end

	local hrp = model:FindFirstChild("HumanoidRootPart")
	local hum = model:FindFirstChildOfClass("Humanoid")
	return hrp and hum and hum.Health > 0
end

-- ========== Attack Loop ==========
task.spawn(function()
	while true do
		task.wait(ATTACK_INTERVAL)

		if not _G.ENABLED then
			continue
		end

		if not char or not char.Parent or not root or not humanoid or humanoid.Health <= 0 then
			char, root, humanoid = waitForCharacter()
			safeEquip()
			continue
		end

		local charactersContainer = workspace:FindFirstChild("Characters")
		if not charactersContainer then continue end

		for _, t in ipairs(charactersContainer:GetChildren()) do
			if isValidTarget(t) then
				local thrp = t:FindFirstChild("HumanoidRootPart")
				if thrp and (root.Position - thrp.Position).Magnitude <= ATTACK_RANGE then
					task.spawn(function()
						pcall(function()
							if IGNORE_EVASION then
								attackEvent:FireServer(2, 1, t, {IgnoreEvasion = true})
							else
								attackEvent:FireServer(2, 1, t)
							end
						end)
					end)
				end
			end
		end
	end
end)
