```
local function DrawWeaponHUD()
	for i = 1, MAX_SLOTS do
		draw.SimpleText(i, "DermaDefault", 64 + 16 * i, 24, color_white, TEXT_ALIGN_LEFT, TEXT_ALIGN_CENTER)
	end

	local tWeapons = tCache[iCurSlot]

	for i = 1, tCacheLength[iCurSlot] do
		draw.SimpleText(tWeapons[i]:GetPrintName(), "DermaDefault", 64 + 16 * iCurSlot, 24 + 12 * i, color_white, TEXT_ALIGN_LEFT, TEXT_ALIGN_CENTER)
	end

	draw.SimpleText("> ", "DermaDefault", 64 + 16 * iCurSlot, 24 + 12 * iCurPos, color_white, TEXT_ALIGN_RIGHT, TEXT_ALIGN_CENTER)
end
```
![](https://i.imgur.com/XANlmbT.png)
