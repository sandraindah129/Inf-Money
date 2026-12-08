local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local event = Instance.new("RemoteEvent")
event.Name = "MoneyEvent"
event.Parent = ReplicatedStorage

Players.PlayerAdded:Connect(function(player)
    local stats = Instance.new("Folder")
    stats.Name = "leaderstats"
    stats.Parent = player

    local money = Instance.new("IntValue")
    money.Name = "Money"
    money.Value = 0
    money.Parent = stats
end)

event.OnServerEvent:Connect(function(player, action)
    local money = player.leaderstats.Money

    if action == "1000" then
        money.Value += 1000
    elseif action == "million" then
        money.Value += 1000000
    elseif action == "infinite" then
        money.Value = 2000000000
    elseif action == "reset" then
        money.Value = 0
    end
end)
