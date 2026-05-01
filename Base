local RunService = game:GetService("RunService")
local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local Camera = workspace.CurrentCamera
local LocalPlayer = Players.LocalPlayer

-- Paramètres
local SMOOTHNESS = 0.15 -- Plus bas = plus fluide

local function applyESP(obj, color, name)
    if not obj then return end
    local highlight = obj:FindFirstChild("MM2_Highlight") or Instance.new("Highlight")
    highlight.Name = "MM2_Highlight"
    highlight.Parent = obj
    highlight.FillColor = color
    highlight.OutlineColor = Color3.new(1, 1, 1)
    highlight.FillTransparency = 0.4
end

local function getRole(player)
    if not player or not player:FindFirstChild("Backpack") then return "Innocent" end
    if player.Backpack:FindFirstChild("Knife") or (player.Character and player.Character:FindFirstChild("Knife")) then
        return "Murderer"
    elseif player.Backpack:FindFirstChild("Gun") or (player.Character and player.Character:FindFirstChild("Gun")) then
        return "Sheriff"
    end
    return "Innocent"
end

RunService.RenderStepped:Connect(function()
    local murderer = nil
    local sheriff = nil
    local myRole = getRole(LocalPlayer)

    -- ESP Joueurs et Identification des Cibles
    for _, p in pairs(Players:GetPlayers()) do
        if p == LocalPlayer then continue end
        local char = p.Character
        if not char or not char:FindFirstChild("HumanoidRootPart") then continue end

        local role = getRole(p)
        if role == "Murderer" then
            murderer = p
            applyESP(char, Color3.fromRGB(255, 0, 0))
        elseif role == "Sheriff" then
            sheriff = p
            applyESP(char, Color3.fromRGB(0, 0, 255))
        else
            applyESP(char, Color3.fromRGB(0, 255, 0))
        end
    end

    -- ESP Gun au sol
    for _, obj in pairs(workspace:GetChildren()) do
        if obj.Name == "GunDrop" or (obj:IsA("Model") and obj:FindFirstChild("Gun")) then
            applyESP(obj, Color3.fromRGB(255, 255, 0))
        end
    end

    -- Système Aimbot Amélioré (Shiftlock)
    if UserInputService.MouseBehavior == Enum.MouseBehavior.LockCenter then
        local target = nil
        
        if myRole == "Murderer" then
            target = sheriff
        else
            target = murderer
        end

        if target and target.Character and target.Character:FindFirstChild("HumanoidRootPart") then
            local targetPart = target.Character.HumanoidRootPart
            local lookAtPos = targetPart.Position
            
            -- Calcul de la rotation fluide vers la cible
            local currentCFrame = Camera.CFrame
            local targetCFrame = CFrame.new(currentCFrame.Position, lookAtPos)
            
            Camera.CFrame = currentCFrame:Lerp(targetCFrame, SMOOTHNESS)
        end
    end
end)
