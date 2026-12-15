# Minimap Enhancements Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Bring EllesmereUIBasics minimap customization to feature-parity with BasicMinimap — adding shape toggle, border thickness, coordinates, mousewheel zoom with auto-zoom-out, drag-to-reposition with lock, individual button toggles, addon button mouseover hiding, and a clock overlay.

**Architecture:** All new features add profile defaults in `EllesmereUIBasics.lua`, apply logic in `ApplyMinimap()`, and UI controls in `BuildMinimapPage()` inside `EUI_Basics_Options.lua`. Coordinates and clock use lightweight `OnUpdate` ticker frames. Drag/lock uses `SetMovable`/`SetClampedToScreen`. No new files needed — everything fits the existing two-file pattern.

**Tech Stack:** WoW Lua API, EllesmereUI.Widgets (DualRow, Toggle, Slider, Dropdown), PP border system (`PP.CreateBorder`, `PP.SetBorderSize`).

---

## File Map

| File | Role | Changes |
|------|------|---------|
| `EllesmereUIBasics/EllesmereUIBasics.lua` | Core addon — defaults, apply logic, event handling | Add profile keys, extend `ApplyMinimap()`, add coord/clock/drag/zoom frames |
| `EllesmereUIBasics/EUI_Basics_Options.lua` | Options UI — widget layout | Extend `BuildMinimapPage()` with new rows |

---

### Task 1: Shape Toggle (Square vs Round)

**Files:**
- Modify: `EllesmereUIBasics/EllesmereUIBasics.lua` (defaults ~line 29, ApplyMinimap ~line 385)
- Modify: `EllesmereUIBasics/EUI_Basics_Options.lua` (BuildMinimapPage ~line 252)

Currently the minimap is forced square when enabled. Add a `shape` profile key so the user can choose.

- [ ] **Step 1: Add profile default**

In `EllesmereUIBasics.lua`, add to `defaults.profile.minimap`:
```lua
shape = "square",  -- "square" or "round"
```

- [ ] **Step 2: Update ApplyMinimap() mask logic**

Replace the hardcoded square mask line:
```lua
-- Before (line ~424):
minimap:SetMaskTexture("Interface\\ChatFrame\\ChatFrameBackground")

-- After:
if p.shape == "square" then
    minimap:SetMaskTexture("Interface\\ChatFrame\\ChatFrameBackground")
else
    minimap:SetMaskTexture("Textures\\MinimapMask")
end
```

Also update the background creation — extract it from the hardcoded inset so Task 2 can control inset via `borderSize`:
```lua
if not minimap._ebsBg then
    minimap._ebsBg = minimap:CreateTexture(nil, "BACKGROUND", nil, -7)
    minimap._ebsBg:SetColorTexture(0, 0, 0)
end
-- NOTE: Background inset positioning is handled by Task 2's borderSize logic.
-- Do NOT add ClearAllPoints/SetPoint here — Task 2 owns that block.
```

- [ ] **Step 3: Add options widget**

In `BuildMinimapPage()`, add a new DualRow before the existing Scale row. Put shape dropdown on the left, keep scale on the left of the next row:

```lua
-- Shape | Border Thickness (Task 2 adds right side)
_, h = W:DualRow(parent, y,
    { type="dropdown", text="Shape",
      values = { square = "Square", round = "Round" },
      order  = { "square", "round" },
      disabled=function() local m = MinimapDB(); return m and not m.enabled end,
      disabledTooltip="Module is disabled",
      getValue=function() local m = MinimapDB(); return m and m.shape or "square" end,
      setValue=function(v)
        local m = MinimapDB(); if not m then return end
        m.shape = v
        RefreshMinimap()
      end },
    -- right side placeholder until Task 2
    { type="label", text="" }
);  y = y - h
```

- [ ] **Step 4: Verify** — Load WoW, open Basics → Minimap, toggle between Square and Round. Confirm mask changes live.

- [ ] **Step 5: Commit**
```bash
git add EllesmereUIBasics/EllesmereUIBasics.lua EllesmereUIBasics/EUI_Basics_Options.lua
git commit -m "feat(minimap): add shape toggle (square/round)"
```

---

### Task 2: Border Thickness

**Files:**
- Modify: `EllesmereUIBasics/EllesmereUIBasics.lua` (defaults, ApplyMinimap)
- Modify: `EllesmereUIBasics/EUI_Basics_Options.lua` (BuildMinimapPage)

**Context:** `PP.SetBorderSize(frame, size)` already exists and supports post-creation resize.

- [ ] **Step 1: Add profile default**

```lua
borderSize = 1,  -- pixel border thickness (1-5)
```

- [ ] **Step 2: Update ApplyMinimap() border logic**

After the border color block (~line 434-440), add border size:
```lua
-- Border size
PP.SetBorderSize(minimap, p.borderSize or 1)
```

Also update the background inset to respect border size:
```lua
local inset = (p.borderSize or 1) + 1
minimap._ebsBg:ClearAllPoints()
minimap._ebsBg:SetPoint("TOPLEFT", -inset, inset)
minimap._ebsBg:SetPoint("BOTTOMRIGHT", inset, -inset)
```

- [ ] **Step 3: Add options widget**

Replace the label placeholder from Task 1's right side with a border thickness slider:
```lua
-- Shape | Border Thickness
_, h = W:DualRow(parent, y,
    { type="dropdown", text="Shape", ... },  -- from Task 1
    { type="slider", text="Border Thickness", min=1, max=5, step=1,
      disabled=function() local m = MinimapDB(); return m and not m.enabled end,
      disabledTooltip="Module is disabled",
      getValue=function() local m = MinimapDB(); return m and m.borderSize or 1 end,
      setValue=function(v)
        local m = MinimapDB(); if not m then return end
        m.borderSize = v
        RefreshMinimap()
      end }
);  y = y - h
```

- [ ] **Step 4: Verify** — Drag the slider 1→5, confirm border visually thickens.

- [ ] **Step 5: Commit**
```bash
git add EllesmereUIBasics/EllesmereUIBasics.lua EllesmereUIBasics/EUI_Basics_Options.lua
git commit -m "feat(minimap): add border thickness slider"
```

---

### Task 3: Coordinates Display

**Files:**
- Modify: `EllesmereUIBasics/EllesmereUIBasics.lua` (defaults, new coord frame, ApplyMinimap)
- Modify: `EllesmereUIBasics/EUI_Basics_Options.lua` (BuildMinimapPage)

**Context:** Uses `C_Map.GetBestMapForUnit("player")` + `C_Map.GetPlayerMapPosition()` for coordinate data. Needs an OnUpdate ticker that runs every ~0.5s.

- [ ] **Step 1: Add profile defaults**

```lua
showCoords     = false,
coordPrecision = 1,  -- decimal places: 0 = "45,67", 1 = "45.6,67.8", 2 = "45.67,67.89"
```

- [ ] **Step 2: Create coord font string and ticker**

Add after the ApplyMinimap function declaration area (before the function itself), a module-level coord frame:

```lua
local coordFrame   -- FontString reference
local coordTicker  -- OnUpdate frame

local function UpdateCoords()
    if not coordFrame then return end
    local mapID = C_Map.GetBestMapForUnit("player")
    if not mapID then coordFrame:SetText(""); return end
    local pos = C_Map.GetPlayerMapPosition(mapID, "player")
    if not pos then coordFrame:SetText(""); return end
    local x, y = pos:GetXY()
    local p = _G._EBS_AceDB and _G._EBS_AceDB.profile.minimap
    local prec = p and p.coordPrecision or 1
    local fmt = "%." .. prec .. "f, %." .. prec .. "f"
    coordFrame:SetText(format(fmt, x * 100, y * 100))
end
```

- [ ] **Step 3: Wire into ApplyMinimap()**

In the enabled block, after zone text handling:
```lua
-- Coordinates
if p.showCoords then
    if not coordFrame then
        coordFrame = minimap:CreateFontString(nil, "OVERLAY")
        coordFrame:SetFont(STANDARD_TEXT_FONT, 12, "OUTLINE")
        coordFrame:SetPoint("BOTTOM", minimap, "BOTTOM", 0, 4)
        coordFrame:SetTextColor(1, 1, 1, 0.9)
    end
    coordFrame:Show()
    if not coordTicker then
        coordTicker = CreateFrame("Frame")
        local elapsed = 0
        coordTicker:SetScript("OnUpdate", function(_, dt)
            elapsed = elapsed + dt
            if elapsed < 0.5 then return end
            elapsed = 0
            UpdateCoords()
        end)
    end
    coordTicker:Show()
    UpdateCoords()
else
    if coordFrame then coordFrame:Hide() end
    if coordTicker then coordTicker:Hide() end
end
```

In the disabled block (when `not p.enabled`), also hide coords:
```lua
if coordFrame then coordFrame:Hide() end
if coordTicker then coordTicker:Hide() end
```

- [ ] **Step 4: Add options widgets**

New DualRow:
```lua
-- Show Coordinates | Coord Precision
_, h = W:DualRow(parent, y,
    { type="toggle", text="Show Coordinates",
      disabled=function() local m = MinimapDB(); return m and not m.enabled end,
      disabledTooltip="Module is disabled",
      getValue=function() local m = MinimapDB(); return m and m.showCoords end,
      setValue=function(v)
        local m = MinimapDB(); if not m then return end
        m.showCoords = v
        RefreshMinimap()
      end },
    { type="slider", text="Coord Precision", min=0, max=2, step=1,
      disabled=function() local m = MinimapDB(); return m and (not m.enabled or not m.showCoords) end,
      disabledTooltip="Module is disabled",
      getValue=function() local m = MinimapDB(); return m and m.coordPrecision or 1 end,
      setValue=function(v)
        local m = MinimapDB(); if not m then return end
        m.coordPrecision = v
        RefreshMinimap()
      end }
);  y = y - h
```

- [ ] **Step 5: Verify** — Enable coords, confirm they update. Change precision 0/1/2, confirm format changes. Disable, confirm hidden. Enter instance, confirm coords work or gracefully blank.

- [ ] **Step 6: Commit**
```bash
git add EllesmereUIBasics/EllesmereUIBasics.lua EllesmereUIBasics/EUI_Basics_Options.lua
git commit -m "feat(minimap): add coordinates display with precision control"
```

---

### Task 4: Mousewheel Zoom + Auto-Zoom-Out

**Files:**
- Modify: `EllesmereUIBasics/EllesmereUIBasics.lua` (defaults, ApplyMinimap)
- Modify: `EllesmereUIBasics/EUI_Basics_Options.lua` (BuildMinimapPage)

**Context:** `Minimap:SetZoom(level)` takes 0-5. Mousewheel zoom via `HookScript("OnMouseWheel")` (use HookScript, not SetScript, to avoid clobbering Blizzard's native handler). Auto-zoom uses `C_Timer.NewTimer` (returns a cancelable handle).

- [ ] **Step 1: Add profile defaults**

```lua
scrollZoom  = true,
autoZoomOut = true,  -- auto-zoom back to 0 after 10 seconds
```

- [ ] **Step 2: Add zoom logic**

Module-level:
```lua
local autoZoomTimer = nil

local function CancelAutoZoom()
    if autoZoomTimer then
        autoZoomTimer:Cancel()
        autoZoomTimer = nil
    end
end

local function ScheduleAutoZoom()
    CancelAutoZoom()
    local p = _G._EBS_AceDB and _G._EBS_AceDB.profile.minimap
    if not p or not p.autoZoomOut then return end
    if Minimap:GetZoom() == 0 then return end
    autoZoomTimer = C_Timer.NewTimer(10, function()
        Minimap:SetZoom(0)
        autoZoomTimer = nil
    end)
end
```

- [ ] **Step 3: Wire into ApplyMinimap()**

In the enabled block:
```lua
-- Mousewheel zoom
if p.scrollZoom then
    minimap:EnableMouseWheel(true)
    if not minimap._ebsZoomHooked then
        minimap._ebsZoomHooked = true
        minimap:HookScript("OnMouseWheel", function(self, delta)
            local mp = _G._EBS_AceDB and _G._EBS_AceDB.profile.minimap
            if not mp or not mp.scrollZoom then return end
            local zoom = self:GetZoom()
            if delta > 0 then
                zoom = min(zoom + 1, 5)
            else
                zoom = max(zoom - 1, 0)
            end
            self:SetZoom(zoom)
            ScheduleAutoZoom()
        end)
    end
else
    minimap:EnableMouseWheel(false)
end
```

In the disabled block:
```lua
minimap:EnableMouseWheel(false)
CancelAutoZoom()
```

- [ ] **Step 4: Add options widgets**

```lua
-- Scroll Zoom | Auto Zoom Out
_, h = W:DualRow(parent, y,
    { type="toggle", text="Scroll Zoom",
      disabled=function() local m = MinimapDB(); return m and not m.enabled end,
      disabledTooltip="Module is disabled",
      getValue=function() local m = MinimapDB(); return m and m.scrollZoom end,
      setValue=function(v)
        local m = MinimapDB(); if not m then return end
        m.scrollZoom = v
        RefreshMinimap()
      end },
    { type="toggle", text="Auto Zoom Out",
      disabled=function() local m = MinimapDB(); return m and (not m.enabled or not m.scrollZoom) end,
      disabledTooltip="Module is disabled",
      getValue=function() local m = MinimapDB(); return m and m.autoZoomOut end,
      setValue=function(v)
        local m = MinimapDB(); if not m then return end
        m.autoZoomOut = v
        if not v then CancelAutoZoom() end
      end }
);  y = y - h
```

- [ ] **Step 5: Verify** — Mousewheel on minimap zooms in/out. After 10s it zooms back to 0. Toggle scroll zoom off → wheel does nothing. Toggle auto-zoom off → stays zoomed.

- [ ] **Step 6: Commit**
```bash
git add EllesmereUIBasics/EllesmereUIBasics.lua EllesmereUIBasics/EUI_Basics_Options.lua
git commit -m "feat(minimap): add mousewheel zoom with auto-zoom-out"
```

---

### Task 5: Drag to Reposition + Lock

**Files:**
- Modify: `EllesmereUIBasics/EllesmereUIBasics.lua` (defaults, ApplyMinimap)
- Modify: `EllesmereUIBasics/EUI_Basics_Options.lua` (BuildMinimapPage)

**Context:** Uses `SetMovable(true)`, `SetClampedToScreen(true)`, `RegisterForDrag("LeftButton")`. Position saved as `{ point, relativeTo, relPoint, x, y }`.

- [ ] **Step 1: Add profile defaults**

```lua
lock     = false,
position = nil,  -- saved as { point, relPoint, x, y } or nil for default
```

- [ ] **Step 2: Add drag logic in ApplyMinimap()**

In the enabled block:
```lua
-- Drag to reposition — always register scripts (lock is checked at drag-time)
minimap:SetClampedToScreen(true)
minimap:SetMovable(not p.lock)
if not minimap._ebsDragHooked then
    minimap._ebsDragHooked = true
    minimap:RegisterForDrag("LeftButton")
    minimap:SetScript("OnDragStart", function(self)
        local mp = _G._EBS_AceDB and _G._EBS_AceDB.profile.minimap
        if mp and not mp.lock then
            self:StartMoving()
        end
    end)
    minimap:SetScript("OnDragStop", function(self)
        self:StopMovingOrSizing()
        local point, _, relPoint, x, y = self:GetPoint()
        local mp = _G._EBS_AceDB and _G._EBS_AceDB.profile.minimap
        if mp then
            mp.position = { point = point, relPoint = relPoint, x = x, y = y }
        end
    end)
end

-- Restore saved position
if p.position then
    minimap:ClearAllPoints()
    minimap:SetPoint(p.position.point, UIParent, p.position.relPoint, p.position.x, p.position.y)
end
```

In the disabled block, reset movable:
```lua
minimap:SetMovable(false)
```

- [ ] **Step 3: Add options widget**

```lua
-- Lock Position | (spacer or another widget)
_, h = W:DualRow(parent, y,
    { type="toggle", text="Lock Position",
      disabled=function() local m = MinimapDB(); return m and not m.enabled end,
      disabledTooltip="Module is disabled",
      getValue=function() local m = MinimapDB(); return m and m.lock end,
      setValue=function(v)
        local m = MinimapDB(); if not m then return end
        m.lock = v
        RefreshMinimap()
      end },
    { type="label", text="" }
);  y = y - h
```

- [ ] **Step 4: Verify** — Drag minimap to new position. Close WoW, reopen — position persists. Toggle lock on → can't drag. Toggle lock off → can drag again. Disable module → minimap returns to default position.

- [ ] **Step 5: Commit**
```bash
git add EllesmereUIBasics/EllesmereUIBasics.lua EllesmereUIBasics/EUI_Basics_Options.lua
git commit -m "feat(minimap): add drag-to-reposition with lock toggle"
```

---

### Task 6: Individual Button Toggles

**Files:**
- Modify: `EllesmereUIBasics/EllesmereUIBasics.lua` (defaults, button arrays, ApplyMinimap)
- Modify: `EllesmereUIBasics/EUI_Basics_Options.lua` (BuildMinimapPage)

**Context:** Replace the single `hideButtons` toggle with granular per-button controls. The current `minimapButtons` array has 4 entries. We add more Blizzard buttons that BasicMinimap supports.

- [ ] **Step 1: Replace profile defaults**

Remove `hideButtons = true` and replace with:
```lua
hideZoomButtons    = true,
hideTrackingButton = true,
hideGameTime       = true,
hideMail           = false,
hideRaidDifficulty = false,
hideCraftingOrder  = false,
hideAddonCompartment = false,
```

- [ ] **Step 2: Remove old button infrastructure and replace with per-button handling**

**IMPORTANT:** Delete these from `EllesmereUIBasics.lua`:
- The old `minimapButtons` array (lines 351-356)
- The `minimapButtonsHidden` state variable (line 383)
- The old `if p.hideButtons` / `elseif minimapButtonsHidden` block inside `ApplyMinimap()` (lines 446-456)
- The old disabled-block that iterates `minimapButtons` (lines 407-409)

Replace with per-button handling:

```lua
local minimapButtonMap = {
    { key = "hideZoomButtons",      names = { "MinimapZoomIn", "MinimapZoomOut" } },
    { key = "hideTrackingButton",   names = { "MiniMapTrackingButton" } },
    { key = "hideGameTime",         names = { "GameTimeFrame" } },
    { key = "hideMail",             names = { "MiniMapMailFrame" } },
    { key = "hideRaidDifficulty",   names = { "MiniMapInstanceDifficulty", "GuildInstanceDifficulty" } },
    { key = "hideCraftingOrder",    names = { "MiniMapCraftingOrderFrame" } },
    { key = "hideAddonCompartment", names = { "AddonCompartmentFrame" } },
}
```

In `ApplyMinimap()`, replace the old `if p.hideButtons` block:
```lua
-- Individual button toggles
for _, entry in ipairs(minimapButtonMap) do
    local hide = p[entry.key]
    for _, btnName in ipairs(entry.names) do
        if hide then
            HideMinimapButton(btnName)
        else
            ShowMinimapButton(btnName)
        end
    end
end
```

Update `HideMinimapButton` hook to check per-button key instead of the old monolithic flag:
```lua
local function HideMinimapButton(name)
    local btn = _G[name]
    if not btn then return end
    btn:Hide()
    btn:SetAlpha(0)
    if not minimapButtonHooks[name] then
        hooksecurefunc(btn, "Show", function(self)
            local mp = _G._EBS_AceDB and _G._EBS_AceDB.profile.minimap
            if not mp then return end
            -- Find which key controls this button
            for _, entry in ipairs(minimapButtonMap) do
                for _, btnName in ipairs(entry.names) do
                    if btnName == name and mp[entry.key] then
                        self:Hide()
                        self:SetAlpha(0)
                        return
                    end
                end
            end
        end)
        minimapButtonHooks[name] = true
    end
end
```

- [ ] **Step 3: Update disabled block**

In the disabled block, restore all buttons:
```lua
for _, entry in ipairs(minimapButtonMap) do
    for _, btnName in ipairs(entry.names) do
        ShowMinimapButton(btnName)
    end
end
```

- [ ] **Step 4: Add options widgets**

Replace the old "Hide Minimap Buttons" toggle with multiple rows:

```lua
-- BUTTONS section header
_, h = W:SectionHeader(parent, "MINIMAP BUTTONS", y);  y = y - h

-- Hide Zoom Buttons | Hide Tracking
_, h = W:DualRow(parent, y,
    { type="toggle", text="Hide Zoom Buttons",
      disabled=function() local m = MinimapDB(); return m and not m.enabled end,
      disabledTooltip="Module is disabled",
      getValue=function() local m = MinimapDB(); return m and m.hideZoomButtons end,
      setValue=function(v) local m = MinimapDB(); if not m then return end; m.hideZoomButtons = v; RefreshMinimap() end },
    { type="toggle", text="Hide Tracking",
      disabled=function() local m = MinimapDB(); return m and not m.enabled end,
      disabledTooltip="Module is disabled",
      getValue=function() local m = MinimapDB(); return m and m.hideTrackingButton end,
      setValue=function(v) local m = MinimapDB(); if not m then return end; m.hideTrackingButton = v; RefreshMinimap() end }
);  y = y - h

-- Hide Calendar/Clock | Hide Mail
_, h = W:DualRow(parent, y,
    { type="toggle", text="Hide Calendar",
      disabled=function() local m = MinimapDB(); return m and not m.enabled end,
      disabledTooltip="Module is disabled",
      getValue=function() local m = MinimapDB(); return m and m.hideGameTime end,
      setValue=function(v) local m = MinimapDB(); if not m then return end; m.hideGameTime = v; RefreshMinimap() end },
    { type="toggle", text="Hide Mail Icon",
      disabled=function() local m = MinimapDB(); return m and not m.enabled end,
      disabledTooltip="Module is disabled",
      getValue=function() local m = MinimapDB(); return m and m.hideMail end,
      setValue=function(v) local m = MinimapDB(); if not m then return end; m.hideMail = v; RefreshMinimap() end }
);  y = y - h

-- Hide Raid Difficulty | Hide Crafting Order
_, h = W:DualRow(parent, y,
    { type="toggle", text="Hide Raid Difficulty",
      disabled=function() local m = MinimapDB(); return m and not m.enabled end,
      disabledTooltip="Module is disabled",
      getValue=function() local m = MinimapDB(); return m and m.hideRaidDifficulty end,
      setValue=function(v) local m = MinimapDB(); if not m then return end; m.hideRaidDifficulty = v; RefreshMinimap() end },
    { type="toggle", text="Hide Crafting Orders",
      disabled=function() local m = MinimapDB(); return m and not m.enabled end,
      disabledTooltip="Module is disabled",
      getValue=function() local m = MinimapDB(); return m and m.hideCraftingOrder end,
      setValue=function(v) local m = MinimapDB(); if not m then return end; m.hideCraftingOrder = v; RefreshMinimap() end }
);  y = y - h

-- Hide Addon Compartment | (spacer)
_, h = W:DualRow(parent, y,
    { type="toggle", text="Hide Addon Compartment",
      disabled=function() local m = MinimapDB(); return m and not m.enabled end,
      disabledTooltip="Module is disabled",
      getValue=function() local m = MinimapDB(); return m and m.hideAddonCompartment end,
      setValue=function(v) local m = MinimapDB(); if not m then return end; m.hideAddonCompartment = v; RefreshMinimap() end },
    { type="label", text="" }
);  y = y - h
```

- [ ] **Step 5: Migration** — Handle old `hideButtons` profile key gracefully. In `OnInitialize`, after DB creation:

```lua
-- Migrate old hideButtons → individual keys
local mp = EBS.db.profile.minimap
if mp.hideButtons ~= nil then
    if mp.hideButtons == true then
        mp.hideZoomButtons    = true
        mp.hideTrackingButton = true
        mp.hideGameTime       = true
    else
        -- User explicitly had buttons visible — override new defaults
        mp.hideZoomButtons    = false
        mp.hideTrackingButton = false
        mp.hideGameTime       = false
    end
    mp.hideButtons = nil
end
```

- [ ] **Step 6: Verify** — Each toggle independently hides/shows its button. Old profiles with `hideButtons=true` migrate correctly.

- [ ] **Step 7: Commit**
```bash
git add EllesmereUIBasics/EllesmereUIBasics.lua EllesmereUIBasics/EUI_Basics_Options.lua
git commit -m "feat(minimap): replace single button toggle with individual button controls"
```

---

### Task 7: Hide Addon Buttons on Mouseover

**Files:**
- Modify: `EllesmereUIBasics/EllesmereUIBasics.lua` (defaults, ApplyMinimap)
- Modify: `EllesmereUIBasics/EUI_Basics_Options.lua` (BuildMinimapPage)

**Context:** Third-party addons (DBM, Details, etc.) add buttons to the minimap via `LibDBIcon`. These buttons are children of `Minimap` with specific naming patterns or the `LibDBIcon10_` prefix. We collect them and toggle visibility on hover.

- [ ] **Step 1: Add profile default**

```lua
hideAddonButtons = false,  -- hide 3rd-party minimap buttons except on mouseover
```

- [ ] **Step 2: Add addon button mouseover logic**

Module-level (cache button list to avoid GC pressure from scanning every tick):
```lua
local addonButtonPoll = nil
local cachedAddonButtons = {}

local function RefreshAddonButtonCache()
    wipe(cachedAddonButtons)
    if not Minimap then return end
    for _, child in ipairs({ Minimap:GetChildren() }) do
        local name = child:GetName()
        if name and name:match("^LibDBIcon10_") then
            cachedAddonButtons[#cachedAddonButtons + 1] = child
        end
    end
end

local function SetAddonButtonsAlpha(alpha)
    for _, btn in ipairs(cachedAddonButtons) do
        btn:SetAlpha(alpha)
    end
end
```

- [ ] **Step 3: Wire into ApplyMinimap()**

```lua
-- Addon button mouseover
if p.hideAddonButtons then
    RefreshAddonButtonCache()
    SetAddonButtonsAlpha(0)
    if not addonButtonPoll then
        addonButtonPoll = CreateFrame("Frame")
        -- Refresh cache when new addons load (new LibDBIcon buttons may appear)
        addonButtonPoll:RegisterEvent("ADDON_LOADED")
        addonButtonPoll:SetScript("OnEvent", function()
            RefreshAddonButtonCache()
            local mp = _G._EBS_AceDB and _G._EBS_AceDB.profile.minimap
            if mp and mp.hideAddonButtons and not Minimap:IsMouseOver() then
                SetAddonButtonsAlpha(0)
            end
        end)
        local abElapsed = 0
        local wasOver = false
        addonButtonPoll:SetScript("OnUpdate", function(_, dt)
            abElapsed = abElapsed + dt
            if abElapsed < 0.15 then return end
            abElapsed = 0
            local over = Minimap:IsMouseOver()
            if over and not wasOver then
                wasOver = true
                SetAddonButtonsAlpha(1)
            elseif not over and wasOver then
                wasOver = false
                SetAddonButtonsAlpha(0)
            end
        end)
    end
    addonButtonPoll:Show()
else
    if addonButtonPoll then addonButtonPoll:Hide() end
    SetAddonButtonsAlpha(1)
end
```

Disabled block:
```lua
if addonButtonPoll then addonButtonPoll:Hide() end
RefreshAddonButtonCache()
SetAddonButtonsAlpha(1)
```

- [ ] **Step 4: Add options widget**

Update the Task 6 spacer row — put this toggle next to "Hide Addon Compartment":
```lua
-- Hide Addon Compartment | Hide Addon Buttons (mouseover)
_, h = W:DualRow(parent, y,
    { type="toggle", text="Hide Addon Compartment", ... },
    { type="toggle", text="Addon Buttons on Hover",
      disabled=function() local m = MinimapDB(); return m and not m.enabled end,
      disabledTooltip="Module is disabled",
      getValue=function() local m = MinimapDB(); return m and m.hideAddonButtons end,
      setValue=function(v) local m = MinimapDB(); if not m then return end; m.hideAddonButtons = v; RefreshMinimap() end }
);  y = y - h
```

- [ ] **Step 5: Verify** — Install an addon with a minimap button (or use LibDBIcon). Toggle on → buttons fade out. Hover minimap → they fade in. Mouse away → fade out.

- [ ] **Step 6: Commit**
```bash
git add EllesmereUIBasics/EllesmereUIBasics.lua EllesmereUIBasics/EUI_Basics_Options.lua
git commit -m "feat(minimap): hide addon minimap buttons with mouseover reveal"
```

---

### Task 8: Clock Display

**Files:**
- Modify: `EllesmereUIBasics/EllesmereUIBasics.lua` (defaults, ApplyMinimap)
- Modify: `EllesmereUIBasics/EUI_Basics_Options.lua` (BuildMinimapPage)

**Context:** Creates a FontString on the minimap frame showing current time. Uses `C_DateAndTime.GetCurrentCalendarTime()` or `date()`. Update every ~1s via OnUpdate.

- [ ] **Step 1: Add profile defaults**

```lua
showClock   = false,
clockFormat = "12h",  -- "12h" or "24h"
```

- [ ] **Step 2: Create clock frame and ticker**

Module-level:
```lua
local clockFrame   -- FontString
local clockTicker  -- OnUpdate frame

local function UpdateClock()
    if not clockFrame then return end
    local p = _G._EBS_AceDB and _G._EBS_AceDB.profile.minimap
    local fmt = (p and p.clockFormat == "24h") and "%H:%M" or "%I:%M %p"
    clockFrame:SetText(date(fmt))
end
```

- [ ] **Step 3: Wire into ApplyMinimap()**

In enabled block, after coords:
```lua
-- Clock
if p.showClock then
    if not clockFrame then
        clockFrame = minimap:CreateFontString(nil, "OVERLAY")
        clockFrame:SetFont(STANDARD_TEXT_FONT, 12, "OUTLINE")
        -- Anchored below the minimap, outside the border area (border extends +borderSize px)
        clockFrame:SetPoint("TOP", minimap, "BOTTOM", 0, -6)
        clockFrame:SetTextColor(1, 1, 1, 0.9)
    end
    clockFrame:Show()
    if not clockTicker then
        clockTicker = CreateFrame("Frame")
        local elapsed = 0
        clockTicker:SetScript("OnUpdate", function(_, dt)
            elapsed = elapsed + dt
            if elapsed < 1 then return end
            elapsed = 0
            UpdateClock()
        end)
    end
    clockTicker:Show()
    UpdateClock()
else
    if clockFrame then clockFrame:Hide() end
    if clockTicker then clockTicker:Hide() end
end
```

Disabled block:
```lua
if clockFrame then clockFrame:Hide() end
if clockTicker then clockTicker:Hide() end
```

- [ ] **Step 4: Add options widgets**

```lua
-- Show Clock | Clock Format
_, h = W:DualRow(parent, y,
    { type="toggle", text="Show Clock",
      disabled=function() local m = MinimapDB(); return m and not m.enabled end,
      disabledTooltip="Module is disabled",
      getValue=function() local m = MinimapDB(); return m and m.showClock end,
      setValue=function(v) local m = MinimapDB(); if not m then return end; m.showClock = v; RefreshMinimap() end },
    { type="dropdown", text="Clock Format",
      values = { ["12h"] = "12 Hour", ["24h"] = "24 Hour" },
      order  = { "12h", "24h" },
      disabled=function() local m = MinimapDB(); return m and (not m.enabled or not m.showClock) end,
      disabledTooltip="Module is disabled",
      getValue=function() local m = MinimapDB(); return m and m.clockFormat or "12h" end,
      setValue=function(v) local m = MinimapDB(); if not m then return end; m.clockFormat = v; RefreshMinimap() end }
);  y = y - h
```

- [ ] **Step 5: Verify** — Toggle clock on → time appears below minimap. Switch 12h/24h → format changes. Toggle off → hidden.

- [ ] **Step 6: Commit**
```bash
git add EllesmereUIBasics/EllesmereUIBasics.lua EllesmereUIBasics/EUI_Basics_Options.lua
git commit -m "feat(minimap): add clock display with 12h/24h format"
```

---

### Task 9: Final Integration & Options Layout Polish

**Files:**
- Modify: `EllesmereUIBasics/EUI_Basics_Options.lua` (BuildMinimapPage — final layout)

**Context:** This task assembles the final options page layout, ensuring all rows from Tasks 1-8 flow correctly with proper section headers and logical grouping.

- [ ] **Step 1: Finalize BuildMinimapPage layout order**

The final page structure should be:

```
SECTION: MINIMAP
  Row 1: Visibility | Visibility Options        (existing)
  Row 2: Shape | Border Thickness                (Tasks 1+2)
  Row 3: Scale | Border Color                    (existing, unchanged)
  Row 4: Hide Zone Text | Lock Position          (existing + Task 5)

SECTION: MINIMAP OVERLAYS
  Row 5: Show Coordinates | Coord Precision      (Task 3)
  Row 6: Show Clock | Clock Format               (Task 8)

SECTION: MINIMAP ZOOM
  Row 7: Scroll Zoom | Auto Zoom Out             (Task 4)

SECTION: MINIMAP BUTTONS
  Row 8:  Hide Zoom Buttons | Hide Tracking      (Task 6)
  Row 9:  Hide Calendar | Hide Mail Icon         (Task 6)
  Row 10: Hide Raid Difficulty | Hide Crafting    (Task 6)
  Row 11: Hide Addon Compartment | Addon Btns Hover (Tasks 6+7)
```

- [ ] **Step 2: Move Lock Position** — Combine with Hide Zone Text row (replace "Hide Minimap Buttons"):

```lua
-- Hide Zone Text | Lock Position
_, h = W:DualRow(parent, y,
    { type="toggle", text="Hide Zone Text", ... },
    { type="toggle", text="Lock Position", ... }
);  y = y - h
```

- [ ] **Step 3: Verify full page** — Open Basics → Minimap. All rows render. No overlaps. Every widget reads/writes correct profile key. Disabled state works for all. Scroll if needed.

- [ ] **Step 4: Commit**
```bash
git add EllesmereUIBasics/EUI_Basics_Options.lua
git commit -m "feat(minimap): finalize options page layout with section grouping"
```

---

## Execution Order

Tasks 1-8 can largely be done sequentially since they all modify the same two files. However, the logical dependency chain is:

```
Task 1 (Shape) ──→ Task 2 (Border Thickness) ─┐
                                                ├──→ Task 9 (Layout Polish)
Task 3 (Coords) ──→ Task 4 (Zoom) ────────────┤
                                                │
Task 5 (Drag/Lock) ───────────────────────────┤
                                                │
Task 6 (Button Toggles) ──→ Task 7 (Addon Btns)┘
                                                │
Task 8 (Clock) ────────────────────────────────┘
```

Task 9 is always last — it reconciles the final page layout.

## Migration Notes

- Old profiles with `hideButtons = true` are migrated in Task 6 (Step 5).
- New defaults are chosen to match current behavior: zoom/tracking/calendar hidden by default, mail/difficulty/crafting visible.
- `position = nil` means "use Blizzard default position" — no migration needed.
