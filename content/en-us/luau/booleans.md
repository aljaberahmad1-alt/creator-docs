-- ROBUX-SHOP: als zweites "Script" in ServerScriptService einfügen
local Players = game:GetService("Players")
local Markt = game:GetService("MarketplaceService")

-- Hier deine IDs aus dem Creator Dashboard eintragen (0 = noch keine)
local SACHEN = {
	{text="+500 Kraft",  id=0, pass=false, wert="Kraft", menge=500},
	{text="+5000 Geld",  id=0, pass=false, wert="Geld",  menge=5000},
	{text="2x Kraft",    id=0, pass=true,  faktor="KraftFaktor"},
	{text="2x Geld",     id=0, pass=true,  faktor="GeldFaktor"},
}

for i, sache in ipairs(SACHEN) do
	local p = Instance.new("Part")
	p.Name = "RobuxShop"
	p.Size = Vector3.new(5, 5, 5)
	p.Position = Vector3.new(i*10 - 25, 2.5, 55)
	p.Color = Color3.fromRGB(0, 180, 80)
	p.Material = Enum.Material.Neon
	p.Anchored = true
	p.Parent = workspace

	local g = Instance.new("BillboardGui")
	g.Size = UDim2.fromOffset(120, 40)
	g.StudsOffset = Vector3.new(0, 5, 0)
	g.MaxDistance = 90
	g.Parent = p
	local t = Instance.new("TextLabel")
	t.Size = UDim2.fromScale(1, 1)
	t.BackgroundTransparency = 1
	t.TextScaled = true
	t.TextColor3 = Color3.new(1, 1, 1)
	t.TextStrokeTransparency = 0
	t.Text = sache.text .. " (Robux)"
	t.Parent = g

	local pp = Instance.new("ProximityPrompt")
	pp.ActionText = "Kaufen: " .. sache.text
	pp.RequiresLineOfSight = false
	pp.Parent = p
	pp.Triggered:Connect(function(spieler)
		if sache.id == 0 then
			warn("Keine ID eingetragen für " .. sache.text)
		elseif sache.pass then
			Markt:PromptGamePassPurchase(spieler, sache.id)
		else
			Markt:PromptProductPurchase(spieler, sache.id)
		end
	end)
end

-- Einmal-Käufe (Developer Products)
local Kauf = game:GetService("ServerStorage"):WaitForChild("Kauf")
Markt.ProcessReceipt = function(info)
	local spieler = Players:GetPlayerByUserId(info.PlayerId)
	if spieler then
		for _, sache in ipairs(SACHEN) do
			if not sache.pass and sache.id == info.ProductId
				and Kauf:Invoke(spieler, info.PurchaseId, sache.wert, sache.menge) then
				return Enum.ProductPurchaseDecision.PurchaseGranted
			end
		end
	end
	return Enum.ProductPurchaseDecision.NotProcessedYet
end

-- Dauerhafte Käufe (Game Passes)
Markt.PromptGamePassPurchaseFinished:Connect(function(spieler, id, gekauft)
	if not gekauft then return end
	for _, sache in ipairs(SACHEN) do
		if sache.pass and sache.id == id then
			spieler:SetAttribute(sache.faktor, 2)
		end
	end
end)

local function pruefen(spieler)
	for _, sache in ipairs(SACHEN) do
		if sache.pass and sache.id ~= 0 then
			local ok, hat = pcall(Markt.UserOwnsGamePassAsync, Markt, spieler.UserId, sache.id)
			if ok and hat then spieler:SetAttribute(sache.faktor, 2) end
		end
	end
end
Players.PlayerAdded:Connect(pruefen)
for _, s in ipairs(Players:GetPlayers()) do task.spawn(pruefen, s) end
