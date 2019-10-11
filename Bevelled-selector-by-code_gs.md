```
local FRAME_WIDTH = 3/20
local FRAME_WIDTH_INV = 1 - FRAME_WIDTH
local FRAME_HEIGHT = 1/54
local FRAME_OFFSET = 1/4

local BOX_CORNER_RADIUS = 10

local FRAME_COLOR = Color(0, 150, 0, 255)
local FRAME_COLOR_TEXT = Color(255, 255, 255, 255)
local FRAME_COLOR_TEXT_OUTLINE = Color(0, 255, 255, 255)
local BOX_COLOR = Color(80, 80, 80, 255)
local BOX_COLOR_TEXT = Color(255, 255, 255, 255)
local BOX_COLOR_TEXT_ACTIVE = Color(0, 255, 255, 255)
local BOX_COLOR_TEXT_OUTLINE = Color(0, 255, 255, 255)

local colTitleBox = Color(0, 150, 0, 150)
local colTitleText = Color(255, 255, 255, 170)
local colTitleTextOutline = Color(0, 255, 255, 5)
local colLabelBox = Color(80, 80, 80, 150)
local colLabelTextActive = Color(0, 255, 255, 255)
local colLabelTextInactive = Color(255, 255, 255, 255)
local colLabelTextOutline = Color(0, 255, 255, 5)

local iWidth, iHeight
local x, y
local iFrameWidth, iFrameCenter, iBoxHeight

local function ResolutionChanged()
	uWidth = ScrW()
	uHeight = ScrH()
	x = uWidth * FRAME_WIDTH_INV
	y = uHeight * FRAME_OFFSET
	
	iFrameWidth = uWidth * FRAME_WIDTH
	iFrameCenter = x + uFrameWidth / 2
	iBoxHeight = uHeight * FRAME_HEIGHT
end

-- https://github.com/Facepunch/garrysmod-requests/issues/432
local tResolutionPanel = {
	Base = "Panel",
	PerformLayout = function()
		ResolutionChanged()
	end
}

hook.Add("Initialize", "GS_WeaponSwitcher_Bevel", function()
    vgui.CreateFromTable(tResolutionPanel):ParentToHUD()
end)

local function DrawHUD()
	draw.RoundedBoxEx(BOX_CORNER_RADIUS, x, y, iFrameWidth, iBoxHeight, colTitleBox, true, false, false, false)
	draw.SimpleTextOutlined("Slot " .. iCurSlot, "Trebuchet18", uFrameCenter, y, colTitleText, TEXT_ALIGN_CENTER, TEXT_ALIGN_TOP, 0, colTitleTextOutline)

	local tSlot = tCache[iCurSlot]
	local iSlotWeapons = tCacheLength[iCurSlot]
	local pSelectedWeapon = tCache[iCurPos]
	local pPlayer = LocalPlayer()
	local colDraw = colLabelTextInactive

	if (pPlayer:IsValid()) then
		local pActiveWeapon = pPlayer:GetActiveWeapon()

		if (pActiveWeapon:IsValid() and pActiveWeapon == pSelectedWeapon) then
			colDraw = colLabelTextActive
		end
	end
	
	local iCurHeight = y

	for i = 1, iSlotWeapons do
		local pWeapon = tSlot[i]

		if (pWeapon:IsValid()) then
			iCurHeight = iCurHeight + iBoxHeight
			draw.RoundedBoxEx(BOX_CORNER_RADIUS, x, iCurHeight, iFrameWidth, iBoxHeight, colLabelBox, false, false, false, false)
			draw.SimpleTextOutlined(pWeapon:GetPrintName(), "Trebuchet18", uFrameCenter, iCurHeight, iCurPos == i and colLabelTextActive or colLabelTextInactive, TEXT_ALIGN_CENTER, TEXT_ALIGN_TOP, 0, colLabelTextOutline)
		end
	end
end

local DrawWeaponHUD
DrawWeaponHUD = function()
	ResolutionChanged()
	DrawHUD()
	
	-- Function that changes its own storage
	-- Removes the need for an unnecessary check to see if SetupHUD has been called
	-- by instead swapping out the function implementation after the first call
	DrawWeaponHUD = DrawHUD
end
```
![](https://i.imgur.com/b94S2YR.png)

I found this finished on my hard drive from two years ago, but I do not know why I made it and who it was for. I definitely did not come up with the design.