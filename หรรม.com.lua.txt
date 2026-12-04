local Players = game:GetService("Players")
local LP = Players.LocalPlayer
local RS = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local CoreGui = game:GetService("CoreGui")
local TweenService = game:GetService("TweenService")

local OwnerName = LP.Name
local petMode = false
local rampageMode = false 
local camoMode = false 
local verityMode = false
local rainbowMode = false
local frontShapeMode = "OFF"
local orbitMode = false
local pairSkyMode = false
local wingRemoteCache = {}
local PERMANENT_PROP_LOCK = {} 
local currentCFrames = {}
local lastSentCFrames = {}
local lastNetworkUpdate = 0
local lastColorUpdate = 0
local lastValidationTime = 0
local colorIndex = 1

local engineActiveState = false 
local savedPositionsOnDisable = {}
local snapNextFrame = false 

local witherCurrentPos = Vector3.zero 
local lastLookAtPos = Vector3.zero 
local isMovingState = false 

local HEIGHT_IDLE_LOCK = 40        
local HEIGHT_WALK_LOCK = 25        
local HEIGHT_VERITY_LOCK = -2.5      
local currentRuntimeHeight = HEIGHT_VERITY_LOCK 

local CHASE_SPEED = 9999           
local BASE_ANIM_SPEED = 0.30       
local LERP_ALPHA = 1.0             
local TIMER_TARGET_ALL = 15.0       

local TARGET_AREA = 50             
local HAND_FLY_SPEED = 80          
local GRAB_COOLDOWN = 7            
local VOID_TIME = 15               
local DEEP_VOID_Y = -9e9         
local WALK_OFFSET = 0              
local MAX_HEIGHT_THRESHOLD = 15    
local STR_FRONT_OFFSET = 6.5       
local PET_OFFSET = Vector3.new(0, 0, -6.5)
local MANUAL_ROTATION = Vector3.new(-16, 180, 0) 
local AUTONOMOUS_BUFFER_RADIUS = 3.5     
local MAX_VERTICAL_SPEED = 9999           

local BREATH_SPEED = 0.12          
local BREATH_HEIGHT = 0.12         
local GLITCH_CHANCE = 0.3         
local GLITCH_MAX_ROT = 1           

local FRONT_SHAPE_DISTANCE = 7
local FRONT_SHAPE_RADIUS = 4.2
local FRONT_SHAPE_SPEED = 2.6

local SPRING_STIFFNESS = 180
local SPRING_DAMPING = 18
local springVelocity = {}
for i = 1, 15 do springVelocity[i] = CFrame.new() end

local verityTransitionAlpha = 0    
local rollingRotationAngle = 0     
local actualRollingSpeed = 0       
local dynamicAnimTime = 0
local TargetPlayer = nil       
local lastTargetSwitchTime = 0
local currentWalkWeight = 0  
local movementBlend = 0      

local lastAnchorLookFlat = nil
local swingAngularVel = 0
local swingSideVel = 0

local multiGlitchCF = {}
local nextGlitchCheckFrame = {}
for i = 1, 15 do
    multiGlitchCF[i] = CFrame.new()
    nextGlitchCheckFrame[i] = 0
end

local handGrabState = {
    [3] = { active = false, currentPos = Vector3.zero, lastTrackedCF = CFrame.new(), voidTimer = 0, isBanishActive = false }, 
    [4] = { active = false, currentPos = Vector3.zero, lastTrackedCF = CFrame.new(), voidTimer = 0, isBanishActive = false }  
}
local lastGrabAttackTime = 0

local COLORS = {
    AbyssGreen  = Color3.fromRGB(0, 120, 215),
    DarkAbyss   = Color3.fromRGB(220, 232, 248),
    Void        = Color3.fromRGB(0, 150, 255),
    Accent      = Color3.fromRGB(255, 255, 255),
    SuccessGreen= Color3.fromRGB(16, 150, 95),
    WarningRed  = Color3.fromRGB(215, 55, 65),
    CamoDefault = Color3.fromRGB(120, 110, 80),
    FleshSkin   = Color3.fromRGB(238, 186, 156),
    PinkRedTip  = Color3.fromRGB(242, 118, 138),
    WaterBlue   = Color3.fromRGB(72, 188, 255),
    WaterFoam   = Color3.fromRGB(196, 238, 255),
    SpermCream  = Color3.fromRGB(252, 249, 240),
    SpermPearl  = Color3.fromRGB(236, 232, 224)
}

local function easeOutCubic(t)
    return 1 - (1 - t)^3
end

local function easeInOutSine(t)
    return -(math.cos(math.pi * math.clamp(t, 0, 1)) - 1) * 0.5
end

local function springLerp(current, target, dt, stiffness, damping)
    local diff = target.Position - current.Position
    local force = diff * stiffness
    local alpha = math.clamp(1 - math.exp(-damping * dt), 0, 1)
    return current:Lerp(target, alpha)
end

local function GetGroundColor()
    local castOrigin = witherCurrentPos
    local castDirection = Vector3.new(0, -100, 0)
    local raycastParams = RaycastParams.new()
    raycastParams.FilterType = Enum.RaycastFilterType.Exclude
    local ignoreList = {LP.Character}
    for _, prop in pairs(PERMANENT_PROP_LOCK) do
        if prop then table.insert(ignoreList, prop) end
    end
    raycastParams.FilterDescendantsInstances = ignoreList
    local raycastResult = workspace:Raycast(castOrigin, castDirection, raycastParams)
    if raycastResult and raycastResult.Instance then
        return raycastResult.Instance.Color
    end
    return COLORS.CamoDefault
end

local function getTerrorColor(t, offset)
    if not engineActiveState then return COLORS.DarkAbyss end
    if pairSkyMode then
        local pulse = (math.sin(t * 7.5 + offset * 0.5) + 1) * 0.5
        if offset == 7 then
            return COLORS.PinkRedTip:Lerp(COLORS.FleshSkin, pulse * 0.3)
        elseif offset <= 7 then
            return COLORS.FleshSkin:Lerp(COLORS.PinkRedTip, pulse * 0.25)
        else
            return COLORS.PinkRedTip:Lerp(COLORS.FleshSkin, pulse * 0.45)
        end
    end
    if frontShapeMode == "RELEASE_SPERM" then
        if offset <= 4 then
            local pulse = (math.sin(t * 7 + offset * 0.4) + 1) * 0.5
            return COLORS.FleshSkin:Lerp(COLORS.PinkRedTip, pulse * 0.25)
        elseif offset == 5 then
            local pulse = (math.sin(t * 7 + offset * 0.4) + 1) * 0.5
            return COLORS.PinkRedTip:Lerp(COLORS.PinkRedTip, pulse * 0.35)
        end
        local streamWave = (math.sin(t * 8.5 - offset * 0.9) + 1) * 0.5
        return COLORS.SpermCream:Lerp(COLORS.SpermPearl, streamWave * 0.55)
    end
    if frontShapeMode == "SPLASH_WATER" then
        local flow = (math.sin(t * 9 - offset * 0.85) + 1) * 0.5
        return COLORS.WaterBlue:Lerp(COLORS.WaterFoam, flow * 0.65)
    end
    if frontShapeMode == "SHAFT_FRONT" or frontShapeMode == "ERECT_UP" or frontShapeMode == "DRAPE_UPDOWN" then
        local isTip = (offset >= 14)
        local pulse = (math.sin(t * 7 + offset * 0.4) + 1) * 0.5
        if isTip then
            return COLORS.PinkRedTip:Lerp(COLORS.FleshSkin, pulse * 0.35)
        end
        return COLORS.FleshSkin:Lerp(COLORS.PinkRedTip, pulse * 0.25)
    end
    if rainbowMode then
        local hue = ((t * 0.45) + (offset * 0.065)) % 1
        return Color3.fromHSV(hue, 0.95, 1)
    elseif camoMode then
        return GetGroundColor()
    elseif rampageMode then
        local cycle = (t * 2 + (offset * 0.1)) % 1
        return cycle < 0.5 and COLORS.WarningRed:Lerp(COLORS.Void, cycle * 2) or COLORS.Void:Lerp(COLORS.WarningRed, (cycle - 0.5) * 2)
    else
        local cycle = (t * 0.5 + (offset * 0.1)) % 1
        return cycle < 0.5 and COLORS.AbyssGreen:Lerp(COLORS.DarkAbyss, cycle * 2) or COLORS.DarkAbyss:Lerp(COLORS.Void, (cycle - 0.5) * 2)
    end
end

local function buildSkyPairFrameState(t, totalCount, speedFactor)
    local skyBaseY = 7.2 + math.sin(t * 1.4) * 0.12
    local cycleRate = 0.52 + (speedFactor * 0.25)
    local cyclePhase = (t * cycleRate) % 1
    local slowStrokeRaw = (cyclePhase < 0.5) and (cyclePhase * 2) or ((1 - cyclePhase) * 2)
    local enterProgress = easeInOutSine(slowStrokeRaw)

    local holeCenterX = 3.2
    local segSpacing = 0.72
    local baseStartX = -3.8 + (enterProgress * 2.55)
    local tipX = baseStartX + (4 * segSpacing)
    local penetration = math.clamp((tipX - (holeCenterX - 1.1)) / 2.2, 0, 1)
    local expandEase = easeOutCubic(penetration)

    return {
        skyBaseY = skyBaseY,
        enterProgress = enterProgress,
        holeCenterX = holeCenterX,
        segSpacing = segSpacing,
        baseStartX = baseStartX,
        ringRadius = 1.35 + (expandEase * 1.15),
        flareOut = expandEase * 0.32,
        holeCount = math.max(math.max(totalCount, 1) - 7, 1),
        swayBase = math.sin(t * 3.5) * 0.025
    }
end

local function getShapeOffset(index, totalCount, t, moveSpeed, whipForce, skyState)
    local idx = index - 1
    local count = math.max(totalCount, 1)
    local speedFactor = math.clamp((moveSpeed or 0) / 14, 0, 1.5)
    local whip = math.clamp(whipForce or 0, -2.2, 2.2)
    local thrust = math.sin(t * (7.5 + speedFactor * 6.5)) * (0.28 + speedFactor * 0.7)
    local bounce = math.abs(math.cos(t * (7.5 + speedFactor * 6.5))) * (0.1 + speedFactor * 0.2)
    local dropY = -1.35

    if pairSkyMode and skyState then
        if index <= 2 then
            local sideSign = (index == 1) and -1 or 1
            local ballX = skyState.baseStartX - 0.65 + (skyState.enterProgress * 0.18)
            local ballY = skyState.skyBaseY - 0.72 - (skyState.enterProgress * 0.12)
            local ballZ = sideSign * (0.58 + skyState.enterProgress * 0.1)
            return CFrame.new(ballX, ballY, ballZ)
        elseif index <= 7 then
            local rodIdx = index - 3
            local xPos = skyState.baseStartX + (rodIdx * skyState.segSpacing)
            return CFrame.new(xPos, skyState.skyBaseY, skyState.swayBase)
        else
            local holeIdx = index - 8
            local ang = (holeIdx / skyState.holeCount) * math.pi * 2
            local sinA = math.sin(ang)
            local cosA = math.cos(ang)
            local r = skyState.ringRadius + skyState.flareOut
            return CFrame.new(skyState.holeCenterX, skyState.skyBaseY + (sinA * r), cosA * r)
        end
    end

    if orbitMode then
        local half = math.max(math.floor(count / 2), 1)
        if index <= half then
            local slot = index - 1
            local ang = (slot / half) * math.pi * 2 + (t * 2.45)
            local radius = 5.4 + math.sin(t * 3.1 + slot * 0.6) * 0.55
            local waveY = math.sin(ang * 2 + t * 2.0) * 1.45
            local tilt = CFrame.Angles(math.rad(28), 0, math.rad(-16))
            local pos = tilt * Vector3.new(math.cos(ang) * radius, waveY, math.sin(ang) * radius)
            return CFrame.new(pos) * CFrame.Angles(0, -ang, math.rad(25))
        else
            local slot = index - half - 1
            local outerCount = math.max(count - half, 1)
            local ang = (slot / outerCount) * math.pi * 2 - (t * 1.95)
            local radius = 8.2 + math.cos(t * 2.4 + slot * 0.5) * 0.65
            local spiralY = math.cos(ang * 1.5 - t * 1.8) * 2.1
            local tilt = CFrame.Angles(math.rad(-24), 0, math.rad(18))
            local pos = tilt * Vector3.new(math.cos(ang) * radius, spiralY, math.sin(ang) * radius)
            return CFrame.new(pos) * CFrame.Angles(math.rad(-15), -ang, 0)
        end
    end

    if frontShapeMode == "SHAFT_FRONT" then
        local whipLagWave = math.sin(t * 16 - idx * 0.55) * (math.abs(whip) * 0.22)
        if index == 1 then
            return CFrame.new(-0.78 + whip * 0.12, -2.2 + dropY + bounce * 0.4, -1.55 - thrust * 0.2)
        elseif index == 2 then
            return CFrame.new(0.78 + whip * 0.12, -2.2 + dropY + bounce * 0.4, -1.55 - thrust * 0.2)
        elseif index == 3 then
            return CFrame.new(-0.46 + whip * 0.22, -1.35 + dropY + bounce * 0.35, -2.25 - thrust * 0.35)
        elseif index == 4 then
            return CFrame.new(0.46 + whip * 0.22, -1.35 + dropY + bounce * 0.35, -2.25 - thrust * 0.35)
        elseif index == count then
            local tipZ = -2.2 - (math.max(count - 4, 1) * 1.15) - thrust
            local sway = math.sin(t * (4.5 + speedFactor * 5)) * (0.14 + speedFactor * 0.22) + (whip * 1.45) + whipLagWave
            return CFrame.new(sway, -1.75 + dropY + bounce * 0.35, tipZ - 0.85) * CFrame.Angles(math.rad(-35), -whip * 0.55, sway * 0.4 - whip * 0.45)
        else
            local seg = index - 4
            local segCount = math.max(count - 5, 1)
            local ratio = seg / math.max(segCount, 1)
            local zDist = -2.3 - (seg * 1.15) - (thrust * (0.35 + ratio * 0.65))
            local sway = math.sin(t * (4.5 + speedFactor * 5) + seg * 0.45) * (0.12 + speedFactor * 0.22) * (0.4 + ratio * 0.6) + (whip * (ratio ^ 1.25) * 1.15) + (whipLagWave * ratio)
            return CFrame.new(sway, -1.75 + dropY + bounce * 0.35, zDist) * CFrame.Angles(0, -whip * ratio * 0.38, sway * 0.5 - whip * ratio * 0.32)
        end
    end

    if frontShapeMode == "ERECT_UP" then
        local goofyBob = math.sin(t * (4.2 + speedFactor * 3)) * 0.22
        local goofyWiggle = math.cos(t * 2.7) * 0.26
        local whipSnap = math.sin(t * 15 - idx * 0.5) * (math.abs(whip) * 0.24)
        if index == 1 then
            return CFrame.new(-0.82 + whip * 0.1, -2.1 + dropY + goofyBob * 0.3, -1.45)
        elseif index == 2 then
            return CFrame.new(0.82 + whip * 0.1, -2.1 + dropY + goofyBob * 0.3, -1.45)
        elseif index == 3 then
            return CFrame.new(-0.44 + whip * 0.2, -1.25 + dropY + goofyBob * 0.4, -1.95)
        elseif index == 4 then
            return CFrame.new(0.44 + whip * 0.2, -1.25 + dropY + goofyBob * 0.4, -1.95)
        elseif index == count then
            local tipY = -1.25 + dropY + ((math.max(count - 4, 1)) * 0.86) + goofyBob + 0.62 - (math.abs(whip) * 0.28)
            local derpX = math.sin(t * 3.1) * 0.34 + (whip * 1.65) + whipSnap
            local derpZ = -2.15 + math.cos(t * 2.3) * 0.22
            return CFrame.new(derpX, tipY, derpZ) * CFrame.Angles(math.rad(26), math.sin(t * 2.2) * 0.35 - whip * 0.4, math.cos(t * 2.9) * 0.35 - whip * 0.72)
        else
            local seg = index - 4
            local segCount = math.max(count - 5, 1)
            local ratio = seg / math.max(segCount, 1)
            local yRise = -1.25 + dropY + (seg * 0.86) + (goofyBob * ratio) - (math.abs(whip) * (ratio ^ 1.3) * 0.22)
            local xDrift = math.sin(t * 3.1 - ratio * 1.4) * 0.28 * ratio + (whip * (ratio ^ 1.25) * 1.25) + (whipSnap * ratio)
            local zLean = -1.95 - (ratio * 0.25)
            return CFrame.new(xDrift, yRise, zLean) * CFrame.Angles(math.rad(12), -whip * ratio * 0.3, goofyWiggle * ratio - whip * ratio * 0.55)
        end
    end

    if frontShapeMode == "DRAPE_UPDOWN" then
        local upDownWave = math.sin(t * (6.2 + speedFactor * 5.5)) * (0.55 + speedFactor * 0.45)
        if index == 1 then
            return CFrame.new(-0.78, -2.15 + dropY + upDownWave * 0.25, -1.5)
        elseif index == 2 then
            return CFrame.new(0.78, -2.15 + dropY + upDownWave * 0.25, -1.5)
        elseif index == 3 then
            return CFrame.new(-0.44, -1.35 + dropY + upDownWave * 0.3, -2.1)
        elseif index == 4 then
            return CFrame.new(0.44, -1.35 + dropY + upDownWave * 0.3, -2.1)
        else
            local seg = index - 4
            local segCount = math.max(count - 4, 1)
            local ratio = seg / segCount
            local zPos = -2.1 - (ratio * 3.8)
            local drapeDrop = (ratio ^ 1.45) * 4.4
            local lagWave = math.sin(t * (6.2 + speedFactor * 5.5) - ratio * 2.2) * (0.65 + ratio * 0.85)
            local yPos = -1.35 + dropY - drapeDrop + lagWave
            local pitchAngle = math.rad(-25 - ratio * 58) + math.cos(t * (6.2 + speedFactor * 5.5) - ratio * 2.2) * 0.22
            local sway = math.sin(t * (3.5 + speedFactor * 3) + seg * 0.35) * 0.14 * ratio
            return CFrame.new(sway, yPos, zPos) * CFrame.Angles(pitchAngle, 0, sway * 0.4)
        end
    end

    if frontShapeMode == "SPLASH_WATER" then
        if index == 1 then
            return CFrame.new(-0.76, -2.1 + dropY, -1.5)
        elseif index == 2 then
            return CFrame.new(0.76, -2.1 + dropY, -1.5)
        elseif index == 3 then
            return CFrame.new(-0.42, -1.25 + dropY, -1.95)
        elseif index == 4 then
            return CFrame.new(0.42, -1.25 + dropY, -1.95)
        else
            local streamCount = math.max(count - 4, 1)
            local streamIdx = index - 4
            local rate = 1.65 + speedFactor * 0.9
            local phase = ((t * rate) + ((streamIdx - 1) / streamCount)) % 1
            local arcZ = -2.2 - (phase * (7.5 + speedFactor * 3.5))
            local arcY = -1.25 + dropY + (phase * 1.45) - ((phase ^ 2) * 4.6)
            local spreadX = math.sin(streamIdx * 2.4 + t * 5.5) * (0.35 + phase * 1.35)
            local pitch = math.rad(28 - phase * 115)
            local roll = math.cos(streamIdx * 1.9 + t * 7) * 0.35
            return CFrame.new(spreadX, arcY, arcZ) * CFrame.Angles(pitch, 0, roll)
        end
    end

    if frontShapeMode == "RELEASE_SPERM" then
        local spurt = math.sin(t * (8.2 + speedFactor * 6.0)) * (0.22 + speedFactor * 0.42)
        if index == 1 then
            return CFrame.new(-0.78, -2.15 + dropY + bounce * 0.35, -1.5 - spurt * 0.25)
        elseif index == 2 then
            return CFrame.new(0.78, -2.15 + dropY + bounce * 0.35, -1.5 - spurt * 0.25)
        elseif index == 3 then
            return CFrame.new(-0.44, -1.32 + dropY + bounce * 0.3, -2.1 - spurt * 0.4)
        elseif index == 4 then
            return CFrame.new(0.44, -1.32 + dropY + bounce * 0.3, -2.1 - spurt * 0.4)
        elseif index == 5 then
            local tipSway = math.sin(t * (6.5 + speedFactor * 4)) * 0.16
            return CFrame.new(tipSway, -1.32 + dropY + bounce * 0.35, -2.75 - spurt * 0.55) * CFrame.Angles(math.rad(-26), 0, tipSway * 0.5)
        else
            local spermCount = math.max(count - 5, 1)
            local spermIdx = index - 5
            local burstRate = 1.95 + speedFactor * 1.05
            local phase = ((t * burstRate) + ((spermIdx - 1) / spermCount) * 0.88) % 1
            local jetDist = 3.05 + (phase * (7.2 + speedFactor * 3.4)) + (spurt * 0.55)
            local arcY = -1.28 + dropY + (phase * 1.25) - ((phase ^ 2) * 4.15)
            local spreadX = math.sin(spermIdx * 2.7 + t * 6.2) * (0.24 + phase * 1.05)
            local tailWhip = math.sin(t * 15 - spermIdx * 1.35 + phase * 6.5) * 0.36
            local pitch = math.rad(24 - phase * 102)
            return CFrame.new(spreadX, arcY, -jetDist) * CFrame.Angles(pitch, tailWhip, tailWhip * 0.65)
        end
    end

    return nil
end

local function getOff(base, target) return base:ToObjectSpace(target) end

local baseRef = CFrame.new(120.64956665039062, 47.43954086303711, -62.3380126953125, -0.9988315105438232, -0.021625487133860588, -0.04331721365451813, -0.009868338704109192, 0.966853678226471, -0.25513970851898193, 0.04739895835518837, -0.25441333651542664, -0.965937077999115)
local baseRefW1 = CFrame.new(126.49830627441406, 29.594470977783203, -92.46394348144531, -0.9998490810394287, 0.0025938472244888544, -0.017252106219530106, 0.007644623517990112, 0.9540321230888367, -0.29960694909095764, 0.015681922435760498, -0.2996933162212372, -0.9539082646369934)
local baseRefW2 = CFrame.new(126.49830627441406, 29.594470977783203, -92.46394348144531, -0.9998514652252197, 0.0025937585160136223, -0.017252152785658836, 0.0076445965096354485, 0.9540310502052307, -0.29961007833480835, 0.015681959688663483, -0.29969653487205505, -0.953910231590271)

local IdleGroup = {
    getOff(baseRef, CFrame.new(120.64956665039062, 47.43954086303711, -62.3380126953125, -0.9988315105438232, -0.021625487133860588, -0.04331721365451813, -0.009868338704109192, 0.966853678226471, -0.25513970851898193, 0.04739895835518837, -0.25441333651542664, -0.965937077999115)),
    getOff(baseRef, CFrame.new(120.68500518798828, 47.03154754638672, -61.574092864990234, 0.998996376991272, -0.012319700792431831, 0.04306390881538391, -0.000013122892596584279, 0.961350679397583, 0.27532726526260376, -0.044791460037231445, -0.27505069971084595, 0.9603856801986694)),
    getOff(baseRef, CFrame.new(126.67286682128906, 14.04328727722168, -61.09851837158203, 0.06900809705257416, -0.9681389331817627, 0.24072611331939697, 0.9976152181625366, 0.06756940484046936, -0.014233428984880447, -0.0024867714382708073, 0.24113479256629944, 0.9704886674880981)),
    getOff(baseRef, CFrame.new(113.5669937133789, 14.496644020080566, -59.124839782714844, 0.0712994933128357, 0.9913008213043213, 0.11064765602350235, -0.9941493272781372, 0.07964956760406494, -0.07295994460582733, -0.08113829046487808, -0.10479786992073059, 0.9911780953407288)),
    getOff(baseRef, CFrame.new(120.71379089355469, 44.3861198425293, -61.2296142578125, 0.98240727186203, 0, -0.18675090372562408, 0, 1, 0, 0.18675090372562408, 0, 0.9824063777923584)),
    getOff(baseRef, CFrame.new(120.046630859375, 29.903175354003906, -61.180877685546875, 0.06075763702392578, 0.11513201892375946, -0.991490364074707, 0.000028607435524463654, 0.9933252930641174, 0.11534685641527176, 0.9981545209884644, -0.007036857306957245, 0.06034940481185913)),
    getOff(baseRef, CFrame.new(120.78498077392578, 29.8851318359375, -61.23984909057617, 0.07702977955341339, -0.06877829879522324, -0.9946557879447937, -0.00002514259540475905, 0.9976166486740112, -0.06898494809865952, 0.9970309138298035, 0.0053390879184007645, 0.07684440165758133)),
    getOff(baseRef, CFrame.new(118.25951385498047, 44.634159088134766, -61.09712600708008, -0.05752766132354736, -0.19833369553089142, -0.9784463047981262, -0.06380493938922882, -0.9773316383361816, 0.20185993611812592, -0.9963029026985168, 0.07404212653636932, 0.0435698926448822)),
    getOff(baseRef, CFrame.new(123.21612548828125, 44.286563873291016, -61.45082473754883, -0.06820593774318695, 0.11992166936397552, -0.9904376864433289, -0.020711660385131836, -0.9927074909210205, -0.11876999586820602, -0.9974562525749207, 0.01241290383040905, 0.07019199430942535)),
    getOff(baseRef, CFrame.new(115.3191146850586, 30.09535026550293, -60.06383514404297, -0.8742965459823608, -0.12554612755775452, -0.46887898445129395, 0.08046010881662369, -0.9900954365730286, 0.11507555097341537, -0.47868093848228455, 0.06288398802280426, 0.8757346272468567)),
    getOff(baseRef, CFrame.new(124.9299545288086, 29.92043113708496, -61.196922302246094, 0.46473950147628784, 0.10953525453805923, -0.8786476254463196, 0.025647558271884918, -0.9935659170150757, -0.11029602587223053, -0.885076105594635, 0.028723787516355515, -0.46455949544906616)),
    getOff(baseRef, CFrame.new(121.61201477050781, 30.220687866210938, -61.414588928222656, 0.046316370368003845, 0.04518207162618637, 0.9979044795036316, 0.000010356996426708065, -0.9989765882492065, 0.045230135321617126, 0.9989268183708191, -0.002084625419229269, -0.04627080261707306)),
    getOff(baseRef, CFrame.new(119.42765808105469, 30.299821853637695, -61.33236312866211, 0.048100247979164124, -0.08080373704433441, 0.9955679774284363, -0.00011639761214610189, -0.9967212677001953, -0.08089178055524826, 0.9988400936126709, 0.0037748897448182106, -0.0479513444006443)),
    getOff(baseRef, CFrame.new(122.32905578613281, 0.4186230003833771, -60.64160919189453, -0.998123288154602, -0.005412478465586901, -0.06104670464992523, -0.0020048581063747406, 0.9984431266784668, -0.055743779987096786, 0.061253372579813004, -0.05551658570766449, -0.9965807199478149)),
    getOff(baseRef, CFrame.new(118.22999572753906, 15.556686401367188, -61.3809700012207, -0.9938544631004333, -0.07136587053537369, 0.08466947823762894, 0.07325080037117004, -0.9971297979354858, 0.019366269931197166, 0.08304401487112045, 0.025449300184845924, 0.9962209463119507))
}

local WalkGroup1 = {
    getOff(baseRefW1, CFrame.new(126.49830627441406, 29.594470977783203, -92.46394348144531, -0.9998490810394287, 0.0025938472244888544, -0.017252106219530106, 0.007644623517990112, 0.9540321230888367, -0.29960694909095764, 0.015681922435760498, -0.2996933162212372, -0.9539082646369934)),
    getOff(baseRefW1, CFrame.new(126.49246215820312, 29.275135040283203, -91.71905517578125, -0.022311288863420486, 0.017802033573389053, 0.9995925426483154, -0.3070925176143646, 0.9513811469078064, -0.023798085749149323, -0.9514171481132507, -0.30749836564064026, -0.01576201245188713)),
    getOff(baseRefW1, CFrame.new(131.03775024414062, 2.031785726547241, -103.8714828491211, -0.9985194206237793, -0.042536213994026184, -0.034046731889247894, -0.02315164916217327, -0.23442454636096954, 0.9718611240386963, -0.0493205189704895, 0.9712064862251282, 0.23308655619621277)),
    getOff(baseRefW1, CFrame.new(119.06922912597656, 0.18550749123096466, -86.95842742919922, 0.09176713228225708, 0.6149283051490784, -0.783225953578949, -0.9936701655387878, 0.0053681377321481705, -0.11220884323120117, -0.0647953450679779, 0.7885667681694031, 0.6115278005599976)),
    getOff(baseRefW1, CFrame.new(126.38916015625, 27.61347007751465, -90.03245544433594, 0.9956316351890564, 0.05551417917013168, -0.07507216185331345, 0.007379494607448578, 0.7547398805618286, 0.6559826731681824, 0.09307663142681122, -0.6536710858345032, 0.7510332465171814)),
    getOff(baseRefW1, CFrame.new(125.73442077636719, 22.751529693603516, -76.30439758300781, -0.9916914105415344, 0.10410591959953308, 0.07555291056632996, -0.036597251892089844, 0.3347315490245819, -0.9416024088859558, -0.12331625074148178, -0.9365449547767639, -0.3281416594982147)),
    getOff(baseRefW1, CFrame.new(125.51589965820312, 22.73541259765625, -76.28203582763672, -0.99981689453125, -0.012845861725509167, 0.014273214153945446, -0.017732663080096245, 0.3324262797832489, -0.9429624676704407, 0.00736838446045599, -0.9430423378944397, -0.33259326219558716)),
    getOff(baseRefW1, CFrame.new(124.04273986816406, 28.202518463134766, -90.11971282958984, 0.9430281519889832, -0.32027125358581543, -0.09013251960277557, -0.33133769035339355, -0.8794008493423462, -0.34186235070228577, 0.030226171016693115, 0.3522501289844513, -0.935416579246521)),
    getOff(baseRefW1, CFrame.new(128.30386352539062, 28.102333068847656, -89.46344757080078, 0.9608992338180542, 0.208899587392807, -0.1817515790462494, 0.25180667638778687, -0.932266116142273, 0.25975263118743896, -0.11517826467752457, -0.29536134004592896, -0.9484161138534546)),
    getOff(baseRefW1, CFrame.new(119.2117919921875, 15.249920845031738, -84.94314575195312, 0.9943095445632935, 0.017796030268073082, -0.10503261536359787, 0.028687644749879837, -0.994256854057312, 0.10311679542064667, -0.10259410738945007, -0.10554315149784088, -0.9891075491905212)),
    getOff(baseRefW1, CFrame.new(131.2987060546875, 14.502906799316406, -93.74832153320312, 0.9973878860473633, -0.027913875877857208, -0.06662031263113022, 0.020270831882953644, -0.7770786881446838, 0.629075825214386, -0.06932926923036575, -0.6287821531295776, -0.7744839191436768)),
    getOff(baseRefW1, CFrame.new(127.072998046875, 23.333717346191406, -76.7569351196289, 0.9817987680435181, 0.18005992472171783, 0.060408201068639755, 0.18935826420783997, -0.952558159828186, -0.23829339444637299, 0.01463509351015091, 0.24539482593536377, -0.9693166017532349)),
    getOff(baseRefW1, CFrame.new(124.34113311767578, 23.690364837646484, -76.7562255859375, 0.9857381582260132, -0.08913993835449219, 0.14273914694786072, -0.1324753761291504, -0.9341053366661072, 0.33151546120643616, 0.10378171503543854, -0.34569698572158813, -0.9325920939445496)),
    getOff(baseRefW1, CFrame.new(128.67425537109375, -1.330122470855713, -63.095497131347656, 0.995278537273407, 0.07170845568180084, -0.0654103010892868, -0.00692090904340148, 0.724632978439331, 0.6890980005264282, 0.09681262075901031, -0.6853917837142944, 0.7217090129852295)),
    getOff(baseRefW1, CFrame.new(122.96495819091797, 9.598209381103516, -82.35009002685547, 0.997429370880127, -0.052172236144542694, -0.0491195023059845, -0.07160086929798126, -0.6986374855041504, -0.7118854522705078, 0.0028239600360393524, 0.7135725021362305, -0.700575053691864))
}

local WalkGroup2 = {
    getOff(baseRefW2, CFrame.new(126.49830627441406, 29.594470977783203, -92.46394348144531, -0.9998514652252197, 0.0025937585160136223, -0.017252152785658836, 0.0076445965096354485, 0.9540310502052307, -0.29961007833480835, 0.015681959688663483, -0.29969653487205505, -0.953910231590271)),
    getOff(baseRefW2, CFrame.new(126.53009033203125, 29.275135040283203, -91.70267486572266, -0.022311203181743622, 0.017802052199840546, 0.9995925426483154, -0.30709248781204224, 0.9513811087303161, -0.02379809319972992, -0.951417088508606, -0.30749833583831787, -0.015762098133563995)),
    getOff(baseRefW2, CFrame.new(132.22059631347656, 1.995898962020874, -90.79121398925781, -0.9985146522521973, -0.042534489184617996, -0.034049078822135925, -0.023148924112319946, -0.23452624678611755, 0.9718342423439026, -0.0493217371404171, 0.9711807370185852, 0.2331928014755249)),
    getOff(baseRefW2, CFrame.new(119.32237243652344, 1.8937989473342896, -103.31941986083984, 0.11586364358663559, 0.10886246711015701, -0.987281322479248, -0.9897393584251404, -0.07102220505475998, -0.1239846795797348, -0.08361426740884781, 0.9915185570716858, 0.09951663762331009)),
    getOff(baseRefW2, CFrame.new(126.38916015625, 27.61347007751465, -90.03245544433594, 0.9956316351890564, 0.055514223873615265, -0.07507220655679703, 0.007379494607448578, 0.7547398805618286, 0.6559826731681824, 0.09307654201984406, -0.6536710858345032, 0.7510332465171814)),
    getOff(baseRefW2, CFrame.new(125.73442077636719, 22.751529693603516, -76.30439758300781, -0.9916908740997314, 0.10410591959953308, 0.07555291056632996, -0.036597251892089844, 0.3347312808036804, -0.9416024088859558, -0.12331618368625641, -0.9365449547767639, -0.3281419277191162)),
    getOff(baseRefW2, CFrame.new(125.51589965820312, 22.73541259765625, -76.28203582763672, -0.9998155832290649, -0.01284581795334816, 0.014273129403591156, -0.017732571810483932, 0.3324250876903534, -0.9429630041122437, 0.0073683844947947025, -0.9430422186851501, -0.33259156346321106)),
    getOff(baseRefW2, CFrame.new(124.04273986816406, 28.202518463134766, -90.11971282958984, 0.9430636763572693, -0.3022449314594269, 0.13885022699832916, -0.3312376141548157, -0.8913412094116211, 0.3095170557498932, 0.030226171016693115, -0.3378865718841553, -0.9407062530517578)),
    getOff(baseRefW2, CFrame.new(128.30386352539062, 28.102333068847656, -89.46344757080078, 0.9609078168869019, 0.2764838933944702, 0.014569987542927265, 0.25177404284477234, -0.8507171869277954, -0.4613998234272003, -0.11517467349767685, 0.44703131914138794, -0.8870722651481628)),
    getOff(baseRefW2, CFrame.new(119.67819213867188, 15.331889152526855, -94.51163482666016, 0.9943045973777771, -0.03331932798027992, -0.1012267917394638, 0.028701134026050568, -0.831045925617218, 0.5554617643356323, -0.10263171046972275, -0.5552045702934265, -0.8253591060638428)),
    getOff(baseRefW2, CFrame.new(132.52810668945312, 15.628028869628906, -82.0294418334961, 0.9973894953727722, -0.021877866238355637, -0.0688156932592392, 0.020227424800395966, -0.8301950693130493, 0.5571044087409973, -0.06931855529546738, -0.557045042514801, -0.8275853395462036)),
    getOff(baseRefW2, CFrame.new(127.072998046875, 23.333717346191406, -76.7569351196289, 0.9818053841590881, 0.18467366695404053, -0.04420299455523491, 0.18932312726974487, -0.9340088367462158, 0.3029642403125763, 0.014663513749837875, -0.3058205544948578, -0.9519778490066528)),
    getOff(baseRefW2, CFrame.new(124.34113311767578, 23.690364837646484, -76.7562255859375, 0.9857377409934998, -0.15272948145866394, 0.07067477703094482, -0.13246934115886688, -0.9632024765014648, -0.23387481272220612, 0.10379339009523392, 0.22117699682712555, -0.9696969985961914)),
    getOff(baseRefW2, CFrame.new(128.68243408203125, -1.3301281929016113, -70.8410873413086, 0.995278537273407, 0.07170845568180084, -0.0654103010892868, -0.00692090904340148, 0.7246330380439758, 0.689098060131073, 0.09681262820959091, -0.6853918433189392, 0.7217090129852295)),
    getOff(baseRefW2, CFrame.new(122.27103424072266, 9.802433013916016, -74.06238555908203, 0.997429370880127, -0.05217228829860687, -0.0491195023059845, -0.07160086929798126, -0.6986383199691772, -0.7118854522705078, 0.002823973074555397, 0.7135725021362305, -0.7005746364593506))
}

local propBlockSelected = false
local propPlaceCounter = 0

local function preparePropMakerAndBlock1()
    pcall(function()
        local char = LP.Character
        local backpack = LP:FindFirstChildOfClass("Backpack")
        local tool = (char and char:FindFirstChild("PropMaker")) or (backpack and backpack:FindFirstChild("PropMaker"))

        if not tool then
            local ok, err = pcall(function()
                game:GetService("ReplicatedStorage").RE["1Too1l"]:InvokeServer(table.unpack({
                    [1] = "PickingTools",
                    [2] = "PropMaker",
                    n = 2
                }, 1, 2))
            end)
            if ok then
                task.wait(0.12)
                char = LP.Character
                backpack = LP:FindFirstChildOfClass("Backpack")
                tool = (char and char:FindFirstChild("PropMaker")) or (backpack and backpack:FindFirstChild("PropMaker"))
            end
        end

        if tool and char then
            local hum = char:FindFirstChildOfClass("Humanoid")
            if hum and tool.Parent ~= char then
                hum:EquipTool(tool)
                task.wait(0.08)
            end
        end

        if not propBlockSelected then
            game:GetService("ReplicatedStorage").RE["1Clea1rTool1s"]:FireServer(table.unpack({
                [1] = "RequestingPropName",
                [2] = "Block1",
                [3] = "Building",
                [4] = "Home",
                n = 4
            }, 1, 4))
            propBlockSelected = true
            task.wait(0.08)
        end
    end)
end

local function getSelfPlacePosition(slotIndex)
    local char = LP.Character
    local root = char and (char:FindFirstChild("HumanoidRootPart") or char:FindFirstChild("Torso") or char:FindFirstChild("Head"))
    if root then
        local idx = ((slotIndex or propPlaceCounter) - 1) % 15
        local angle = (idx / 15) * math.pi * 2
        local radius = 2.2 + ((idx % 3) * 0.85)
        local offsetX = math.cos(angle) * radius
        local offsetZ = math.sin(angle) * radius
        local candidatePos = root.Position + Vector3.new(offsetX, -2.6, offsetZ)
        local rayParams = RaycastParams.new()
        rayParams.FilterType = Enum.RaycastFilterType.Exclude
        rayParams.FilterDescendantsInstances = {char}
        local hit = workspace:Raycast(root.Position + Vector3.new(offsetX, 1.5, offsetZ), Vector3.new(0, -12, 0), rayParams)
        if hit then
            return Vector3.new(candidatePos.X, hit.Position.Y + 0.35, candidatePos.Z)
        end
        return candidatePos
    end
    return Vector3.new(-38.71359634399414, 0.40000009536743164, -29.438262939453125)
end

local function firePropMakeOnce(slotIndex)
    pcall(function()
        propPlaceCounter = propPlaceCounter + 1
        local propMaker = workspace:FindFirstChild(OwnerName)
            and workspace[OwnerName]:FindFirstChild("PropMaker")
            and workspace[OwnerName].PropMaker:FindFirstChild("Tool_PropMake")
        if not propMaker then
            propMaker = workspace:FindFirstChild("ffsww_1007")
                and workspace.ffsww_1007:FindFirstChild("PropMaker")
                and workspace.ffsww_1007.PropMaker:FindFirstChild("Tool_PropMake")
        end
        local sidewalk = workspace:FindFirstChild("Model") and workspace.Model:FindFirstChild("Sidewalk")
        if propMaker then
            local targetPos = getSelfPlacePosition(slotIndex or propPlaceCounter)
            propMaker:FireServer(table.unpack({
                [1] = sidewalk,
                [2] = targetPos,
                n = 2
            }, 1, 2))
        end
    end)
end

local function placePropsBatch15()
    task.spawn(function()
        preparePropMakerAndBlock1()
        for i = 1, 15 do
            firePropMakeOnce(i)
            task.wait(0.05)
        end
    end)
end

local autoRefillRunning = false
local function startAutoPropRefill15()
    if autoRefillRunning then return end
    autoRefillRunning = true
    task.spawn(function()
        while true do
            local trafficCones = workspace:FindFirstChild("WorkspaceCom") and workspace.WorkspaceCom:FindFirstChild("001_TrafficCones")
            local targetName = (OwnerName == "terasiremik") and "Propterasiremik" or ("Prop" .. OwnerName)
            local countNow = 0
            if trafficCones then
                for _, v in ipairs(trafficCones:GetChildren()) do
                    if v.Name == targetName then
                        countNow = countNow + 1
                    end
                end
            end
            if countNow < 15 then
                local needed = 15 - countNow
                for idx = 1, needed do
                    firePropMakeOnce(countNow + idx)
                    task.wait(0.05)
                end
            end
            task.wait(0.35)
        end
    end)
end

startAutoPropRefill15()

local function ValidateAndLockProps()
    local trafficCones = workspace:FindFirstChild("WorkspaceCom") and workspace.WorkspaceCom:FindFirstChild("001_TrafficCones")
    if not trafficCones then return false end
    local targetName = (OwnerName == "terasiremik") and "Propterasiremik" or ("Prop" .. OwnerName)
    local rawProps = {}
    for _, v in ipairs(trafficCones:GetChildren()) do 
        if v.Name == targetName then table.insert(rawProps, v) end
    end
    local changed = false
    for id, storedProp in pairs(PERMANENT_PROP_LOCK) do
        if not storedProp or not storedProp.Parent then 
            PERMANENT_PROP_LOCK[id] = nil
            currentCFrames[id] = nil
            lastSentCFrames[id] = nil
            changed = true
        end
    end
    for _, prop in ipairs(rawProps) do
        local alreadyRegistered = false
        for id, storedProp in pairs(PERMANENT_PROP_LOCK) do
            if storedProp == prop then alreadyRegistered = true break end
        end
        if not alreadyRegistered then
            for id = 1, #IdleGroup do
                if not PERMANENT_PROP_LOCK[id] then
                    PERMANENT_PROP_LOCK[id] = prop
                    currentCFrames[id] = nil
                    lastSentCFrames[id] = nil
                    changed = true
                    break
                end
            end
        end
    end
    if changed then
        wingRemoteCache = {}
        for id = 1, #IdleGroup do
            if PERMANENT_PROP_LOCK[id] and PERMANENT_PROP_LOCK[id].Parent then
                wingRemoteCache[id] = PERMANENT_PROP_LOCK[id]
            end
        end
    end
    return true
end

local sg = Instance.new("ScreenGui", CoreGui)
sg.Name = "Win_Hub_Aero"
sg.ResetOnSpawn = false

local main = Instance.new("Frame", sg)
main.Size = UDim2.new(0, 382, 0, 316)
main.Position = UDim2.new(0.5, -191, 0.5, -158)
main.BackgroundColor3 = Color3.fromRGB(154, 198, 242)
main.BackgroundTransparency = 0.08
main.BorderSizePixel = 0
main.ClipsDescendants = true

Instance.new("UICorner", main).CornerRadius = UDim.new(0, 7)
local outerStroke = Instance.new("UIStroke", main)
outerStroke.Color = Color3.fromRGB(255, 255, 255)
outerStroke.Thickness = 1.6
outerStroke.Transparency = 0.2

local aeroGrad = Instance.new("UIGradient", main)
aeroGrad.Color = ColorSequence.new{
    ColorSequenceKeypoint.new(0, Color3.fromRGB(224, 242, 255)),
    ColorSequenceKeypoint.new(0.38, Color3.fromRGB(142, 192, 238)),
    ColorSequenceKeypoint.new(0.42, Color3.fromRGB(114, 174, 230)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(186, 222, 250))
}
aeroGrad.Rotation = 90

local titleBar = Instance.new("Frame", main)
titleBar.Size = UDim2.new(1, -12, 0, 26)
titleBar.Position = UDim2.new(0, 6, 0, 3)
titleBar.BackgroundTransparency = 1

local titleLabel = Instance.new("TextLabel", titleBar)
titleLabel.Size = UDim2.new(1, -90, 1, 0)
titleLabel.Position = UDim2.new(0, 4, 0, 0)
titleLabel.BackgroundTransparency = 1
titleLabel.Text = "Win Hub"
titleLabel.TextColor3 = Color3.fromRGB(12, 30, 58)
titleLabel.Font = Enum.Font.GothamBold
titleLabel.TextSize = 11.5
titleLabel.TextXAlignment = Enum.TextXAlignment.Left

local minBtn = Instance.new("TextButton", titleBar)
minBtn.Size = UDim2.new(0, 28, 0, 18)
minBtn.Position = UDim2.new(1, -60, 0.5, -9)
minBtn.BackgroundColor3 = Color3.fromRGB(232, 245, 255)
minBtn.Text = "_"
minBtn.TextColor3 = Color3.fromRGB(16, 38, 70)
minBtn.Font = Enum.Font.GothamBold
minBtn.TextSize = 11
Instance.new("UICorner", minBtn).CornerRadius = UDim.new(0, 2)
local minStroke = Instance.new("UIStroke", minBtn)
minStroke.Color = Color3.fromRGB(255, 255, 255)
minStroke.Thickness = 1

local closeBtn = Instance.new("TextButton", titleBar)
closeBtn.Size = UDim2.new(0, 34, 0, 18)
closeBtn.Position = UDim2.new(1, -30, 0.5, -9)
closeBtn.BackgroundColor3 = Color3.fromRGB(212, 68, 52)
closeBtn.Text = "X"
closeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
closeBtn.Font = Enum.Font.GothamBold
closeBtn.TextSize = 11
Instance.new("UICorner", closeBtn).CornerRadius = UDim.new(0, 2)
local closeStroke = Instance.new("UIStroke", closeBtn)
closeStroke.Color = Color3.fromRGB(255, 220, 212)
closeStroke.Thickness = 1

local innerWindow = Instance.new("Frame", main)
innerWindow.Size = UDim2.new(1, -14, 1, -35)
innerWindow.Position = UDim2.new(0, 7, 0, 28)
innerWindow.BackgroundColor3 = Color3.fromRGB(249, 252, 255)
innerWindow.BorderSizePixel = 0
Instance.new("UICorner", innerWindow).CornerRadius = UDim.new(0, 3)
local innerStroke = Instance.new("UIStroke", innerWindow)
innerStroke.Color = Color3.fromRGB(102, 142, 190)
innerStroke.Thickness = 1

local sideNav = Instance.new("Frame", innerWindow)
sideNav.Size = UDim2.new(0, 114, 1, 0)
sideNav.Position = UDim2.new(0, 0, 0, 0)
sideNav.BackgroundColor3 = Color3.fromRGB(232, 242, 253)
sideNav.BorderSizePixel = 0

local navDivider = Instance.new("Frame", innerWindow)
navDivider.Size = UDim2.new(0, 1, 1, 0)
navDivider.Position = UDim2.new(0, 114, 0, 0)
navDivider.BackgroundColor3 = Color3.fromRGB(182, 206, 234)
navDivider.BorderSizePixel = 0

local profileBox = Instance.new("Frame", sideNav)
profileBox.Size = UDim2.new(1, -10, 0, 42)
profileBox.Position = UDim2.new(0, 5, 1, -47)
profileBox.BackgroundColor3 = Color3.fromRGB(246, 250, 255)
profileBox.BorderSizePixel = 0
Instance.new("UICorner", profileBox).CornerRadius = UDim.new(0, 4)
local profStroke = Instance.new("UIStroke", profileBox)
profStroke.Color = Color3.fromRGB(132, 170, 216)
profStroke.Thickness = 1

local avatarImg = Instance.new("ImageLabel", profileBox)
avatarImg.Size = UDim2.new(0, 30, 0, 30)
avatarImg.Position = UDim2.new(0, 5, 0.5, -15)
avatarImg.BackgroundColor3 = Color3.fromRGB(214, 232, 252)
avatarImg.BorderSizePixel = 0
Instance.new("UICorner", avatarImg).CornerRadius = UDim.new(0, 4)
local avStroke = Instance.new("UIStroke", avatarImg)
avStroke.Color = Color3.fromRGB(115, 156, 206)
avStroke.Thickness = 1

task.spawn(function()
    local ok, content = pcall(function()
        return Players:GetUserThumbnailAsync(LP.UserId, Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size100x100)
    end)
    if ok and content then
        avatarImg.Image = content
    end
end)

local profDisplayName = Instance.new("TextLabel", profileBox)
profDisplayName.Size = UDim2.new(1, -42, 0, 15)
profDisplayName.Position = UDim2.new(0, 39, 0, 5)
profDisplayName.BackgroundTransparency = 1
profDisplayName.Text = LP.DisplayName
profDisplayName.TextColor3 = Color3.fromRGB(16, 38, 70)
profDisplayName.Font = Enum.Font.GothamBold
profDisplayName.TextSize = 10.5
profDisplayName.TextXAlignment = Enum.TextXAlignment.Left
profDisplayName.TextTruncate = Enum.TextTruncate.AtEnd

local profUserName = Instance.new("TextLabel", profileBox)
profUserName.Size = UDim2.new(1, -42, 0, 13)
profUserName.Position = UDim2.new(0, 39, 0, 21)
profUserName.BackgroundTransparency = 1
profUserName.Text = "@" .. LP.Name
profUserName.TextColor3 = Color3.fromRGB(78, 106, 144)
profUserName.Font = Enum.Font.Gotham
profUserName.TextSize = 9
profUserName.TextXAlignment = Enum.TextXAlignment.Left
profUserName.TextTruncate = Enum.TextTruncate.AtEnd

local contentArea = Instance.new("Frame", innerWindow)
contentArea.Size = UDim2.new(1, -115, 1, 0)
contentArea.Position = UDim2.new(0, 115, 0, 0)
contentArea.BackgroundTransparency = 1

local statusFrame = Instance.new("Frame", contentArea)
statusFrame.Size = UDim2.new(1, -16, 0, 23)
statusFrame.Position = UDim2.new(0, 8, 0, 7)
statusFrame.BackgroundColor3 = Color3.fromRGB(238, 246, 255)
statusFrame.BorderSizePixel = 0
Instance.new("UICorner", statusFrame).CornerRadius = UDim.new(0, 3)
local sfStroke = Instance.new("UIStroke", statusFrame)
sfStroke.Color = Color3.fromRGB(146, 182, 224)
sfStroke.Thickness = 1

local statusLabel = Instance.new("TextLabel", statusFrame)
statusLabel.Size = UDim2.new(1, -12, 1, 0)
statusLabel.Position = UDim2.new(0, 8, 0, 0)
statusLabel.BackgroundTransparency = 1
statusLabel.Text = "พร้อมใช้งาน"
statusLabel.TextColor3 = Color3.fromRGB(18, 72, 148)
statusLabel.Font = Enum.Font.GothamBold
statusLabel.TextSize = 10.5
statusLabel.TextXAlignment = Enum.TextXAlignment.Left

local creditBar = Instance.new("Frame", contentArea)
creditBar.Size = UDim2.new(1, -16, 0, 20)
creditBar.Position = UDim2.new(0, 8, 1, -25)
creditBar.BackgroundColor3 = Color3.fromRGB(235, 244, 254)
creditBar.BorderSizePixel = 0
Instance.new("UICorner", creditBar).CornerRadius = UDim.new(0, 3)
local crStroke = Instance.new("UIStroke", creditBar)
crStroke.Color = Color3.fromRGB(168, 198, 232)
crStroke.Thickness = 1

local creditLabel = Instance.new("TextLabel", creditBar)
creditLabel.Size = UDim2.new(1, -12, 1, 0)
creditLabel.Position = UDim2.new(0, 8, 0, 0)
creditLabel.BackgroundTransparency = 1
creditLabel.Text = "เครดิต  Winr5r"
creditLabel.TextColor3 = Color3.fromRGB(24, 62, 114)
creditLabel.Font = Enum.Font.GothamBold
creditLabel.TextSize = 10
creditLabel.TextXAlignment = Enum.TextXAlignment.Left

local tabMainPage = Instance.new("Frame", contentArea)
tabMainPage.Size = UDim2.new(1, 0, 1, -60)
tabMainPage.Position = UDim2.new(0, 0, 0, 33)
tabMainPage.BackgroundTransparency = 1
tabMainPage.Visible = true

local tabShapePage = Instance.new("Frame", contentArea)
tabShapePage.Size = UDim2.new(1, 0, 1, -60)
tabShapePage.Position = UDim2.new(0, 0, 0, 33)
tabShapePage.BackgroundTransparency = 1
tabShapePage.Visible = false

local tabTargetPage = Instance.new("Frame", contentArea)
tabTargetPage.Size = UDim2.new(1, 0, 1, -60)
tabTargetPage.Position = UDim2.new(0, 0, 0, 33)
tabTargetPage.BackgroundTransparency = 1
tabTargetPage.Visible = false

local function createTabButton(text, posY)
    local tBtn = Instance.new("TextButton", sideNav)
    tBtn.Size = UDim2.new(1, -12, 0, 28)
    tBtn.Position = UDim2.new(0, 6, 0, posY)
    tBtn.BackgroundColor3 = Color3.fromRGB(232, 242, 253)
    tBtn.BorderSizePixel = 0
    tBtn.Text = text
    tBtn.TextColor3 = Color3.fromRGB(32, 58, 92)
    tBtn.Font = Enum.Font.GothamBold
    tBtn.TextSize = 11
    tBtn.AutoButtonColor = false
    Instance.new("UICorner", tBtn).CornerRadius = UDim.new(0, 3)
    return tBtn
end

local tabBtn1 = createTabButton("หลัก", 8)
local tabBtn2 = createTabButton("รูปทรง", 41)
local tabBtn3 = createTabButton("เลื่อนเลือกเป้า", 74)

local function switchTab(tabIndex)
    tabMainPage.Visible = (tabIndex == 1)
    tabShapePage.Visible = (tabIndex == 2)
    tabTargetPage.Visible = (tabIndex == 3)

    local tabs = {tabBtn1, tabBtn2, tabBtn3}
    for idx, b in ipairs(tabs) do
        local active = (idx == tabIndex)
        b.BackgroundColor3 = active and Color3.fromRGB(174, 214, 252) or Color3.fromRGB(232, 242, 253)
        b.TextColor3 = active and Color3.fromRGB(10, 42, 92) or Color3.fromRGB(32, 58, 92)
    end
end

tabBtn1.MouseButton1Click:Connect(function() switchTab(1) end)
tabBtn2.MouseButton1Click:Connect(function() switchTab(2) end)
tabBtn3.MouseButton1Click:Connect(function() switchTab(3) end)
switchTab(1)

local function createWin7Button(parent, text, posY, height)
    local btn = Instance.new("TextButton", parent)
    btn.Size = UDim2.new(1, -16, 0, height or 30)
    btn.Position = UDim2.new(0, 8, 0, posY)
    btn.BackgroundColor3 = Color3.fromRGB(236, 245, 255)
    btn.BorderSizePixel = 0
    btn.Text = text
    btn.TextColor3 = Color3.fromRGB(20, 42, 74)
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 10.5
    btn.AutoButtonColor = false

    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 3)

    local stroke = Instance.new("UIStroke", btn)
    stroke.Color = Color3.fromRGB(125, 166, 214)
    stroke.Thickness = 1
    stroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border

    local grad = Instance.new("UIGradient", btn)
    grad.Color = ColorSequence.new{
        ColorSequenceKeypoint.new(0, Color3.fromRGB(255, 255, 255)),
        ColorSequenceKeypoint.new(0.52, Color3.fromRGB(228, 240, 254)),
        ColorSequenceKeypoint.new(0.54, Color3.fromRGB(206, 226, 248)),
        ColorSequenceKeypoint.new(1, Color3.fromRGB(232, 243, 255))
    }
    grad.Rotation = 90

    btn.MouseEnter:Connect(function()
        TweenService:Create(stroke, TweenInfo.new(0.12, Enum.EasingStyle.Quad), {
            Color = Color3.fromRGB(45, 138, 232)
        }):Play()
    end)
    btn.MouseLeave:Connect(function()
        TweenService:Create(stroke, TweenInfo.new(0.12, Enum.EasingStyle.Quad), {
            Color = Color3.fromRGB(125, 166, 214)
        }):Play()
    end)

    return btn, stroke
end

local SummonBtn, SummonStroke     = createWin7Button(tabMainPage, "เรียก Win Hub", 2, 23)
local RainbowBtn, RainbowStroke   = createWin7Button(tabMainPage, "สีเรนโบว์: ปิด", 27, 23)
local ResetTargetBtn, ResetStroke = createWin7Button(tabMainPage, "กลับไปอยู่กับตัวเรา", 52, 23)
local Place15Btn, Place15Stroke   = createWin7Button(tabMainPage, "วางบล็อค 15 อัน", 77, 22)
local PlaceOneBtn, PlaceOneStroke = createWin7Button(tabMainPage, "วางบล็อค 1 อัน", 101, 22)

local FrontShapeBtn, FrontShapeStroke = createWin7Button(tabShapePage, "โดขึ้น ปกติ: ปิด", 1, 18)
local ErectUpBtn, ErectUpStroke       = createWin7Button(tabShapePage, "โดชี้ขึ้น: ปิด", 20, 18)
local DrapeBtn, DrapeStroke           = createWin7Button(tabShapePage, "พาดลงขึ้นลง: ปิด", 39, 18)
local SplashBtn, SplashStroke         = createWin7Button(tabShapePage, "ปล่อยน้ำ: ปิด", 58, 18)
local SpermBtn, SpermStroke           = createWin7Button(tabShapePage, "หรรมปล่อยอสุจิ: ปิด", 77, 18)
local OrbitBtn, OrbitStroke             = createWin7Button(tabShapePage, "รอบตัว: ปิด", 96, 18)
local PairSkyBtn, PairSkyStroke       = createWin7Button(tabShapePage, "แท่งกันบนฟ้า: ปิด", 115, 18)

local targetScroll = Instance.new("ScrollingFrame", tabTargetPage)
targetScroll.Size = UDim2.new(1, -16, 0, 96)
targetScroll.Position = UDim2.new(0, 8, 0, 4)
targetScroll.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
targetScroll.BorderSizePixel = 0
targetScroll.ScrollBarThickness = 5
targetScroll.CanvasSize = UDim2.new(0, 0, 0, 0)
targetScroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
Instance.new("UICorner", targetScroll).CornerRadius = UDim.new(0, 3)
local scrollStroke = Instance.new("UIStroke", targetScroll)
scrollStroke.Color = Color3.fromRGB(125, 166, 214)
scrollStroke.Thickness = 1

local listLayout = Instance.new("UIListLayout", targetScroll)
listLayout.Padding = UDim.new(0, 3)
listLayout.SortOrder = Enum.SortOrder.LayoutOrder

local listPad = Instance.new("UIPadding", targetScroll)
listPad.PaddingTop = UDim.new(0, 4)
listPad.PaddingBottom = UDim.new(0, 4)
listPad.PaddingLeft = UDim.new(0, 4)
listPad.PaddingRight = UDim.new(0, 4)

local TargetBackBtn, _ = createWin7Button(tabTargetPage, "กลับไปอยู่กับตัวเรา", 105, 24)

local dragging, dragStart, startPos
titleBar.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPos = main.Position
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then dragging = false end
        end)
    end
end)
UIS.InputChanged:Connect(function(input)
    if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
        local delta = input.Position - dragStart
        main.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
    end
end)

local minimized = false
minBtn.MouseButton1Click:Connect(function()
    minimized = not minimized
    main.Size = minimized and UDim2.new(0, 240, 0, 32) or UDim2.new(0, 382, 0, 316)
    innerWindow.Visible = not minimized
end)

closeBtn.MouseButton1Click:Connect(function()
    sg:Destroy()
end)

local function setStatus(text, color)
    if statusLabel.Text == text then return end
    statusLabel.Text = text
    statusLabel.TextColor3 = color or Color3.fromRGB(18, 72, 148)
    TweenService:Create(statusFrame, TweenInfo.new(0.1, Enum.EasingStyle.Quad), {
        BackgroundColor3 = Color3.fromRGB(214, 234, 255)
    }):Play()
    task.delay(0.1, function()
        TweenService:Create(statusFrame, TweenInfo.new(0.2, Enum.EasingStyle.Quad), {
            BackgroundColor3 = Color3.fromRGB(238, 246, 255)
        }):Play()
    end)
end

local function setButtonActive(btn, stroke, text, isActive)
    btn.Text = text
    if isActive then
        TweenService:Create(btn, TweenInfo.new(0.18, Enum.EasingStyle.Quad), {
            BackgroundColor3 = Color3.fromRGB(168, 212, 255)
        }):Play()
        TweenService:Create(stroke, TweenInfo.new(0.18, Enum.EasingStyle.Quad), {
            Color = Color3.fromRGB(24, 115, 215)
        }):Play()
        btn.TextColor3 = Color3.fromRGB(12, 46, 98)
    else
        TweenService:Create(btn, TweenInfo.new(0.18, Enum.EasingStyle.Quad), {
            BackgroundColor3 = Color3.fromRGB(236, 245, 255)
        }):Play()
        TweenService:Create(stroke, TweenInfo.new(0.18, Enum.EasingStyle.Quad), {
            Color = Color3.fromRGB(125, 166, 214)
        }):Play()
        btn.TextColor3 = Color3.fromRGB(20, 42, 74)
    end
end

local function syncShapeButtons()
    setButtonActive(FrontShapeBtn, FrontShapeStroke, frontShapeMode == "SHAFT_FRONT" and "โดขึ้น ปกติ: เปิด" or "โดขึ้น ปกติ: ปิด", frontShapeMode == "SHAFT_FRONT")
    setButtonActive(ErectUpBtn, ErectUpStroke, frontShapeMode == "ERECT_UP" and "โดชี้ขึ้น: เปิด" or "โดชี้ขึ้น: ปิด", frontShapeMode == "ERECT_UP")
    setButtonActive(DrapeBtn, DrapeStroke, frontShapeMode == "DRAPE_UPDOWN" and "พาดลงขึ้นลง: เปิด" or "พาดลงขึ้นลง: ปิด", frontShapeMode == "DRAPE_UPDOWN")
    setButtonActive(SplashBtn, SplashStroke, frontShapeMode == "SPLASH_WATER" and "ปล่อยน้ำ: เปิด" or "ปล่อยน้ำ: ปิด", frontShapeMode == "SPLASH_WATER")
    setButtonActive(SpermBtn, SpermStroke, frontShapeMode == "RELEASE_SPERM" and "หรรมปล่อยอสุจิ: เปิด" or "หรรมปล่อยอสุจิ: ปิด", frontShapeMode == "RELEASE_SPERM")
    setButtonActive(OrbitBtn, OrbitStroke, orbitMode and "รอบตัว: เปิด" or "รอบตัว: ปิด", orbitMode)
    setButtonActive(PairSkyBtn, PairSkyStroke, pairSkyMode and "แท่งกันบนฟ้า: เปิด" or "แท่งกันบนฟ้า: ปิด", pairSkyMode)
end

local function refreshPlayerList()
    for _, child in ipairs(targetScroll:GetChildren()) do
        if child:IsA("TextButton") then
            child:Destroy()
        end
    end

    local idx = 0
    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= LP then
            idx = idx + 1
            local isSelected = (TargetPlayer == p)
            local itemBtn = Instance.new("TextButton", targetScroll)
            itemBtn.Size = UDim2.new(1, 0, 0, 22)
            itemBtn.LayoutOrder = idx
            itemBtn.BackgroundColor3 = isSelected and Color3.fromRGB(174, 216, 255) or Color3.fromRGB(242, 248, 255)
            itemBtn.BorderSizePixel = 0
            itemBtn.Text = (isSelected and "[เลือกอยู่] " or "") .. p.DisplayName .. " @" .. p.Name
            itemBtn.TextColor3 = isSelected and Color3.fromRGB(10, 44, 96) or Color3.fromRGB(24, 46, 78)
            itemBtn.Font = Enum.Font.GothamBold
            itemBtn.TextSize = 10
            itemBtn.TextXAlignment = Enum.TextXAlignment.Left
            itemBtn.TextTruncate = Enum.TextTruncate.AtEnd
            Instance.new("UICorner", itemBtn).CornerRadius = UDim.new(0, 3)
            local itemStroke = Instance.new("UIStroke", itemBtn)
            itemStroke.Color = isSelected and Color3.fromRGB(24, 115, 215) or Color3.fromRGB(182, 208, 236)
            itemStroke.Thickness = 1

            itemBtn.MouseButton1Click:Connect(function()
                TargetPlayer = p
                lastTargetSwitchTime = tick()
                petMode = true
                if not engineActiveState then
                    engineActiveState = true
                    setButtonActive(SummonBtn, SummonStroke, "ปิด Win Hub", true)
                    ValidateAndLockProps()
                end
                local char = p.Character
                local root = char and (char:FindFirstChild("HumanoidRootPart") or char:FindFirstChild("Torso"))
                if root then
                    local lv = root.CFrame.LookVector
                    local fl = Vector3.new(lv.X, 0, lv.Z)
                    if fl.Magnitude < 0.001 then fl = Vector3.new(0, 0, -1) end
                    fl = fl.Unit
                    local anchor = root.Position + (fl * STR_FRONT_OFFSET)
                    witherCurrentPos = Vector3.new(anchor.X, root.Position.Y + HEIGHT_VERITY_LOCK, anchor.Z)
                    lastLookAtPos = root.Position
                end
                snapNextFrame = true
                setStatus("อยู่ด้านหน้า: " .. p.DisplayName, Color3.fromRGB(16, 150, 95))
                refreshPlayerList()
            end)
        end
    end

    if idx == 0 then
        local emptyBtn = Instance.new("TextButton", targetScroll)
        emptyBtn.Size = UDim2.new(1, 0, 0, 22)
        emptyBtn.BackgroundColor3 = Color3.fromRGB(246, 250, 255)
        emptyBtn.BorderSizePixel = 0
        emptyBtn.Text = "ไม่มีผู้เล่นอื่นในเซิร์ฟเวอร์"
        emptyBtn.TextColor3 = Color3.fromRGB(115, 138, 170)
        emptyBtn.Font = Enum.Font.Gotham
        emptyBtn.TextSize = 10
    end
end

Players.PlayerAdded:Connect(refreshPlayerList)
Players.PlayerRemoving:Connect(function(p)
    if TargetPlayer == p then
        TargetPlayer = nil
    end
    refreshPlayerList()
end)
refreshPlayerList()

SummonBtn.MouseButton1Click:Connect(function()
    engineActiveState = not engineActiveState
    if engineActiveState then
        petMode = true 
        snapNextFrame = true 
        setButtonActive(SummonBtn, SummonStroke, "ปิด Win Hub", true)
        local focusPlayer = (TargetPlayer and TargetPlayer ~= LP) and TargetPlayer or LP
        local char = focusPlayer.Character
        local ownerRoot = char and (char:FindFirstChild("HumanoidRootPart") or char:FindFirstChild("Torso"))
        if ownerRoot then
            local lv = ownerRoot.CFrame.LookVector
            local fl = Vector3.new(lv.X, 0, lv.Z)
            if fl.Magnitude < 0.001 then fl = Vector3.new(0, 0, -1) end
            fl = fl.Unit
            local frontAnchor = (focusPlayer == LP)
                and (ownerRoot.Position + (fl * math.abs(PET_OFFSET.Z)))
                or (ownerRoot.Position + (fl * STR_FRONT_OFFSET))
            witherCurrentPos = Vector3.new(frontAnchor.X, ownerRoot.Position.Y + HEIGHT_VERITY_LOCK, frontAnchor.Z)
            lastLookAtPos = ownerRoot.Position
        end
        ValidateAndLockProps()
        refreshPlayerList()
        table.clear(savedPositionsOnDisable) 
    else
        setButtonActive(SummonBtn, SummonStroke, "เรียก Win Hub", false)
        table.clear(savedPositionsOnDisable)
        table.clear(currentCFrames)
        table.clear(lastSentCFrames)
        rampageMode = false
        camoMode = false
        verityMode = false
        rainbowMode = false
        orbitMode = false
        pairSkyMode = false
        frontShapeMode = "OFF"
        syncShapeButtons()
        setButtonActive(RainbowBtn, RainbowStroke, "สีเรนโบว์: ปิด", false)
        TargetPlayer = nil
        refreshPlayerList()
        setStatus("ปิดระบบ", COLORS.WarningRed)
    end
end)

Place15Btn.MouseButton1Click:Connect(function()
    placePropsBatch15()
    task.delay(0.85, ValidateAndLockProps)
    setStatus("วางบล็อค 15 อัน", Color3.fromRGB(16, 150, 95))
end)

PlaceOneBtn.MouseButton1Click:Connect(function()
    task.spawn(function()
        preparePropMakerAndBlock1()
        firePropMakeOnce()
    end)
    task.delay(0.25, ValidateAndLockProps)
    setStatus("วางบล็อค 1 อัน", Color3.fromRGB(18, 72, 148))
end)

FrontShapeBtn.MouseButton1Click:Connect(function()
    if not engineActiveState then return end
    orbitMode = false
    pairSkyMode = false
    frontShapeMode = (frontShapeMode == "SHAFT_FRONT") and "OFF" or "SHAFT_FRONT"
    snapNextFrame = true
    syncShapeButtons()
    setStatus(frontShapeMode == "SHAFT_FRONT" and "โดขึ้น ปกติ: เปิด" or "โดขึ้น ปกติ: ปิด", Color3.fromRGB(18, 72, 148))
end)

ErectUpBtn.MouseButton1Click:Connect(function()
    if not engineActiveState then return end
    orbitMode = false
    pairSkyMode = false
    frontShapeMode = (frontShapeMode == "ERECT_UP") and "OFF" or "ERECT_UP"
    snapNextFrame = true
    syncShapeButtons()
    setStatus(frontShapeMode == "ERECT_UP" and "โดชี้ขึ้น: เปิด" or "โดชี้ขึ้น: ปิด", Color3.fromRGB(18, 72, 148))
end)

DrapeBtn.MouseButton1Click:Connect(function()
    if not engineActiveState then return end
    orbitMode = false
    pairSkyMode = false
    frontShapeMode = (frontShapeMode == "DRAPE_UPDOWN") and "OFF" or "DRAPE_UPDOWN"
    snapNextFrame = true
    syncShapeButtons()
    setStatus(frontShapeMode == "DRAPE_UPDOWN" and "พาดลงขึ้นลง: เปิด" or "พาดลงขึ้นลง: ปิด", Color3.fromRGB(18, 72, 148))
end)

SplashBtn.MouseButton1Click:Connect(function()
    if not engineActiveState then return end
    orbitMode = false
    pairSkyMode = false
    frontShapeMode = (frontShapeMode == "SPLASH_WATER") and "OFF" or "SPLASH_WATER"
    snapNextFrame = true
    syncShapeButtons()
    setStatus(frontShapeMode == "SPLASH_WATER" and "ปล่อยน้ำ: เปิด" or "ปล่อยน้ำ: ปิด", Color3.fromRGB(18, 72, 148))
end)

SpermBtn.MouseButton1Click:Connect(function()
    if not engineActiveState then return end
    orbitMode = false
    pairSkyMode = false
    frontShapeMode = (frontShapeMode == "RELEASE_SPERM") and "OFF" or "RELEASE_SPERM"
    snapNextFrame = true
    syncShapeButtons()
    setStatus(frontShapeMode == "RELEASE_SPERM" and "หรรมปล่อยอสุจิ: เปิด" or "หรรมปล่อยอสุจิ: ปิด", Color3.fromRGB(18, 72, 148))
end)

OrbitBtn.MouseButton1Click:Connect(function()
    if not engineActiveState then return end
    frontShapeMode = "OFF"
    pairSkyMode = false
    orbitMode = not orbitMode
    snapNextFrame = true
    syncShapeButtons()
    setStatus(orbitMode and "รอบตัว: เปิด" or "รอบตัว: ปิด", Color3.fromRGB(18, 72, 148))
end)

PairSkyBtn.MouseButton1Click:Connect(function()
    if not engineActiveState then return end
    frontShapeMode = "OFF"
    orbitMode = false
    pairSkyMode = not pairSkyMode
    snapNextFrame = true
    syncShapeButtons()
    setStatus(pairSkyMode and "แท่งกันบนฟ้า: เปิด" or "แท่งกันบนฟ้า: ปิด", Color3.fromRGB(18, 72, 148))
end)

RainbowBtn.MouseButton1Click:Connect(function()
    if not engineActiveState then return end
    rainbowMode = not rainbowMode
    setButtonActive(RainbowBtn, RainbowStroke, rainbowMode and "สีเรนโบว์: เปิด" or "สีเรนโบว์: ปิด", rainbowMode)
    setStatus(rainbowMode and "สีเรนโบว์: เปิด" or "สีเรนโบว์: ปิด", Color3.fromRGB(18, 72, 148))
end)

local function resetToSelf()
    if not engineActiveState then return end
    TargetPlayer = nil
    rampageMode = false
    refreshPlayerList()
    setStatus("กลับไปอยู่กับตัวเรา", Color3.fromRGB(18, 72, 148))
end

ResetTargetBtn.MouseButton1Click:Connect(resetToSelf)
TargetBackBtn.MouseButton1Click:Connect(resetToSelf)

local function getTargetTorso(player)
    if not player or not player.Character or not player.Character.Parent then return nil end
    local hum = player.Character:FindFirstChildOfClass("Humanoid")
    if not hum or hum.Health <= 0 then return nil end
    return player.Character:FindFirstChild("HumanoidRootPart") or player.Character:FindFirstChild("Torso")
end

local function hasMovedEnough(a, b)
    if not a or not b then return true end
    local dp = a.Position - b.Position
    if (dp.X * dp.X + dp.Y * dp.Y + dp.Z * dp.Z) > 0.0004 then
        return true
    end
    local _, _, rA = a.LookVector:Dot(b.LookVector), 0, 0
    return (1 - math.clamp(rA, -1, 1)) > 0.0005
end

RS.Heartbeat:Connect(function(dt)
    if not petMode then return end 
    local t = tick()
    
    if t - lastValidationTime > 0.8 then 
        ValidateAndLockProps()
        lastValidationTime = t
    end

    if not engineActiveState then
        setStatus("ล็อคตำแหน่ง ปิดระบบ", COLORS.WarningRed)
        
        if t - lastNetworkUpdate > 0.032 then
            local canUpdateColor = (t - lastColorUpdate > 0.08)
            for i = 1, #IdleGroup do
                local prop = wingRemoteCache[i]
                if prop and prop.Parent then
                    local cfR = prop:FindFirstChild("SetCurrentCFrame")
                    if cfR then pcall(function() cfR:InvokeServer(prop.CFrame) end) end
                    if canUpdateColor and i == colorIndex then
                        local crR = prop:FindFirstChild("ChangePropColor")
                        if crR then pcall(function() crR:InvokeServer(getTerrorColor(t, i)) end) end
                    end
                end
            end
            if canUpdateColor then
                colorIndex = (colorIndex % #IdleGroup) + 1
                lastColorUpdate = t
            end
            lastNetworkUpdate = t
        end
        return 
    end

    local totalProps = 0
    for i = 1, #IdleGroup do
        if wingRemoteCache[i] then totalProps = totalProps + 1 end
    end
    if totalProps < 1 then return end

    verityMode = false
    rampageMode = false
    camoMode = false
    isMovingState = false
    currentWalkWeight = 0
    movementBlend = 0
    actualRollingSpeed = 0
    rollingRotationAngle = 0
    dynamicAnimTime = 0

    local currentTarget = TargetPlayer
    local isPetState = false
    if not currentTarget or currentTarget == LP or not getTargetTorso(currentTarget) then
        currentTarget = LP
        isPetState = true
    end

    local targetTorso = getTargetTorso(currentTarget)
    verityTransitionAlpha = 0
    currentRuntimeHeight = HEIGHT_VERITY_LOCK
    
    if targetTorso then
        local targetHeight = targetTorso.Position.Y + currentRuntimeHeight
        local lookVec = targetTorso.CFrame.LookVector
        local flatLook = Vector3.new(lookVec.X, 0, lookVec.Z)
        if flatLook.Magnitude < 0.001 then flatLook = Vector3.new(0, 0, -1) end
        flatLook = flatLook.Unit

        local frontDist = isPetState and math.abs(PET_OFFSET.Z) or STR_FRONT_OFFSET
        local frontAnchorPos = targetTorso.Position + (flatLook * frontDist)
        witherCurrentPos = Vector3.new(frontAnchorPos.X, targetHeight, frontAnchorPos.Z)

        if isPetState then
            setStatus("อยู่กับตัวเรา", Color3.fromRGB(18, 72, 148))
        else
            setStatus("อยู่ด้านหน้า: " .. currentTarget.DisplayName, Color3.fromRGB(16, 150, 95))
        end

        lastLookAtPos = targetTorso.Position
    end

    local forwardVector = (lastLookAtPos - witherCurrentPos).Unit
    local flatForward = Vector3.new(forwardVector.X, 0, forwardVector.Z).Unit
    if flatForward.Magnitude ~= flatForward.Magnitude then flatForward = Vector3.new(0,0,-1) end
    local finalPos = CFrame.fromMatrix(witherCurrentPos, flatForward:Cross(Vector3.new(0,1,0)), Vector3.new(0,1,0), -flatForward)
    local rotCF = CFrame.Angles(
        math.rad(MANUAL_ROTATION.X), 
        math.rad(MANUAL_ROTATION.Y), 
        math.rad(MANUAL_ROTATION.Z)
    )

    local activeAnchorRoot = targetTorso or getTargetTorso(LP)
    local myAnchor = nil
    local charMoveSpeed = 0
    local whipForce = 0
    local hasActiveShape = (orbitMode or pairSkyMode or frontShapeMode ~= "OFF")
    if activeAnchorRoot and hasActiveShape then
        local horizVel = Vector3.new(activeAnchorRoot.AssemblyLinearVelocity.X, 0, activeAnchorRoot.AssemblyLinearVelocity.Z)
        charMoveSpeed = horizVel.Magnitude
        local lookFlat = Vector3.new(activeAnchorRoot.CFrame.LookVector.X, 0, activeAnchorRoot.CFrame.LookVector.Z)
        if lookFlat.Magnitude < 0.001 then lookFlat = Vector3.new(0, 0, -1) end
        lookFlat = lookFlat.Unit

        local rightFlat = Vector3.new(activeAnchorRoot.CFrame.RightVector.X, 0, activeAnchorRoot.CFrame.RightVector.Z)
        if rightFlat.Magnitude < 0.001 then rightFlat = Vector3.new(1, 0, 0) end
        rightFlat = rightFlat.Unit

        local safeDt = math.max(dt, 1/240)
        local angDelta = 0
        if lastAnchorLookFlat and not snapNextFrame then
            local crossY = lastAnchorLookFlat:Cross(lookFlat).Y
            local dotVal = math.clamp(lastAnchorLookFlat:Dot(lookFlat), -1, 1)
            angDelta = math.atan2(crossY, dotVal) / safeDt
        end
        lastAnchorLookFlat = lookFlat

        local sideVel = horizVel:Dot(rightFlat) / 16
        local targetWhip = math.clamp((angDelta * 0.28) + (sideVel * 0.45), -2.2, 2.2)
        local whipAlpha = math.clamp(1 - math.exp(-10 * safeDt), 0, 1)
        swingAngularVel = swingAngularVel + (targetWhip - swingAngularVel) * whipAlpha
        whipForce = swingAngularVel

        local anchorPos = activeAnchorRoot.Position + Vector3.new(0, -0.35, 0)
        myAnchor = CFrame.lookAt(anchorPos, anchorPos + lookFlat)
    else
        lastAnchorLookFlat = nil
        swingAngularVel = 0
    end

    local skyState = nil
    if pairSkyMode and myAnchor then
        skyState = buildSkyPairFrameState(t, #IdleGroup, math.clamp(charMoveSpeed / 14, 0, 1.5))
    end

    local baseTargetCF = finalPos * rotCF
    for i = 1, #IdleGroup do
        local offsetIdle = IdleGroup[i]
        if offsetIdle then
            local shapeOffset = (myAnchor and getShapeOffset(i, #IdleGroup, t, charMoveSpeed, whipForce, skyState)) or nil
            if shapeOffset then
                currentCFrames[i] = myAnchor * shapeOffset
            else
                currentCFrames[i] = baseTargetCF * offsetIdle
            end
        end
    end

    if snapNextFrame then snapNextFrame = false end

    if t - lastNetworkUpdate > 0.032 then
        local canUpdateColor = (t - lastColorUpdate > 0.08)
        for i = 1, #IdleGroup do
            local prop = wingRemoteCache[i]
            local targetCFrame = currentCFrames[i]
            if prop and targetCFrame and targetCFrame.X == targetCFrame.X then
                if hasMovedEnough(targetCFrame, lastSentCFrames[i]) then
                    local cfR = prop:FindFirstChild("SetCurrentCFrame")
                    if cfR and pcall(function() cfR:InvokeServer(targetCFrame) end) then
                        lastSentCFrames[i] = targetCFrame
                    end
                end
                if canUpdateColor and i == colorIndex then
                    local crR = prop:FindFirstChild("ChangePropColor")
                    if crR then pcall(function() crR:InvokeServer(getTerrorColor(t, i)) end) end
                end
            end
        end
        if canUpdateColor then
            colorIndex = (colorIndex % #IdleGroup) + 1
            lastColorUpdate = t
        end
        lastNetworkUpdate = t
    end
end)

main.BackgroundTransparency = 0.65
task.spawn(function()
    task.wait(0.08)
    TweenService:Create(main, TweenInfo.new(0.32, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
        BackgroundTransparency = 0.08
    }):Play()
end)
