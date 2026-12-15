# Chat Enhancements Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Enhance the EllesmereUIBasics chat module with 10 new features that close the gap with Chattynator while staying within the "skin and enhance" architecture (no full chat replacement).

**Architecture:** All features build on top of Blizzard's native chat system. Visual tweaks (font, spacing, fade) extend the existing `SkinChatFrame()` in `EllesmereUIBasics.lua`. Message-level features (class colors, URLs, channel shortening, timestamps) use `ChatFrame_AddMessageEventFilter` in a new `EllesmereUIBasics_Chat.lua`. UI features (copy dialog, search) live in the same new file. Extended options go in a new `EUI_Basics_Chat_Options.lua` that the existing chat page builder calls into.

**Tech Stack:** WoW Lua API, LibSharedMedia-3.0 (already loaded), `ChatFrame_AddMessageEventFilter`, `SetItemRef` hook for custom hyperlinks, EllesmereUI widget system (`W:DualRow`, `W:SectionHeader`, dropdowns, sliders, toggles).

---

## File Map

| File | Action | Responsibility |
|------|--------|---------------|
| `EllesmereUIBasics/EllesmereUIBasics.lua` | Modify | Add new DB defaults; extend `SkinChatFrame()` with font face, outline, shadow, spacing, fade |
| `EllesmereUIBasics/EllesmereUIBasics_Chat.lua` | Create | Message filters (class colors, URLs, channel shortening, timestamps), copy dialog, search, slash commands |
| `EllesmereUIBasics/EUI_Basics_Chat_Options.lua` | Create | Extended chat options section builder called from existing chat page |
| `EllesmereUIBasics/EUI_Basics_Options.lua` | Modify | Import and call extended chat options builder from `BuildChatPage` |
| `EllesmereUIBasics/EllesmereUIBasics.toc` | Modify | Add new files to load order |

---

## Task 1: Add New DB Defaults and TOC Entry

**Files:**
- Modify: `EllesmereUIBasics/EllesmereUIBasics.lua:10-27` (defaults table, chat section)
- Modify: `EllesmereUIBasics/EllesmereUIBasics.toc`

- [ ] **Step 1: Add new chat defaults to the defaults table**

In `EllesmereUIBasics.lua`, extend the `defaults.profile.chat` table (after line 20, before the closing `},` of chat):

```lua
chat = {
    enabled       = true,
    bgAlpha       = 0.6,
    borderR       = 0.05, borderG = 0.05, borderB = 0.05, borderA = 1,
    useClassColor = false,
    fontSize      = 14,
    hideButtons   = false,
    hideTabFlash  = false,
    visibility    = "always",
    visOnlyInstances = false,
    visHideHousing   = false,
    visHideMounted   = false,
    visHideNoTarget  = false,
    visHideNoEnemy   = false,
    -- New fields
    fontFace           = nil,          -- nil = preserve current, else LSM font name
    fontOutline        = "",           -- "", "OUTLINE", "THICKOUTLINE"
    fontShadow         = true,         -- toggle shadow on/off
    classColorNames    = true,         -- color player names by class
    clickableURLs      = true,         -- detect and linkify URLs
    shortenChannels    = "off",        -- "off", "short", "minimal"
    timestamps         = "none",       -- "none","HH:MM","HH:MM:SS","HH:MM AP","HH:MM:SS AP"
    timestampSeparator = false,        -- vertical bar between timestamp and message
    messageFadeEnabled = true,         -- enable message fading
    messageFadeTime    = 120,          -- seconds before fade (5-240)
    messageSpacing     = 0,            -- line spacing (0-10)
    copyButton         = false,        -- show copy button on chat frame
    copyLines          = 200,          -- lines to include in copy (50-500)
    showSearchButton   = true,         -- show search button on chat frame
},
```

- [ ] **Step 2: Add new files to the TOC**

In `EllesmereUIBasics.toc`, add the new files after `EllesmereUIBasics.lua` and before the quest tracker:

```
# Main Lua
EllesmereUIBasics.lua
EllesmereUIBasics_Chat.lua
EllesmereUIBasics_QuestTracker.lua
EllesmereUIBasics_Cursor.lua

# Options
EUI_Basics_Chat_Options.lua
EUI_Basics_QuestTracker_Options.lua
EUI_Basics_Cursor_Options.lua
EUI_Basics_Options.lua
```

Note: `EllesmereUIBasics_Chat.lua` must load after `EllesmereUIBasics.lua` (needs `_G._EBS_AceDB`). `EUI_Basics_Chat_Options.lua` must load before `EUI_Basics_Options.lua` (which calls into it).

- [ ] **Step 3: Commit**

```bash
git add EllesmereUIBasics/EllesmereUIBasics.lua EllesmereUIBasics/EllesmereUIBasics.toc
git commit -m "feat(chat): add new DB defaults and TOC entries for chat enhancements"
```

---

## Task 2: Font Face, Outline, and Shadow in SkinChatFrame

**Files:**
- Modify: `EllesmereUIBasics/EllesmereUIBasics.lua:215-224` (`SkinChatFrame` font section)

- [ ] **Step 1: Replace the font size block in SkinChatFrame**

The current code at lines 215-224 only changes font size. Replace with full font control:

```lua
    -- Font: face, size, outline, shadow
    do
        local fontObj = chatFrame:GetFontObject()
        if fontObj then
            local curFont, _, curFlags = fontObj:GetFont()
            -- Face: use configured LSM font or preserve current
            local face = curFont
            if p.fontFace then
                local lsm = LibStub and LibStub("LibSharedMedia-3.0", true)
                if lsm then
                    local lsmPath = lsm:Fetch("font", p.fontFace)
                    if lsmPath then face = lsmPath end
                end
            end
            -- Outline
            local outline = p.fontOutline or ""
            -- Apply
            chatFrame:SetFont(face, p.fontSize, outline)
            -- Shadow
            if p.fontShadow then
                chatFrame:SetShadowOffset(1, -1)
                chatFrame:SetShadowColor(0, 0, 0, 1)
            else
                chatFrame:SetShadowOffset(0, 0)
                chatFrame:SetShadowColor(0, 0, 0, 0)
            end
        end
    end
```

- [ ] **Step 2: Add message spacing and fade after the font block**

Add after the font block, before `skinnedChatFrames[chatFrame] = true`:

```lua
    -- Message spacing
    if chatFrame.SetSpacing then
        chatFrame:SetSpacing(p.messageSpacing or 0)
    end

    -- Message fade
    if chatFrame.SetTimeVisible then
        if p.messageFadeEnabled then
            chatFrame:SetTimeVisible(p.messageFadeTime or 120)
            chatFrame:SetFadeDuration(3)
        else
            chatFrame:SetTimeVisible(9999)
            chatFrame:SetFadeDuration(0)
        end
    end
```

- [ ] **Step 3: Test in-game**

Load WoW, verify:
- Default behavior unchanged (fontFace=nil preserves current font)
- No Lua errors on login
- Chat frames render correctly

- [ ] **Step 4: Commit**

```bash
git add EllesmereUIBasics/EllesmereUIBasics.lua
git commit -m "feat(chat): add font face, outline, shadow, spacing, and fade to SkinChatFrame"
```

---

## Task 3: Create EllesmereUIBasics_Chat.lua — Message Filters

**Files:**
- Create: `EllesmereUIBasics/EllesmereUIBasics_Chat.lua`

This file implements all message-level features. It reads config from `_G._EBS_AceDB.profile.chat` (the same global bridge pattern used by other files).

- [ ] **Step 1: Create the file scaffold with channel shortening**

```lua
-------------------------------------------------------------------------------
--  EllesmereUIBasics_Chat.lua
--  Message-level chat enhancements: class colors, URLs, channel shortening,
--  timestamps, copy dialog, and search.
-------------------------------------------------------------------------------
local ADDON_NAME = ...

local function GetChatDB()
    local db = _G._EBS_AceDB
    return db and db.profile and db.profile.chat
end

-------------------------------------------------------------------------------
--  Channel Shortening
-------------------------------------------------------------------------------
local CHANNEL_ABBREVS = {
    ["General"]         = "G",
    ["Trade"]           = "T",
    ["LocalDefense"]    = "LD",
    ["LookingForGroup"] = "LFG",
    ["WorldDefense"]    = "WD",
    ["Newcomer"]        = "N",
    ["Services"]        = "S",
}

local function ShortenChannelName(channelName, mode)
    if mode == "off" then return nil end
    -- Match "N. ChannelName" pattern (e.g., "2. Trade - City")
    local num, name = channelName:match("^(%d+)%.%s*(.+)")
    if not num then return nil end
    -- Strip region suffix: "Trade - City" → "Trade"
    local baseName = name:match("^(%S+)") or name
    local short = CHANNEL_ABBREVS[baseName]
    if short then
        if mode == "minimal" then
            return short
        else
            return num .. ". " .. short
        end
    end
    return nil
end

-- Filter: rewrite channel headers in chat messages
local CHANNEL_EVENTS = {
    "CHAT_MSG_CHANNEL",
}

local function ChannelFilter(self, event, msg, author, lang, channelName, ...)
    local p = GetChatDB()
    if not p or p.shortenChannels == "off" then return false end
    -- channelName is arg4 for CHAT_MSG_CHANNEL
    local short = ShortenChannelName(channelName, p.shortenChannels)
    if short then
        -- Replace channel name in the raw channel string
        -- The actual channel header is built by Blizzard from channelName arg
        -- We need to modify the channelName (arg4) which becomes the display
        return false, msg, author, lang, short, ...
    end
    return false
end

for _, event in ipairs(CHANNEL_EVENTS) do
    ChatFrame_AddMessageEventFilter(event, ChannelFilter)
end
```

- [ ] **Step 2: Add class-colored names**

Note: `ChatFrame_AddMessageEventFilter` receives raw message text, NOT formatted
output with `|Hplayer:` links. Those links are added later by `GetColoredName()`.
So we hook `GetColoredName` instead — this is the standard approach used by Prat
and other chat addons for class-coloring player names.

Append to the same file:

```lua
-------------------------------------------------------------------------------
--  Class-Colored Names
--  Hook GetColoredName() which is called by ChatFrame_MessageEventHandler
--  to produce the display name shown in chat. This runs AFTER message filters
--  but BEFORE the final AddMessage, so it's the correct place to inject
--  class color codes into the player name.
-------------------------------------------------------------------------------
local origGetColoredName

local function ClassColoredGetColoredName(event, ...)
    local p = GetChatDB()
    if not p or not p.classColorNames then
        return origGetColoredName(event, ...)
    end

    -- GetColoredName args: event, arg1(msg), arg2(author), ... arg12(guid)
    local guid = select(12, ...)
    if guid and guid ~= "" then
        local _, engClass = GetPlayerInfoByGUID(guid)
        if engClass then
            local cc = RAID_CLASS_COLORS[engClass]
            if cc then
                local name = origGetColoredName(event, ...)
                -- Strip any existing color codes from the name
                local plainName = name:gsub("|c%x%x%x%x%x%x%x%x", ""):gsub("|r", "")
                return ("|cff%02x%02x%02x%s|r"):format(
                    math.floor(cc.r * 255 + 0.5),
                    math.floor(cc.g * 255 + 0.5),
                    math.floor(cc.b * 255 + 0.5),
                    plainName)
            end
        end
    end
    return origGetColoredName(event, ...)
end

-- Install hook once at load time
if GetColoredName then
    origGetColoredName = GetColoredName
    GetColoredName = ClassColoredGetColoredName
end
```

- [ ] **Step 3: Add clickable URLs**

Append to the same file:

```lua
-------------------------------------------------------------------------------
--  Clickable URLs
-------------------------------------------------------------------------------
local URL_PATTERNS = {
    -- protocol://anything
    "(https?://[%w_.~!*'();:@&=+$,/?#%%%-]+)",
    -- www.domain.tld/path
    "(www%.[%w_%-]+%.%w+[%w_.~!*'();:@&=+$,/?#%%%-]*)",
}

local function LinkifyURLs(msg)
    for _, pat in ipairs(URL_PATTERNS) do
        msg = msg:gsub(pat, function(url)
            -- Don't double-linkify (already inside a |H...|h)
            return "|Heuiurl:" .. url .. "|h|cff3399FF[" .. url .. "]|r|h"
        end)
    end
    return msg
end

-- Apply to all chat message events
local URL_EVENTS = {
    "CHAT_MSG_SAY", "CHAT_MSG_YELL", "CHAT_MSG_EMOTE",
    "CHAT_MSG_GUILD", "CHAT_MSG_OFFICER",
    "CHAT_MSG_PARTY", "CHAT_MSG_PARTY_LEADER",
    "CHAT_MSG_RAID", "CHAT_MSG_RAID_LEADER", "CHAT_MSG_RAID_WARNING",
    "CHAT_MSG_INSTANCE_CHAT", "CHAT_MSG_INSTANCE_CHAT_LEADER",
    "CHAT_MSG_WHISPER", "CHAT_MSG_WHISPER_INFORM",
    "CHAT_MSG_BN_WHISPER", "CHAT_MSG_BN_WHISPER_INFORM",
    "CHAT_MSG_CHANNEL",
}

local function URLFilter(self, event, msg, ...)
    local p = GetChatDB()
    if not p or not p.clickableURLs then return false end
    -- Skip if message already has hyperlinks containing URLs
    if msg:find("|Heuiurl:") then return false end
    local linked = LinkifyURLs(msg)
    if linked ~= msg then
        return false, linked, ...
    end
    return false
end

for _, event in ipairs(URL_EVENTS) do
    ChatFrame_AddMessageEventFilter(event, URLFilter)
end

-- Hook SetItemRef to handle euiurl clicks → copy dialog
-- SetItemRef is the standard API for handling custom hyperlink clicks in WoW.
-- It fires when any hyperlink in chat is clicked, before Blizzard's default handling.
local origSetItemRef = SetItemRef
function SetItemRef(link, text, button, chatFrame)
    local url = link:match("^euiurl:(.+)")
    if url then
        -- Show a copy popup
        local popup = _G["EBS_URLCopyDialog"]
        if not popup then
            popup = CreateFrame("Frame", "EBS_URLCopyDialog", UIParent, "BackdropTemplate")
            popup:SetSize(450, 80)
            popup:SetPoint("CENTER")
            popup:SetFrameStrata("DIALOG")
            popup:SetBackdrop({
                bgFile   = "Interface\\ChatFrame\\ChatFrameBackground",
                edgeFile = "Interface\\Tooltips\\UI-Tooltip-Border",
                edgeSize = 12, insets = { left = 3, right = 3, top = 3, bottom = 3 },
            })
            popup:SetBackdropColor(0.05, 0.05, 0.05, 0.95)
            popup:SetBackdropBorderColor(0.3, 0.3, 0.3, 1)

            local title = popup:CreateFontString(nil, "OVERLAY", "GameFontNormalSmall")
            title:SetPoint("TOPLEFT", 12, -8)
            title:SetText("Copy URL (Ctrl+C)")
            title:SetTextColor(0.7, 0.7, 0.7)

            local eb = CreateFrame("EditBox", nil, popup, "InputBoxTemplate")
            eb:SetSize(420, 20)
            eb:SetPoint("BOTTOM", 0, 16)
            eb:SetAutoFocus(true)
            eb:SetScript("OnEscapePressed", function() popup:Hide() end)
            eb:SetScript("OnEnterPressed", function() popup:Hide() end)
            popup._editBox = eb

            popup:SetScript("OnShow", function(self)
                self._editBox:SetText(self._url or "")
                self._editBox:HighlightText()
                self._editBox:SetFocus()
            end)
            popup:EnableMouse(true)
            popup:SetMovable(true)
            popup:RegisterForDrag("LeftButton")
            popup:SetScript("OnDragStart", popup.StartMoving)
            popup:SetScript("OnDragStop", popup.StopMovingOrSizing)
            tinsert(UISpecialFrames, "EBS_URLCopyDialog")
        end
        popup._url = url
        popup:Show()
        return
    end
    return origSetItemRef(link, text, button, chatFrame)
end
```

- [ ] **Step 4: Add timestamps**

Append to the same file:

```lua
-------------------------------------------------------------------------------
--  Timestamps
-------------------------------------------------------------------------------
-- WoW's showTimestamps CVar expects date() format strings with surrounding brackets/spaces
local TIMESTAMP_FORMATS = {
    ["none"]         = "none",
    ["HH:MM"]        = "[%H:%M] ",
    ["HH:MM:SS"]     = "[%H:%M:%S] ",
    ["HH:MM AP"]     = "[%I:%M %p] ",
    ["HH:MM:SS AP"]  = "[%I:%M:%S %p] ",
}

local function ApplyTimestamps()
    local p = GetChatDB()
    if not p then return end
    local fmt = p.timestamps or "none"
    local cvarFmt = TIMESTAMP_FORMATS[fmt] or "none"
    SetCVar("showTimestamps", cvarFmt)
end

-- Expose for options refresh
_G._EBS_ApplyTimestamps = ApplyTimestamps

-- Apply on login
local tsFrame = CreateFrame("Frame")
tsFrame:RegisterEvent("PLAYER_LOGIN")
tsFrame:SetScript("OnEvent", function(self)
    self:UnregisterEvent("PLAYER_LOGIN")
    C_Timer.After(0.5, ApplyTimestamps)
end)
```

- [ ] **Step 5: Commit**

```bash
git add EllesmereUIBasics/EllesmereUIBasics_Chat.lua
git commit -m "feat(chat): add message filters — class colors, URLs, channel shortening, timestamps"
```

---

## Task 4: Copy Chat Dialog

**Files:**
- Modify: `EllesmereUIBasics/EllesmereUIBasics_Chat.lua` (append)

- [ ] **Step 1: Add the copy chat dialog and /copy slash command**

Append to `EllesmereUIBasics_Chat.lua`:

```lua
-------------------------------------------------------------------------------
--  Copy Chat
-------------------------------------------------------------------------------
local function StripHyperlinks(text)
    -- Remove texture escapes
    text = text:gsub("|T.-|t", "")
    -- Remove atlas escapes
    text = text:gsub("|A.-|a", "")
    -- Convert hyperlinks to plain text: |Htype:data|h[text]|h → text
    text = text:gsub("|H.-|h%[?(.-)]?|h", "%1")
    -- Remove color codes
    text = text:gsub("|c%x%x%x%x%x%x%x%x", "")
    text = text:gsub("|r", "")
    -- Remove any remaining escape sequences
    text = text:gsub("|n", "\n")
    return text
end

local function GetChatMessages(chatFrame, numLines)
    local messages = {}
    local total = chatFrame:GetNumMessages()
    local start = math.max(1, total - numLines + 1)
    for i = start, total do
        local msg = chatFrame:GetMessageInfo(i)
        if msg then
            messages[#messages + 1] = StripHyperlinks(msg)
        end
    end
    return table.concat(messages, "\n")
end

local copyFrame

local function ShowCopyDialog(chatFrame)
    local p = GetChatDB()
    local numLines = (p and p.copyLines) or 200

    if not copyFrame then
        copyFrame = CreateFrame("Frame", "EBS_CopyChatDialog", UIParent, "BackdropTemplate")
        copyFrame:SetSize(600, 400)
        copyFrame:SetPoint("CENTER")
        copyFrame:SetFrameStrata("DIALOG")
        copyFrame:SetBackdrop({
            bgFile   = "Interface\\ChatFrame\\ChatFrameBackground",
            edgeFile = "Interface\\Tooltips\\UI-Tooltip-Border",
            edgeSize = 12, insets = { left = 3, right = 3, top = 3, bottom = 3 },
        })
        copyFrame:SetBackdropColor(0.05, 0.05, 0.05, 0.95)
        copyFrame:SetBackdropBorderColor(0.3, 0.3, 0.3, 1)
        copyFrame:EnableMouse(true)
        copyFrame:SetMovable(true)
        copyFrame:RegisterForDrag("LeftButton")
        copyFrame:SetScript("OnDragStart", copyFrame.StartMoving)
        copyFrame:SetScript("OnDragStop", copyFrame.StopMovingOrSizing)
        tinsert(UISpecialFrames, "EBS_CopyChatDialog")

        -- Title
        local title = copyFrame:CreateFontString(nil, "OVERLAY", "GameFontNormalLarge")
        title:SetPoint("TOPLEFT", 12, -12)
        title:SetText("Copy Chat")
        title:SetTextColor(0.8, 0.8, 0.8)

        -- Close button
        local close = CreateFrame("Button", nil, copyFrame, "UIPanelCloseButton")
        close:SetPoint("TOPRIGHT", -2, -2)

        -- Scroll frame
        local scroll = CreateFrame("ScrollFrame", "EBS_CopyChatScroll", copyFrame, "UIPanelScrollFrameTemplate")
        scroll:SetPoint("TOPLEFT", 12, -36)
        scroll:SetPoint("BOTTOMRIGHT", -30, 12)

        local editBox = CreateFrame("EditBox", nil, scroll)
        editBox:SetMultiLine(true)
        editBox:SetFontObject("ChatFontNormal")
        editBox:SetWidth(540)
        editBox:SetAutoFocus(false)
        editBox:SetScript("OnEscapePressed", function() copyFrame:Hide() end)
        scroll:SetScrollChild(editBox)
        copyFrame._editBox = editBox
    end

    local text = GetChatMessages(chatFrame or ChatFrame1, numLines)
    copyFrame._editBox:SetText(text)
    copyFrame:Show()
    copyFrame._editBox:HighlightText()
    copyFrame._editBox:SetFocus()
end

_G._EBS_ShowCopyDialog = ShowCopyDialog

-- Slash command
SLASH_EUICOPY1 = "/copy"
SlashCmdList["EUICOPY"] = function()
    local chatFrame = SELECTED_CHAT_FRAME or ChatFrame1
    ShowCopyDialog(chatFrame)
end
```

- [ ] **Step 2: Add the optional copy button on chat frames**

Append to the same file:

```lua
-------------------------------------------------------------------------------
--  Copy Button (optional, shown on chat frame toolbar)
-------------------------------------------------------------------------------
local copyButtons = {}

local function CreateCopyButton(chatFrame)
    if copyButtons[chatFrame] then return copyButtons[chatFrame] end
    local btn = CreateFrame("Button", nil, chatFrame)
    btn:SetSize(20, 20)
    btn:SetPoint("TOPRIGHT", chatFrame, "TOPRIGHT", -2, -2)
    btn:SetNormalTexture("Interface\\Buttons\\UI-GuildButton-PublicNote-Up")
    btn:SetHighlightTexture("Interface\\Buttons\\UI-GuildButton-PublicNote-Up")
    btn:GetHighlightTexture():SetAlpha(0.3)
    btn:SetScript("OnClick", function()
        ShowCopyDialog(chatFrame)
    end)
    btn:SetScript("OnEnter", function(self)
        GameTooltip:SetOwner(self, "ANCHOR_TOP")
        GameTooltip:AddLine("Copy Chat", 1, 1, 1)
        GameTooltip:Show()
    end)
    btn:SetScript("OnLeave", GameTooltip_Hide)
    copyButtons[chatFrame] = btn
    return btn
end

-- Called from ApplyChat or options refresh
function _G._EBS_UpdateCopyButtons()
    local p = GetChatDB()
    if not p or not p.enabled then return end
    for i = 1, NUM_CHAT_WINDOWS or 10 do
        local cf = _G["ChatFrame" .. i]
        if cf then
            if p.copyButton then
                local btn = CreateCopyButton(cf)
                btn:Show()
            elseif copyButtons[cf] then
                copyButtons[cf]:Hide()
            end
        end
    end
end
```

- [ ] **Step 3: Commit**

```bash
git add EllesmereUIBasics/EllesmereUIBasics_Chat.lua
git commit -m "feat(chat): add copy dialog with /copy command and optional copy button"
```

---

## Task 5: Chat Search

**Files:**
- Modify: `EllesmereUIBasics/EllesmereUIBasics_Chat.lua` (append)

- [ ] **Step 1: Add search functionality**

Append to `EllesmereUIBasics_Chat.lua`:

```lua
-------------------------------------------------------------------------------
--  Chat Search
-------------------------------------------------------------------------------
local searchFrame

local function CreateSearchFrame()
    if searchFrame then return searchFrame end

    searchFrame = CreateFrame("Frame", "EBS_ChatSearchDialog", UIParent, "BackdropTemplate")
    searchFrame:SetSize(600, 400)
    searchFrame:SetPoint("CENTER")
    searchFrame:SetFrameStrata("DIALOG")
    searchFrame:SetBackdrop({
        bgFile   = "Interface\\ChatFrame\\ChatFrameBackground",
        edgeFile = "Interface\\Tooltips\\UI-Tooltip-Border",
        edgeSize = 12, insets = { left = 3, right = 3, top = 3, bottom = 3 },
    })
    searchFrame:SetBackdropColor(0.05, 0.05, 0.05, 0.95)
    searchFrame:SetBackdropBorderColor(0.3, 0.3, 0.3, 1)
    searchFrame:EnableMouse(true)
    searchFrame:SetMovable(true)
    searchFrame:RegisterForDrag("LeftButton")
    searchFrame:SetScript("OnDragStart", searchFrame.StartMoving)
    searchFrame:SetScript("OnDragStop", searchFrame.StopMovingOrSizing)
    tinsert(UISpecialFrames, "EBS_ChatSearchDialog")

    -- Title
    local title = searchFrame:CreateFontString(nil, "OVERLAY", "GameFontNormalLarge")
    title:SetPoint("TOPLEFT", 12, -12)
    title:SetText("Search Chat")
    title:SetTextColor(0.8, 0.8, 0.8)

    -- Close button
    local close = CreateFrame("Button", nil, searchFrame, "UIPanelCloseButton")
    close:SetPoint("TOPRIGHT", -2, -2)

    -- Search input
    local input = CreateFrame("EditBox", nil, searchFrame, "InputBoxTemplate")
    input:SetSize(520, 20)
    input:SetPoint("TOPLEFT", 14, -36)
    input:SetAutoFocus(true)
    searchFrame._input = input

    -- Search button
    local searchBtn = CreateFrame("Button", nil, searchFrame, "UIPanelButtonTemplate")
    searchBtn:SetSize(50, 22)
    searchBtn:SetPoint("LEFT", input, "RIGHT", 4, 0)
    searchBtn:SetText("Go")

    -- Results scroll
    local scroll = CreateFrame("ScrollFrame", "EBS_ChatSearchScroll", searchFrame, "UIPanelScrollFrameTemplate")
    scroll:SetPoint("TOPLEFT", 12, -64)
    scroll:SetPoint("BOTTOMRIGHT", -30, 12)

    local results = CreateFrame("EditBox", nil, scroll)
    results:SetMultiLine(true)
    results:SetFontObject("ChatFontNormal")
    results:SetWidth(540)
    results:SetAutoFocus(false)
    results:SetScript("OnEscapePressed", function() searchFrame:Hide() end)
    scroll:SetScrollChild(results)
    searchFrame._results = results

    local function DoSearch()
        local query = input:GetText()
        if not query or query == "" then return end
        local chatFrame = SELECTED_CHAT_FRAME or ChatFrame1
        local total = chatFrame:GetNumMessages()
        local matches = {}
        local lowerQuery = query:lower()
        for i = 1, total do
            local msg = chatFrame:GetMessageInfo(i)
            if msg then
                local plain = StripHyperlinks(msg)
                if plain:lower():find(lowerQuery, 1, true) then
                    matches[#matches + 1] = plain
                end
            end
        end
        if #matches == 0 then
            results:SetText("No results found for: " .. query)
        else
            results:SetText(table.concat(matches, "\n"))
        end
        results:SetCursorPosition(0)
    end

    searchBtn:SetScript("OnClick", DoSearch)
    input:SetScript("OnEnterPressed", DoSearch)
    input:SetScript("OnEscapePressed", function() searchFrame:Hide() end)

    return searchFrame
end

local function ShowSearchDialog()
    local frame = CreateSearchFrame()
    frame:Show()
    frame._input:SetText("")
    frame._results:SetText("")
    frame._input:SetFocus()
end

_G._EBS_ShowSearchDialog = ShowSearchDialog

-- Search button on chat frames
local searchButtons = {}

local function CreateSearchButton(chatFrame)
    if searchButtons[chatFrame] then return searchButtons[chatFrame] end
    local btn = CreateFrame("Button", nil, chatFrame)
    btn:SetSize(20, 20)
    -- Position left of copy button if it exists
    local copyBtn = copyButtons[chatFrame]
    if copyBtn then
        btn:SetPoint("RIGHT", copyBtn, "LEFT", -2, 0)
    else
        btn:SetPoint("TOPRIGHT", chatFrame, "TOPRIGHT", -2, -2)
    end
    btn:SetNormalTexture("Interface\\Common\\UI-Searchbox-Icon")
    btn:SetHighlightTexture("Interface\\Common\\UI-Searchbox-Icon")
    btn:GetHighlightTexture():SetAlpha(0.3)
    btn:SetScript("OnClick", ShowSearchDialog)
    btn:SetScript("OnEnter", function(self)
        GameTooltip:SetOwner(self, "ANCHOR_TOP")
        GameTooltip:AddLine("Search Chat", 1, 1, 1)
        GameTooltip:Show()
    end)
    btn:SetScript("OnLeave", GameTooltip_Hide)
    searchButtons[chatFrame] = btn
    return btn
end

function _G._EBS_UpdateSearchButtons()
    local p = GetChatDB()
    if not p or not p.enabled then return end
    for i = 1, NUM_CHAT_WINDOWS or 10 do
        local cf = _G["ChatFrame" .. i]
        if cf then
            if p.showSearchButton then
                local btn = CreateSearchButton(cf)
                btn:Show()
            elseif searchButtons[cf] then
                searchButtons[cf]:Hide()
            end
        end
    end
end
```

- [ ] **Step 2: Commit**

```bash
git add EllesmereUIBasics/EllesmereUIBasics_Chat.lua
git commit -m "feat(chat): add search dialog with search button on chat frames"
```

---

## Task 6: Wire Chat Features into ApplyChat

**Files:**
- Modify: `EllesmereUIBasics/EllesmereUIBasics.lua:268-341` (ApplyChat function)

- [ ] **Step 1: Add calls to new chat features at the end of ApplyChat**

After the tab flash block (around line 339), before the closing `end` of `ApplyChat()`, add:

```lua
    -- Apply timestamps (from EllesmereUIBasics_Chat.lua)
    if _G._EBS_ApplyTimestamps then _G._EBS_ApplyTimestamps() end

    -- Update copy/search buttons (from EllesmereUIBasics_Chat.lua)
    if _G._EBS_UpdateCopyButtons then _G._EBS_UpdateCopyButtons() end
    if _G._EBS_UpdateSearchButtons then _G._EBS_UpdateSearchButtons() end
```

- [ ] **Step 2: Also expose ApplyChat globally for the new chat features to call**

Verify `_G._EBS_ApplyChat = ApplyChat` already exists at line 719. (It does — no change needed.)

- [ ] **Step 3: Commit**

```bash
git add EllesmereUIBasics/EllesmereUIBasics.lua
git commit -m "feat(chat): wire new chat features into ApplyChat lifecycle"
```

---

## Task 7: Create Extended Chat Options

**Files:**
- Create: `EllesmereUIBasics/EUI_Basics_Chat_Options.lua`

- [ ] **Step 1: Create the extended options builder**

This file exports a function that the existing `BuildChatPage` calls to add the new option rows below the existing ones.

```lua
-------------------------------------------------------------------------------
--  EUI_Basics_Chat_Options.lua
--  Extended chat options: font face, outline, shadow, class colors, URLs,
--  channel shortening, timestamps, message fade, spacing, copy, search.
-------------------------------------------------------------------------------
local ADDON_NAME, ns = ...

local SECTION_ENHANCEMENTS = "ENHANCEMENTS"
local SECTION_FONT         = "FONT"

local initFrame = CreateFrame("Frame")
initFrame:RegisterEvent("PLAYER_LOGIN")
initFrame:SetScript("OnEvent", function(self)
    self:UnregisterEvent("PLAYER_LOGIN")

    if not EllesmereUI or not EllesmereUI.Widgets then return end

    local db
    C_Timer.After(0, function() db = _G._EBS_AceDB end)

    local function DB()
        if not db then db = _G._EBS_AceDB end
        return db and db.profile
    end

    local function ChatDB()
        local p = DB()
        return p and p.chat
    end

    local function RefreshChat()
        if _G._EBS_ApplyChat then _G._EBS_ApplyChat() end
    end

    ---------------------------------------------------------------------------
    --  Font dropdown values (built once, reused)
    ---------------------------------------------------------------------------
    local fontValues, fontOrder
    local function EnsureFontValues()
        if fontValues then return end
        fontValues = { ["__default"] = { text = "Default (unchanged)" } }
        fontOrder  = { "__default" }
        -- Add EUI bundled fonts
        local FONT_DIR = EllesmereUI.MEDIA_PATH and (EllesmereUI.MEDIA_PATH .. "fonts\\") or ""
        if EllesmereUI.FONT_ORDER then
            for _, name in ipairs(EllesmereUI.FONT_ORDER) do
                if name == "---" then
                    fontOrder[#fontOrder + 1] = "---"
                else
                    local path = (EllesmereUI.FONT_BLIZZARD and EllesmereUI.FONT_BLIZZARD[name])
                        or (FONT_DIR .. (EllesmereUI.FONT_FILES and EllesmereUI.FONT_FILES[name] or "Expressway.TTF"))
                    local displayName = (EllesmereUI.FONT_DISPLAY_NAMES and EllesmereUI.FONT_DISPLAY_NAMES[name]) or name
                    fontValues[name] = { text = displayName, font = path }
                    fontOrder[#fontOrder + 1] = name
                end
            end
        end
        -- Append LibSharedMedia fonts
        if EllesmereUI.AppendSharedMediaFonts then
            EllesmereUI.AppendSharedMediaFonts(fontValues, fontOrder, { keyByName = true })
        end
    end

    ---------------------------------------------------------------------------
    --  Outline values
    ---------------------------------------------------------------------------
    local outlineValues = {
        [""]              = { text = "None" },
        ["OUTLINE"]       = { text = "Thin" },
        ["THICKOUTLINE"]  = { text = "Thick" },
    }
    local outlineOrder = { "", "OUTLINE", "THICKOUTLINE" }

    ---------------------------------------------------------------------------
    --  Channel shortening values
    ---------------------------------------------------------------------------
    local shortenValues = {
        ["off"]     = { text = "Off" },
        ["short"]   = { text = "Short (1. T)" },
        ["minimal"] = { text = "Minimal (T)" },
    }
    local shortenOrder = { "off", "short", "minimal" }

    ---------------------------------------------------------------------------
    --  Timestamp values
    ---------------------------------------------------------------------------
    local tsValues = {
        ["none"]         = { text = "Off" },
        ["HH:MM"]        = { text = "14:30" },
        ["HH:MM:SS"]     = { text = "14:30:45" },
        ["HH:MM AP"]     = { text = "2:30 PM" },
        ["HH:MM:SS AP"]  = { text = "2:30:45 PM" },
    }
    local tsOrder = { "none", "HH:MM", "HH:MM:SS", "HH:MM AP", "HH:MM:SS AP" }

    ---------------------------------------------------------------------------
    --  Builder: called from BuildChatPage in EUI_Basics_Options.lua
    ---------------------------------------------------------------------------
    function EllesmereUI._BuildExtendedChatOptions(parent, yOffset)
        local W = EllesmereUI.Widgets
        local y = yOffset
        local _, h

        EnsureFontValues()

        -- ─── FONT SECTION ───
        _, h = W:SectionHeader(parent, SECTION_FONT, y);  y = y - h

        -- Font Face | Font Outline
        _, h = W:DualRow(parent, y,
            { type="dropdown", text="Font Face",
              disabled=function() local c = ChatDB(); return c and not c.enabled end,
              disabledTooltip="Module is disabled",
              values=fontValues, order=fontOrder,
              getValue=function()
                  local c = ChatDB()
                  return (c and c.fontFace) or "__default"
              end,
              setValue=function(v)
                  local c = ChatDB(); if not c then return end
                  c.fontFace = (v == "__default") and nil or v
                  RefreshChat()
              end },
            { type="dropdown", text="Font Outline",
              disabled=function() local c = ChatDB(); return c and not c.enabled end,
              disabledTooltip="Module is disabled",
              values=outlineValues, order=outlineOrder,
              getValue=function()
                  local c = ChatDB()
                  return (c and c.fontOutline) or ""
              end,
              setValue=function(v)
                  local c = ChatDB(); if not c then return end
                  c.fontOutline = v
                  RefreshChat()
              end }
        );  y = y - h

        -- Font Shadow | Message Spacing
        _, h = W:DualRow(parent, y,
            { type="toggle", text="Font Shadow",
              disabled=function() local c = ChatDB(); return c and not c.enabled end,
              disabledTooltip="Module is disabled",
              getValue=function() local c = ChatDB(); return c and c.fontShadow end,
              setValue=function(v)
                  local c = ChatDB(); if not c then return end
                  c.fontShadow = v
                  RefreshChat()
              end },
            { type="slider", text="Message Spacing", min=0, max=10, step=1,
              disabled=function() local c = ChatDB(); return c and not c.enabled end,
              disabledTooltip="Module is disabled",
              getValue=function() local c = ChatDB(); return c and c.messageSpacing or 0 end,
              setValue=function(v)
                  local c = ChatDB(); if not c then return end
                  c.messageSpacing = v
                  RefreshChat()
              end }
        );  y = y - h

        -- ─── ENHANCEMENTS SECTION ───
        _, h = W:SectionHeader(parent, SECTION_ENHANCEMENTS, y);  y = y - h

        -- Class Color Names | Clickable URLs
        _, h = W:DualRow(parent, y,
            { type="toggle", text="Class Color Names",
              disabled=function() local c = ChatDB(); return c and not c.enabled end,
              disabledTooltip="Module is disabled",
              getValue=function() local c = ChatDB(); return c and c.classColorNames end,
              setValue=function(v)
                  local c = ChatDB(); if not c then return end
                  c.classColorNames = v
              end },
            { type="toggle", text="Clickable URLs",
              disabled=function() local c = ChatDB(); return c and not c.enabled end,
              disabledTooltip="Module is disabled",
              getValue=function() local c = ChatDB(); return c and c.clickableURLs end,
              setValue=function(v)
                  local c = ChatDB(); if not c then return end
                  c.clickableURLs = v
              end }
        );  y = y - h

        -- Channel Shortening | Timestamps
        _, h = W:DualRow(parent, y,
            { type="dropdown", text="Shorten Channels",
              disabled=function() local c = ChatDB(); return c and not c.enabled end,
              disabledTooltip="Module is disabled",
              values=shortenValues, order=shortenOrder,
              getValue=function()
                  local c = ChatDB()
                  return (c and c.shortenChannels) or "off"
              end,
              setValue=function(v)
                  local c = ChatDB(); if not c then return end
                  c.shortenChannels = v
              end },
            { type="dropdown", text="Timestamps",
              disabled=function() local c = ChatDB(); return c and not c.enabled end,
              disabledTooltip="Module is disabled",
              values=tsValues, order=tsOrder,
              getValue=function()
                  local c = ChatDB()
                  return (c and c.timestamps) or "none"
              end,
              setValue=function(v)
                  local c = ChatDB(); if not c then return end
                  c.timestamps = v
                  if _G._EBS_ApplyTimestamps then _G._EBS_ApplyTimestamps() end
              end }
        );  y = y - h

        -- Message Fade | Fade Time
        _, h = W:DualRow(parent, y,
            { type="toggle", text="Message Fade",
              disabled=function() local c = ChatDB(); return c and not c.enabled end,
              disabledTooltip="Module is disabled",
              getValue=function() local c = ChatDB(); return c and c.messageFadeEnabled end,
              setValue=function(v)
                  local c = ChatDB(); if not c then return end
                  c.messageFadeEnabled = v
                  RefreshChat()
              end },
            { type="slider", text="Fade Time (seconds)", min=5, max=240, step=5,
              disabled=function()
                  local c = ChatDB()
                  return c and (not c.enabled or not c.messageFadeEnabled)
              end,
              disabledTooltip="Module is disabled",
              getValue=function() local c = ChatDB(); return c and c.messageFadeTime or 120 end,
              setValue=function(v)
                  local c = ChatDB(); if not c then return end
                  c.messageFadeTime = v
                  RefreshChat()
              end }
        );  y = y - h

        -- Copy Button | Search Button
        _, h = W:DualRow(parent, y,
            { type="toggle", text="Show Copy Button",
              disabled=function() local c = ChatDB(); return c and not c.enabled end,
              disabledTooltip="Module is disabled",
              getValue=function() local c = ChatDB(); return c and c.copyButton end,
              setValue=function(v)
                  local c = ChatDB(); if not c then return end
                  c.copyButton = v
                  if _G._EBS_UpdateCopyButtons then _G._EBS_UpdateCopyButtons() end
              end },
            { type="toggle", text="Show Search Button",
              disabled=function() local c = ChatDB(); return c and not c.enabled end,
              disabledTooltip="Module is disabled",
              getValue=function() local c = ChatDB(); return c and c.showSearchButton end,
              setValue=function(v)
                  local c = ChatDB(); if not c then return end
                  c.showSearchButton = v
                  if _G._EBS_UpdateSearchButtons then _G._EBS_UpdateSearchButtons() end
              end }
        );  y = y - h

        return math.abs(y) - math.abs(yOffset)
    end
end)
```

- [ ] **Step 2: Commit**

```bash
git add EllesmereUIBasics/EUI_Basics_Chat_Options.lua
git commit -m "feat(chat): add extended chat options page — font, enhancements, copy, search"
```

---

## Task 8: Wire Extended Options into Existing Chat Page

**Files:**
- Modify: `EllesmereUIBasics/EUI_Basics_Options.lua:182-247` (BuildChatPage)

- [ ] **Step 1: Add the extended options call at the end of BuildChatPage**

In `BuildChatPage`, before the final `return math.abs(y)` (line 246), add:

```lua
        -- Extended chat options (font, enhancements, copy, search)
        if EllesmereUI._BuildExtendedChatOptions then
            local extH = EllesmereUI._BuildExtendedChatOptions(parent, y)
            y = y - extH
        end
```

- [ ] **Step 2: Commit**

```bash
git add EllesmereUIBasics/EUI_Basics_Options.lua
git commit -m "feat(chat): wire extended options into BuildChatPage"
```

---

## Task 9: Integration Testing

**Files:** No new files — in-game testing checklist

- [ ] **Step 1: Load WoW and verify no Lua errors on login**

Open WoW, check `/console taintLog 1` output. No errors should appear.

- [ ] **Step 2: Open Basics > Chat options page**

Verify all new controls render:
- Font Face dropdown (with LSM fonts)
- Font Outline dropdown
- Font Shadow toggle
- Message Spacing slider
- Class Color Names toggle
- Clickable URLs toggle
- Shorten Channels dropdown
- Timestamps dropdown
- Message Fade toggle + Fade Time slider
- Show Copy Button toggle
- Show Search Button toggle

- [ ] **Step 3: Test font changes**

- Change font face → chat font updates live
- Change outline to Thin/Thick → visible outline on chat text
- Toggle shadow off → shadow disappears
- Revert all → original appearance restored

- [ ] **Step 4: Test message features**

- Enable Class Color Names → player names colored by class in guild/party/say chat
- Send a URL in chat → appears as clickable blue link, clicking shows copy dialog
- Set Shorten Channels to "Short" → channel headers show abbreviated names
- Set Timestamps → timestamps appear in chosen format
- Adjust Message Spacing → line spacing changes
- Adjust Fade Time → messages fade after configured seconds

- [ ] **Step 5: Test copy and search**

- Type `/copy` → copy dialog opens with chat history, text pre-selected
- Toggle Show Copy Button → small copy icon appears on chat frame
- Click Search button → search dialog opens
- Search for a word → matching messages shown
- Search for nonexistent word → "No results found"

- [ ] **Step 6: Test combat safety**

- Enter combat → no taint errors
- Toggle settings during combat → changes apply after leaving combat

- [ ] **Step 7: Final commit**

```bash
git add EllesmereUIBasics/EllesmereUIBasics.lua EllesmereUIBasics/EllesmereUIBasics_Chat.lua EllesmereUIBasics/EUI_Basics_Chat_Options.lua EllesmereUIBasics/EUI_Basics_Options.lua EllesmereUIBasics/EllesmereUIBasics.toc
git commit -m "feat(chat): complete chat enhancements — 10 features closing Chattynator gap"
```
