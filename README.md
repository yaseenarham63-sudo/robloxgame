# robloxgame
-- ============================================================================
-- EPOCH: RISE OF CIVILIZATION - SPAWN AREA GENERATOR
-- Complete, optimized low-poly spawn plaza generator for Roblox Studio.
-- ============================================================================

local Workspace = game:GetService("Workspace")
local Lighting = game:GetService("Lighting")
local TweenService = game:GetService("TweenService")

--------------------------------------------------------------------------------
-- 1. FOLDER STRUCTURE SETUP
--------------------------------------------------------------------------------
local MapFolder = Instance.new("Folder")
MapFolder.Name = "Epoch_SpawnArea"
MapFolder.Parent = Workspace

local PlazaFolder = Instance.new("Folder", MapFolder) PlazaFolder.Name = "Plaza"
local BuildingsFolder = Instance.new("Folder", MapFolder) BuildingsFolder.Name = "Buildings"
local PropsFolder = Instance.new("Folder", MapFolder) PropsFolder.Name = "Props"
local VegetationFolder = Instance.new("Folder", MapFolder) VegetationFolder.Name = "Vegetation"
local NPCsFolder = Instance.new("Folder", MapFolder) NPCsFolder.Name = "NPCs"
local TerrainFolder = Instance.new("Folder", MapFolder) TerrainFolder.Name = "BackgroundTerrain"

--------------------------------------------------------------------------------
-- 2. LIGHTING & ATMOSPHERE CONFIGURATION
--------------------------------------------------------------------------------
local function SetupLighting()
	Lighting.Technology = Enum.Technology.Future
	Lighting.ClockTime = 15.5 -- Warm afternoon sun
	Lighting.Brightness = 2.8
	Lighting.OutdoorAmbient = Color3.fromRGB(150, 135, 120)
	Lighting.Ambient = Color3.fromRGB(120, 110, 100)
	Lighting.ShadowSoftness = 0.2
	Lighting.GlobalShadows = true

	-- Atmosphere Effect
	local atmosphere = Lighting:FindFirstChildOfClass("Atmosphere") or Instance.new("Atmosphere")
	atmosphere.Density = 0.22
	atmosphere.Offset = 0.25
	atmosphere.Color = Color3.fromRGB(255, 220, 180)
	atmosphere.Decay = Color3.fromRGB(200, 160, 120)
	atmosphere.Glare = 0.3
	atmosphere.Haze = 1.2
	atmosphere.Parent = Lighting

	-- Bloom Effect
	local bloom = Lighting:FindFirstChildOfClass("BloomEffect") or Instance.new("BloomEffect")
	bloom.Intensity = 0.4
	bloom.Size = 24
	bloom.Threshold = 0.8
	bloom.Parent = Lighting
end

--------------------------------------------------------------------------------
-- 3. HELPER FUNCTIONS
--------------------------------------------------------------------------------
local function CreatePart(name, size, cframe, color, material, parent)
	local part = Instance.new("Part")
	part.Name = name
	part.Size = size
	part.CFrame = cframe
	part.Color = color
	part.Material = material or Enum.Material.SmoothPlastic
	part.Anchored = true
	part.TopSurface = Enum.SurfaceType.Smooth
	part.BottomSurface = Enum.SurfaceType.Smooth
	part.Parent = parent or PropsFolder
	return part
end

local function CreateMeshPart(name, size, cframe, color, material, meshType, parent)
	local part = CreatePart(name, size, cframe, color, material, parent)
	local mesh = Instance.new("SpecialMesh")
	mesh.MeshType = meshType
	mesh.Parent = part
	return part
end

--------------------------------------------------------------------------------
-- 4. CENTRAL PLAZA & CAMPFIRE
--------------------------------------------------------------------------------
local function BuildCentralPlaza()
	-- Main Plaza Platform (250x250 circular ground base)
	local plazaCenter = Vector3.new(0, 5, 0)
	
	local mainFloor = Instance.new("Part")
	mainFloor.Name = "PlazaBase"
	mainFloor.Size = Vector3.new(220, 4, 220)
	mainFloor.CFrame = CFrame.new(plazaCenter)
	mainFloor.Shape = Enum.PartType.Cylinder
	mainFloor.Orientation = Vector3.new(0, 0, 90)
	mainFloor.Material = Enum.Material.Cobblestone
	mainFloor.Color = Color3.fromRGB(160, 155, 145)
	mainFloor.Anchored = true
	mainFloor.Parent = PlazaFolder

	-- Inner Decorative Ring
	local innerRing = Instance.new("Part")
	innerRing.Name = "InnerRing"
	innerRing.Size = Vector3.new(120, 4.2, 120)
	innerRing.CFrame = CFrame.new(plazaCenter)
	innerRing.Shape = Enum.PartType.Cylinder
	innerRing.Orientation = Vector3.new(0, 0, 90)
	innerRing.Material = Enum.Material.Pavement
	innerRing.Color = Color3.fromRGB(110, 105, 95)
	innerRing.Anchored = true
	innerRing.Parent = PlazaFolder

	-- Central Campfire Pit
	local pitRadius = 14
	local stoneCount = 12
	for i = 1, stoneCount do
		local angle = (i / stoneCount) * math.pi * 2
		local x = math.cos(angle) * pitRadius
		local z = math.sin(angle) * pitRadius
		local stoneCFrame = CFrame.new(x, 8, z) * CFrame.Angles(0, -angle, 0)
		CreatePart("FirePitStone", Vector3.new(6, 4, 6), stoneCFrame, Color3.fromRGB(80, 80, 80), Enum.Material.Slate, PlazaFolder)
	end

	-- Log Seating Around Campfire
	local benchCount = 6
	for i = 1, benchCount do
		local angle = (i / benchCount) * math.pi * 2
		local x = math.cos(angle) * (pitRadius + 12)
		local z = math.sin(angle) * (pitRadius + 12)
		local logCFrame = CFrame.new(x, 8, z) * CFrame.Angles(0, -angle + math.pi/2, 0)
		CreatePart("LogBench", Vector3.new(4, 3, 14), logCFrame, Color3.fromRGB(110, 70, 40), Enum.Material.Wood, PlazaFolder)
	end

	-- Central Glowing Fire Node
	local fireBase = CreatePart("CampfireCore", Vector3.new(8, 2, 8), CFrame.new(0, 7.5, 0), Color3.fromRGB(40, 30, 20), Enum.Material.Wood, PlazaFolder)
	
	-- Animated Fire Particles & Lighting
	local attachment = Instance.new("Attachment", fireBase)
	
	local fireParticles = Instance.new("ParticleEmitter")
	fireParticles.Texture = "rbxassetid://258129259"
	fireParticles.Size = NumberSequence.new({NumberSequenceKeypoint.new(0, 4), NumberSequenceKeypoint.new(1, 0.5)})
	fireParticles.Transparency = NumberSequence.new({NumberSequenceKeypoint.new(0, 0.1), NumberSequenceKeypoint.new(1, 1)})
	fireParticles.Color = ColorSequence.new(Color3.fromRGB(255, 140, 30), Color3.fromRGB(255, 50, 0))
	fireParticles.Lifetime = NumberRange.new(1, 2)
	fireParticles.Rate = 45
	fireParticles.Speed = NumberRange.new(6, 12)
	fireParticles.SpreadAngle = Vector2.new(15, 15)
	fireParticles.Parent = attachment

	local smokeParticles = Instance.new("ParticleEmitter")
	smokeParticles.Texture = "rbxassetid://258128211"
	smokeParticles.Size = NumberSequence.new({NumberSequenceKeypoint.new(0, 2), NumberSequenceKeypoint.new(1, 8)})
	smokeParticles.Transparency = NumberSequence.new({NumberSequenceKeypoint.new(0, 0.7), NumberSequenceKeypoint.new(1, 1)})
	smokeParticles.Color = ColorSequence.new(Color3.fromRGB(100, 100, 100))
	smokeParticles.Lifetime = NumberRange.new(3, 5)
	smokeParticles.Rate = 15
	smokeParticles.Speed = NumberRange.new(5, 10)
	smokeParticles.Parent = attachment

	local fireLight = Instance.new("PointLight")
	fireLight.Brightness = 6
	fireLight.Range = 45
	fireLight.Color = Color3.fromRGB(255, 150, 50)
	fireLight.Shadows = true
	fireLight.Parent = fireBase
end

--------------------------------------------------------------------------------
-- 5. ENTRANCE ARCHWAY
--------------------------------------------------------------------------------
local function BuildEntranceArch()
	local archZ = 95
	
	-- Support Pillars
	local leftPillar = CreatePart("ArchPillarL", Vector3.new(8, 28, 8), CFrame.new(-30, 20, archZ), Color3.fromRGB(95, 60, 35), Enum.Material.Wood, PropsFolder)
	local rightPillar = CreatePart("ArchPillarR", Vector3.new(8, 28, 8), CFrame.new(30, 20, archZ), Color3.fromRGB(95, 60, 35), Enum.Material.Wood, PropsFolder)
	
	-- Cross Beams
	local topBeam = CreatePart("ArchTopBeam", Vector3.new(72, 6, 10), CFrame.new(0, 32, archZ), Color3.fromRGB(80, 50, 30), Enum.Material.Wood, PropsFolder)
	
	-- Hanging Banners
	local bannerL = CreatePart("BannerL", Vector3.new(6, 16, 0.5), CFrame.new(-22, 22, archZ - 1), Color3.fromRGB(35, 75, 175), Enum.Material.Fabric, PropsFolder)
	local bannerR = CreatePart("BannerR", Vector3.new(6, 16, 0.5), CFrame.new(22, 22, archZ - 1), Color3.fromRGB(35, 75, 175), Enum.Material.Fabric, PropsFolder)

	-- Signboard Text
	local signBoard = CreatePart("SignBoard", Vector3.new(44, 8, 2), CFrame.new(0, 32, archZ - 5.5), Color3.fromRGB(60, 40, 20), Enum.Material.Wood, PropsFolder)
	
	local surfaceGui = Instance.new("SurfaceGui")
	surfaceGui.Face = Enum.NormalId.Back
	surfaceGui.Parent = signBoard
	
	local label = Instance.new("TextLabel")
	label.Size = UDim2.new(1, 0, 1, 0)
	label.BackgroundTransparency = 1
	label.Text = "EPOCH\nRise of Civilization"
	label.TextColor3 = Color3.fromRGB(255, 215, 100)
	label.TextScaled = true
	label.Font = Enum.Font.FredokaOne
	label.Parent = surfaceGui
end

--------------------------------------------------------------------------------
-- 6. BUILDINGS & STALLS
--------------------------------------------------------------------------------
local function BuildShopBuilding()
	local pos = Vector3.new(-75, 18, 0)
	-- Main Frame
	local body = CreatePart("ShopBuilding", Vector3.new(35, 22, 30), CFrame.new(pos), Color3.fromRGB(140, 95, 55), Enum.Material.Wood, BuildingsFolder)
	local roof = CreatePart("ShopRoof", Vector3.new(41, 10, 36), CFrame.new(pos + Vector3.new(0, 15, 0)), Color3.fromRGB(160, 60, 50), Enum.Material.RoofTiles, BuildingsFolder)
	
	-- Glowing Sign
	local sign = CreatePart("ShopSign", Vector3.new(18, 6, 2), CFrame.new(pos + Vector3.new(0, 8, 16)), Color3.fromRGB(40, 40, 40), Enum.Material.SmoothPlastic, BuildingsFolder)
	local surfaceGui = Instance.new("SurfaceGui", sign)
	surfaceGui.Face = Enum.NormalId.Front
	local text = Instance.new("TextLabel", surfaceGui)
	text.Size = UDim2.new(1,0,1,0)
	text.BackgroundTransparency = 1
	text.Text = "SHOP"
	text.TextColor3 = Color3.fromRGB(80, 255, 100)
	text.TextScaled = true
	text.Font = Enum.Font.FredokaOne
end

local function BuildSettingsBuilding()
	local pos = Vector3.new(75, 18, 0)
	local body = CreatePart("SettingsBuilding", Vector3.new(35, 22, 30), CFrame.new(pos), Color3.fromRGB(140, 95, 55), Enum.Material.Wood, BuildingsFolder)
	local roof = CreatePart("SettingsRoof", Vector3.new(41, 10, 36), CFrame.new(pos + Vector3.new(0, 15, 0)), Color3.fromRGB(60, 90, 140), Enum.Material.RoofTiles, BuildingsFolder)

	-- Gear Icon Display
	local gearSign = CreatePart("GearIcon", Vector3.new(8, 8, 2), CFrame.new(pos + Vector3.new(0, 12, 16)), Color3.fromRGB(220, 220, 220), Enum.Material.SmoothPlastic, BuildingsFolder)
end

--------------------------------------------------------------------------------
-- 7. BOARDS, PORTALS & PROPS
--------------------------------------------------------------------------------
local function BuildInteractiveBoards()
	-- Leaderboards
	local lbPos = CFrame.new(-35, 15, -65) * CFrame.Angles(0, math.rad(25), 0)
	CreatePart("LeaderboardBoard", Vector3.new(30, 18, 3), lbPos, Color3.fromRGB(50, 35, 25), Enum.Material.Wood, PropsFolder)

	-- Daily Rewards Board
	local drPos = CFrame.new(35, 15, -65) * CFrame.Angles(0, math.rad(-25), 0)
	CreatePart("DailyRewardsBoard", Vector3.new(30, 18, 3), drPos, Color3.fromRGB(50, 35, 25), Enum.Material.Wood, PropsFolder)

	-- Quest Board
	local qbPos = CFrame.new(-50, 12, 45) * CFrame.Angles(0, math.rad(110), 0)
	CreatePart("QuestBoard", Vector3.new(20, 14, 2), qbPos, Color3.fromRGB(65, 45, 30), Enum.Material.Wood, PropsFolder)

	-- Mailbox & Crafting Station
	CreatePart("CraftingStation", Vector3.new(10, 6, 8), CFrame.new(48, 10, 45), Color3.fromRGB(90, 90, 95), Enum.Material.Slate, PropsFolder)
	CreatePart("Mailbox", Vector3.new(3, 7, 3), CFrame.new(20, 10, 80), Color3.fromRGB(180, 50, 50), Enum.Material.SmoothPlastic, PropsFolder)
end

local function BuildWorldPortal()
	local portalCFrame = CFrame.new(0, 18, -90)
	
	-- Frame
	local frame = CreatePart("PortalFrame", Vector3.new(24, 30, 4), portalCFrame, Color3.fromRGB(70, 70, 80), Enum.Material.Slate, PropsFolder)
	
	-- Purple Glowing Gate
	local gate = CreatePart("PortalGate", Vector3.new(18, 24, 1), portalCFrame, Color3.fromRGB(160, 50, 240), Enum.Material.Neon, PropsFolder)
	gate.Transparency = 0.25

	-- Particle Effect
	local particles = Instance.new("ParticleEmitter", gate)
	particles.Texture = "rbxassetid://243660364"
	particles.Color = ColorSequence.new(Color3.fromRGB(200, 100, 255))
	particles.Size = NumberSequence.new(2, 0)
	particles.Rate = 25
	particles.Speed = NumberRange.new(2, 5)

	-- Floating Sign
	local sign = CreatePart("PortalSign", Vector3.new(20, 5, 2), portalCFrame * CFrame.new(0, 18, 0), Color3.fromRGB(30, 30, 30), Enum.Material.SmoothPlastic, PropsFolder)
	local gui = Instance.new("SurfaceGui", sign)
	local label = Instance.new("TextLabel", gui)
	label.Size = UDim2.new(1,0,1,0)
	label.BackgroundTransparency = 1
	label.Text = "WORLDS (Coming Soon)"
	label.TextColor3 = Color3.fromRGB(255, 200, 80)
	label.TextScaled = true
	label.Font = Enum.Font.FredokaOne
end

--------------------------------------------------------------------------------
-- 8. ENVIRONMENT & VEGETATION (OPTIMIZED REPETITION)
--------------------------------------------------------------------------------
local function PopulateVegetation()
	local random = Random.new(12345)

	-- Low-Poly Tree Generator
	local function CreatePineTree(cframe)
		local trunk = CreatePart("Trunk", Vector3.new(4, 16, 4), cframe * CFrame.new(0, 8, 0), Color3.fromRGB(90, 55, 30), Enum.Material.Wood, VegetationFolder)
		local leaves1 = CreateMeshPart("Leaves1", Vector3.new(18, 14, 18), cframe * CFrame.new(0, 20, 0), Color3.fromRGB(45, 110, 55), Enum.Material.SmoothPlastic, Enum.MeshType.Head, VegetationFolder)
		local leaves2 = CreateMeshPart("Leaves2", Vector3.new(13, 12, 13), cframe * CFrame.new(0, 27, 0), Color3.fromRGB(55, 130, 65), Enum.Material.SmoothPlastic, Enum.MeshType.Head, VegetationFolder)
	end

	-- Place Trees in a Surround Pattern Outer Edge
	for i = 1, 40 do
		local angle = (i / 40) * math.pi * 2
		local dist = random:NextNumber(115, 135)
		local x = math.cos(angle) * dist
		local z = math.sin(angle) * dist
		CreatePineTree(CFrame.new(x, 5, z))
	end

	-- Decorative Boulders, Lanterns & Benches
	for i = 1, 16 do
		local angle = random:NextNumber(0, math.pi * 2)
		local dist = random:NextNumber(65, 95)
		local pos = Vector3.new(math.cos(angle)*dist, 7, math.sin(angle)*dist)
		
		-- Boulders
		local rock = CreatePart("Rock", Vector3.new(random:NextNumber(4,9), random:NextNumber(3,7), random:NextNumber(4,9)), CFrame.new(pos), Color3.fromRGB(100, 105, 100), Enum.Material.Slate, PropsFolder)
		rock.Orientation = Vector3.new(random:NextNumber(0,360), random:NextNumber(0,360), 0)

		-- Decorative Lanterns
		if i % 2 == 0 then
			local lanternPost = CreatePart("LanternPost", Vector3.new(1.5, 10, 1.5), CFrame.new(pos + Vector3.new(3,0,3)), Color3.fromRGB(50, 40, 30), Enum.Material.Wood, PropsFolder)
			local lanternLight = Instance.new("PointLight", lanternPost)
			lanternLight.Color = Color3.fromRGB(255, 180, 80)
			lanternLight.Range = 18
			lanternLight.Brightness = 2
		end
	end
end

--------------------------------------------------------------------------------
-- 9. NPC PLACEHOLDERS
--------------------------------------------------------------------------------
local function SpawnNPCs()
	local npcData = {
		{Name = "Shopkeeper NPC", Pos = Vector3.new(-58, 8, 0)},
		{Name = "Guide NPC", Pos = Vector3.new(58, 8, 0)},
		{Name = "Daily Reward NPC", Pos = Vector3.new(25, 8, -50)},
		{Name = "Tutorial NPC", Pos = Vector3.new(0, 8, 60)},
		{Name = "Blacksmith NPC", Pos = Vector3.new(38, 8, 42)},
	}

	for _, data in ipairs(npcData) do
		local npc = Instance.new("Model")
		npc.Name = data.Name
		
		local body = CreatePart("HumanoidRootPart", Vector3.new(3, 6, 3), CFrame.new(data.Pos), Color3.fromRGB(200, 170, 130), Enum.Material.SmoothPlastic, npc)
		local head = CreatePart("Head", Vector3.new(2, 2, 2), CFrame.new(data.Pos + Vector3.new(0, 4, 0)), Color3.fromRGB(220, 180, 140), Enum.Material.SmoothPlastic, npc)
		
		local humanoid = Instance.new("Humanoid", npc)
		npc.PrimaryPart = body
		npc.Parent = NPCsFolder
	end
end

--------------------------------------------------------------------------------
-- 10. INITIALIZATION
--------------------------------------------------------------------------------
local function Initialize()
	SetupLighting()
	BuildCentralPlaza()
	BuildEntranceArch()
	BuildShopBuilding()
	BuildSettingsBuilding()
	BuildInteractiveBoards()
	BuildWorldPortal()
	PopulateVegetation()
	SpawnNPCs()
	print("✨ Epoch: Rise of Civilization Spawn Area Generated Successfully!")
end

Initialize()
