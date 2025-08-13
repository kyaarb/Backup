# ESPLibrary — Backup Copy

**This is NOT my script.**  
**Original Author:** [bocaj111004](https://github.com/bocaj111004)  
**Original Repository:** [ESPLibrary](https://github.com/bocaj111004/ESPLibrary)  
This is only a **backup copy** for preservation purposes.

---

## Introduction

ESPLibrary is a system that allows you to highlight (ESP) any object in the Roblox **Workspace**.  
It supports customizing color, text, transparency, font, rainbow effect, distance display, tracers, and more.

---

## How to Load

```lua
local ESPLibrary = loadstring(game:HttpGet("https://raw.githubusercontent.com/kyaarb/Backup/main/ESPLibrary/Library_Backup.lua"))()
```

---

## API Reference

```lua
ESPLibrary:AddESP({Object = Instance, Text = string, Color = Color3})
-- Adds ESP to an object.

ESPLibrary:RemoveESP(Instance)
-- Removes ESP from an object.

ESPLibrary:SetTextSize(number)
ESPLibrary:SetFillTransparency(number)
ESPLibrary:SetOutlineTransparency(number)
ESPLibrary:SetTextTransparency(number)
ESPLibrary:SetTextOutlineTransparency(number)
ESPLibrary:SetFadeTime(number)
ESPLibrary:SetFont(Font)
ESPLibrary:SetRainbow(boolean)
ESPLibrary:SetShowDistance(boolean)
ESPLibrary:SetMatchColors(boolean)
ESPLibrary:SetOutlineColor(Color3)
ESPLibrary:UpdateObjectText(Instance, string)
ESPLibrary:UpdateObjectColor(Instance, Color3)
ESPLibrary:SetTracers(boolean)
ESPLibrary:SetTracerOrigin("Bottom" | "Top" | "Center" | "Mouse")
ESPLibrary:SetTracerSize(number)
ESPLibrary:SetDistanceSizeRatio(number)
ESPLibrary:Unload()
```

---

## Example Usage

```lua
local ESPLibrary = loadstring(game:HttpGet("https://raw.githubusercontent.com/kyaarb/Backup/main/ESPLibrary/Library_Backup.lua"))() -- Backup, not the original raw
local Character = game.Players.LocalPlayer.Character

ESPLibrary:SetTextSize(22)
ESPLibrary:SetFadeTime(0.5)

ESPLibrary:AddESP({
    Object = Character,
    Text = Character.Name,
    Color = Color3.fromRGB(0,255,0)
})

task.wait(5)

ESPLibrary:UpdateObjectColor(Character, Color3.fromRGB(255,0,0))
ESPLibrary:UpdateObjectText(Character, Character.Name .. " [Removing Soon]")

task.wait(5)

ESPLibrary:RemoveESP(Character)
```

---

## Editing Through Executor

```lua
local ESPLibrary = getgenv().ESPLibrary
ESPLibrary:SetRainbow(true)
```

---
