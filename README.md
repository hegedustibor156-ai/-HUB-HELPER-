# -HUB-HELPER-
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local TextChatService = game:GetService("TextChatService")

-- Előre megírt válaszok kulcsszavakra (angolul)
local FAQ = {
    ["level"] = "To level up fast, focus on quests from Quest Givers on your current island and use Logia (Elemental) fruits!",
    ["fruit"] = "You can buy random fruits from the Blox Fruit Gacha (Zioles) every 2 hours, or find them under trees every 60 minutes.",
    ["trade"] = "Trading is available at the Cafe in the Second Sea and the Mansion in the Third Sea.",
    ["second sea"] = "To reach the Second Sea, you need to be Level 700 and complete the Military Detective quest at Prison.",
    ["third sea"] = "To reach the Third Sea, you need to be Level 1500, defeat Rip_Indra, and talk to Mr. Captain.",
    ["money"] = "You can earn Beli quickly by farming bosses, collecting chests, and completing quests.",
    ["beli"] = "You can earn Beli quickly by farming bosses, collecting chests, and completing quests.",
    ["haki"] = "You can buy Aura (Buso Haki), Air Jump, and Flash Step from the Ability Teacher in the Frozen Village.",
    ["race"] = "You can reroll your race using 3,000 Fragments at Tort in the Cafe (Second Sea) or Mansion (Third Sea).",
    ["code"] = "Check the official Blox Fruits social media or wiki for active 2x EXP and stat reset codes!"
}

-- Alapértelmezett segítség üzenet angol-magyar kulcsszó magyarázatokkal
local DefaultHelp = "Need help (segítség) with Blox Fruits? Ask me about: level (szintlépés), fruit (gyümölcs), trade (csere), second sea (második tenger), third sea (harmadik tenger), money (pénz), haki (képesség), or race (faj)!"

-- Üzenet küldése a chatbe
local function sendBotMessage(message)
    local formattedMessage = "[BloxHelper Bot]: " .. message
    
    if TextChatService.ChatVersion == Enum.ChatVersion.TextChatService then
        local botEvent = ReplicatedStorage:FindFirstChild("BotMessageEvent")
        if botEvent then
            botEvent:FireAllClients(formattedMessage)
        end
    else
        local chatEvents = ReplicatedStorage:FindFirstChild("DefaultChatSystemChatEvents")
        if chatEvents then
            local sayMessage = chatEvents:FindFirstChild("SayMessageRequest")
            if sayMessage then
                sayMessage:FireServer(formattedMessage, "All")
            end
        end
    end
end

-- Üzenetek figyelése (magyar és angol segítségkérésre is reagál)
local function onPlayerChatted(player, message)
    local lowerMsg = string.lower(message)
    
    -- Ellenőrzi, hogy kérdésről vagy segítségkérésről van-e szó (angolul vagy magyarul)
    local isAsking = string.find(lowerMsg, "help") 
        or string.find(lowerMsg, "segítség")
        or string.find(lowerMsg, "segitseg")
        or string.find(lowerMsg, "how") 
        or string.find(lowerMsg, "where") 
        or string.find(lowerMsg, "what") 
        or string.find(lowerMsg, "?")
        or string.find(lowerMsg, "!bot")

    if isAsking then
        local answered = false
        
        -- Kulcsszavak keresése az üzenetben
        for keyword, reply in pairs(FAQ) do
            if string.find(lowerMsg, keyword) then
                task.wait(0.8)
                sendBotMessage(player.Name .. ", " .. reply)
                answered = true
                break
            end
        end
        
        -- Ha csak általános segítséget kért (pl. "help" vagy "segítség")
        if not answered and (string.find(lowerMsg, "help") or string.find(lowerMsg, "segítség") or string.find(lowerMsg, "segitseg") or string.find(lowerMsg, "!bot")) then
            task.wait(0.8)
            sendBotMessage(player.Name .. ", " .. DefaultHelp)
        end
    end
end

-- Esemény létrehozása az új chat rendszerhez (ha még nem létezik)
local botEvent = ReplicatedStorage:FindFirstChild("BotMessageEvent")
if not botEvent then
    botEvent = Instance.new("RemoteEvent")
    botEvent.Name = "BotMessageEvent"
    botEvent.Parent = ReplicatedStorage
end

Players.PlayerAdded:Connect(function(player)
    player.Chatted:Connect(function(message)
        onPlayerChatted(player, message)
    end)
end)

