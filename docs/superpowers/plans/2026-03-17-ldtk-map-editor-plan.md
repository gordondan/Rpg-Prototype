# LDtk Map Editor Integration — Implementation Plan

> **For agentic workers:** REQUIRED: Use superpowers:subagent-driven-development (if subagents available) or superpowers:executing-plans to implement this plan. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace hardcoded map generation (`map_builder.gd`) with LDtk-based visual map editing and a runtime loader.

**Architecture:** LDtk serves as the external WYSIWYG map editor, exporting `.ldtk` JSON files. The `godot-ldtk-importer` plugin converts these into Godot scenes with TileMapLayers and entity placeholder nodes. A new `map_loader.gd` script walks the imported scene tree and wires up game logic (encounter zones, NPCs, collisions, transitions).

**Tech Stack:** Godot 4.6.1, GDScript, LDtk (external editor), godot-ldtk-importer plugin, existing Fan-tasy Tileset (16x16 grid)

**Spec:** `docs/superpowers/specs/2026-03-17-ldtk-map-editor-design.md`

---

## Chunk 1: Setup & Proof of Concept (Phase 1)

### File Structure

| Action | File | Responsibility |
|--------|------|---------------|
| Create | `addons/ldtk-importer/` | LDtk Godot importer plugin (installed from asset lib) |
| Create | `maps/monsterquest.ldtk` | LDtk project file (created in LDtk app) |
| Create | `scripts/overworld/map_loader.gd` | New map loading script — replaces `map_builder.gd` |
| Create | `scenes/overworld/ldtk_test.tscn` | Test scene for validating LDtk pipeline |
| Modify | `project.godot` | Enable the LDtk importer plugin |
| Create | `.gitattributes` | Mark `.ldtk` files as JSON for better diffs |

---

### Task 1: Install LDtk Importer Plugin

**Files:**
- Create: `addons/ldtk-importer/` (plugin directory)
- Modify: `project.godot` (enable plugin)

- [ ] **Step 1: Download the LDtk importer plugin**

Open the Godot Asset Library in the editor (AssetLib tab) and search for "LDtk Importer" by gleeson. Alternatively, clone from https://github.com/heygleeson/godot-ldtk-importer and copy the `addons/ldtk-importer/` directory into the project.

- [ ] **Step 2: Enable the plugin in Project Settings**

In Godot: Project → Project Settings → Plugins → Find "LDtk Importer" → Enable.

This adds the import plugin so `.ldtk` files are automatically recognized.

- [ ] **Step 3: Verify plugin loads without errors**

Check the Godot output console for any errors. The plugin should register without issues on Godot 4.6.1.

If there are compatibility issues, check the plugin's GitHub issues page. If the plugin doesn't support Godot 4.6.1, evaluate alternatives:
- Try the `amano-ldtk-importer` plugin (https://github.com/afk-mario/amano-ldtk-importer)
- If no plugin works, consider writing a minimal custom JSON loader (skip the importer, load `.ldtk` JSON directly in `map_loader.gd`)

- [ ] **Step 4: Create .gitattributes for LDtk files**

Create `.gitattributes` in project root:

```
*.ldtk linguist-language=JSON
*.ldtkl linguist-language=JSON
```

- [ ] **Step 5: Update .gitignore for LDtk backup files**

Add to `.gitignore`:

```
# LDtk backup files
*.ldtk.bak
maps/backup/
```

- [ ] **Step 6: Commit**

```bash
git add addons/ldtk-importer/ project.godot .gitattributes .gitignore
git commit -m "feat: install LDtk importer plugin for Godot 4"
```

---

### Task 2: Create LDtk Project with Test Map

**Files:**
- Create: `maps/monsterquest.ldtk` (and associated files)

This task is done in the LDtk application (https://ldtk.io — download for Windows).

- [ ] **Step 1: Create new LDtk project**

Open LDtk. Create a new project. Save it as `maps/monsterquest.ldtk` inside the Godot project.

In Project Settings (gear icon):
- Set grid size to `16` px
- Enable "Save levels to separate files" (creates `.ldtkl` per level)
- Set the default pivot to bottom-center for entities

- [ ] **Step 2: Import the ground tileset**

In LDtk: Tilesets panel → Add tileset → Browse to:
`assets/sprites/tilesets/The Fan-tasy Tileset (Free)/Art/Ground Tileset/Tileset_Ground.png`

Set tile size to 16x16. Name it "Ground".

- [ ] **Step 3: Import the road tileset**

Same process for:
`assets/sprites/tilesets/The Fan-tasy Tileset (Free)/Art/Ground Tileset/Tileset_Road.png`

Set tile size to 16x16. Name it "Road".

- [ ] **Step 4: Create layers**

Create five layers in order (top to bottom in LDtk = bottom to top in render):

1. **NPCs** — Entity layer
2. **Zones** — Entity layer
3. **Objects** — Entity layer
4. **Roads** — IntGrid layer, linked to "Road" tileset for auto-tile rules
5. **Ground** — IntGrid layer, linked to "Ground" tileset for auto-tile rules

For the IntGrid layers, define IntGrid values:
- Ground layer: `1 = Grass` (map to the grass tile rows 8-9 in the tileset)
- Roads layer: `1 = Road` (map to road tiles with auto-tile rules for edges/corners)

Setting up auto-tile rules in LDtk:
- For Ground: Create a simple rule that maps value `1` to random grass tiles (atlas coords from rows 8-9)
- For Roads: Create rules for the 3x3 road pattern — LDtk's rule system handles neighbor-based tile selection natively. Define rules for center, edges, corners, and inner corners matching the existing `ROAD_*` constants.

- [ ] **Step 5: Create a test level**

Create a level called "TestRoom" (20x15 tiles = 320x240 pixels).

- Paint the Ground layer entirely with grass (value 1)
- Paint a small road path through the middle using the Roads layer
- Save the project

- [ ] **Step 6: Verify the .ldtk file appears in Godot**

Switch to Godot. The file `maps/monsterquest.ldtk` should appear in the FileSystem dock. The importer plugin should auto-import it.

Check:
- Does the import succeed without errors?
- What nodes/resources does it produce?
- Document the imported scene structure (this informs how `map_loader.gd` reads it)

- [ ] **Step 7: Commit**

```bash
git add maps/
git commit -m "feat: create LDtk project with ground/road tilesets and test level"
```

---

### Task 3: Write Minimal Map Loader — Tiles Only

**Files:**
- Create: `scripts/overworld/map_loader.gd`
- Create: `scenes/overworld/ldtk_test.tscn`

- [ ] **Step 1: Create the test scene**

Create `scenes/overworld/ldtk_test.tscn` with this structure:

```
Node2D (name: "LDtkTest")
├── MapLoader (Node2D, script: map_loader.gd)
├── Player (CharacterBody2D, same setup as overworld.tscn)
│   ├── RayCast2D
│   ├── CollisionShape2D
│   └── Camera2D
```

Copy the Player node setup from `scenes/overworld/overworld.tscn` (same script, collision shape, camera). Set Player position to `Vector2(160, 120)` — center of the 20x15 test room.

- [ ] **Step 2: Write map_loader.gd — initial version (tiles only)**

```gdscript
extends Node2D
## Loads LDtk-imported scenes and wires up game logic.
## Replaces the old map_builder.gd procedural generation.

const TILE := 16

## Path to the imported LDtk level scene.
## Set this in the inspector or pass it when instancing.
@export var level_scene_path: String = ""

var _level_instance: Node = null


func _ready() -> void:
	if level_scene_path != "":
		load_level(level_scene_path)


func load_level(scene_path: String) -> void:
	# Clean up previous level
	if _level_instance:
		_level_instance.queue_free()
		_level_instance = null

	var scene: PackedScene = load(scene_path)
	if not scene:
		push_error("[MapLoader] Failed to load level scene: %s" % scene_path)
		return

	_level_instance = scene.instantiate()
	add_child(_level_instance)

	_setup_camera_limits()
	_generate_border_walls()
	print("[MapLoader] Loaded level: %s" % scene_path)


func _setup_camera_limits() -> void:
	## Set camera limits based on level dimensions.
	## The imported scene's root should have the level dimensions
	## or we can calculate from the tilemap bounds.
	var player := get_parent().get_node_or_null("Player")
	if not player:
		return
	var cam := player.get_node_or_null("Camera2D")
	if not cam is Camera2D:
		return

	# Try to get level dimensions from the imported scene
	# The LDtk importer may store these as metadata or we derive from tilemap
	var bounds := _get_level_bounds()
	cam.limit_left = 0
	cam.limit_top = 0
	cam.limit_right = int(bounds.x)
	cam.limit_bottom = int(bounds.y)


func _get_level_bounds() -> Vector2:
	## Calculate level pixel dimensions from tilemap layers.
	var max_x := 0
	var max_y := 0

	# Walk all TileMapLayer children to find bounds
	for child in _get_all_children(_level_instance):
		if child is TileMapLayer:
			var used := child.get_used_rect()
			var end_x := (used.position.x + used.size.x) * TILE
			var end_y := (used.position.y + used.size.y) * TILE
			max_x = max(max_x, end_x)
			max_y = max(max_y, end_y)

	if max_x == 0 or max_y == 0:
		push_warning("[MapLoader] Could not determine level bounds, using defaults")
		return Vector2(640, 480)

	return Vector2(max_x, max_y)


func _generate_border_walls() -> void:
	## Auto-generate invisible collision walls at the level edges.
	var bounds := _get_level_bounds()
	var thickness := 32.0

	# Top
	_add_wall(Vector2(bounds.x / 2.0, -thickness / 2.0),
			  Vector2(bounds.x + thickness * 2, thickness))
	# Bottom
	_add_wall(Vector2(bounds.x / 2.0, bounds.y + thickness / 2.0),
			  Vector2(bounds.x + thickness * 2, thickness))
	# Left
	_add_wall(Vector2(-thickness / 2.0, bounds.y / 2.0),
			  Vector2(thickness, bounds.y + thickness * 2))
	# Right
	_add_wall(Vector2(bounds.x + thickness / 2.0, bounds.y / 2.0),
			  Vector2(thickness, bounds.y + thickness * 2))


func _add_wall(pos: Vector2, size: Vector2) -> void:
	var body := StaticBody2D.new()
	body.position = pos
	var col := CollisionShape2D.new()
	var rect := RectangleShape2D.new()
	rect.size = size
	col.shape = rect
	body.add_child(col)
	add_child(body)


func _get_all_children(node: Node) -> Array:
	## Recursively collect all descendant nodes.
	var result := []
	for child in node.get_children():
		result.append(child)
		result.append_array(_get_all_children(child))
	return result
```

- [ ] **Step 3: Set the level_scene_path in the test scene**

In the inspector for the MapLoader node, set `level_scene_path` to the path of the imported LDtk test level scene. This will depend on how the importer names the output — check the Godot FileSystem dock for the imported `.tscn` or `.scn` file.

Likely path: `res://maps/monsterquest/TestRoom.tscn` (the importer typically creates a scene per level).

- [ ] **Step 4: Run the test scene and validate**

Run `ldtk_test.tscn` (F6 in Godot with the scene open). Verify:
- Tiles render correctly (grass and road visible)
- Camera limits work (can't scroll past map edges)
- Border walls block player movement at edges
- No errors in the output console

**Document findings:** Note exactly how the importer structures the scene tree. Key questions:
- Are TileMapLayers direct children or nested?
- What are the node names?
- Do entities appear as nodes? What type? What properties?
- How are custom fields exposed? (metadata, properties, or child nodes?)
- What is the entity's position origin? (top-left, center, bottom-center?)

This information is critical for the entity processing in Task 4.

**HARD GATE:** Before proceeding to Task 4, update the `_get_entity_type()`, `_get_entity_field()`, and `_get_entity_size()` helper methods in `map_loader.gd` to match the actual importer output discovered here. The placeholder implementations in this plan assume metadata-based access (`node.has_meta()`, `node.get_meta()`). If the importer uses a different pattern (e.g., properties, node names, or child nodes), rewrite these three methods to match. All subsequent tasks depend on these working correctly.

- [ ] **Step 5: Update entity accessor methods based on findings**

Rewrite `_get_entity_type()`, `_get_entity_field()`, and `_get_entity_size()` to match the actual importer output. Test by printing entity data from the test map.

- [ ] **Step 6: Commit**

```bash
git add scripts/overworld/map_loader.gd scenes/overworld/ldtk_test.tscn
git commit -m "feat: minimal map loader with tile rendering and border walls"
```

---

### Task 4: Add Entity Processing to Map Loader — Encounter Zones

**Files:**
- Modify: `scripts/overworld/map_loader.gd`
- Modify: `maps/monsterquest.ldtk` (add entities in LDtk)

- [ ] **Step 1: Define EncounterZone entity in LDtk**

In LDtk, go to the Entity definitions panel. Create a new entity:
- Name: `EncounterZone`
- Size: resizable (check "Resizable" — the user drags to set the zone area)
- Color: green (visual indicator in the editor)
- Custom fields:
  - `encounter_table_id` (String, default: "route_1")

- [ ] **Step 2: Place a test EncounterZone in the TestRoom**

In LDtk, switch to the Zones layer of TestRoom. Place an EncounterZone entity. Resize it to cover a few tiles. Set `encounter_table_id` to `"route_1"`. Save.

- [ ] **Step 3: Investigate how the importer exposes entities**

Re-import in Godot. Examine the imported scene tree:
- What node type is the EncounterZone entity? (likely a generic Node2D or custom LDTKEntity)
- How are custom fields exposed? (metadata? properties? child nodes?)
- What is the entity's position and size?

**This step is critical.** The exact way to read entity data determines the loader code. Update the following steps if the importer uses a different access pattern.

- [ ] **Step 4: Add encounter zone processing to map_loader.gd**

Add this method to `map_loader.gd`:

```gdscript
func _process_entities() -> void:
	## Walk the imported scene and wire up game logic for each entity.
	for node in _get_all_children(_level_instance):
		var entity_type := _get_entity_type(node)
		match entity_type:
			"EncounterZone":
				_setup_encounter_zone(node)


func _get_entity_type(node: Node) -> String:
	## Read the entity type from the imported node.
	## The LDtk importer may store this as metadata, a property, or the node name.
	## ADJUST THIS based on findings from Task 3 Step 4.
	if node.has_meta("ldtk_entity_identifier"):
		return node.get_meta("ldtk_entity_identifier")
	# Fallback: check node name prefix
	if node.name.begins_with("EncounterZone"):
		return "EncounterZone"
	return ""


func _get_entity_field(node: Node, field_name: String, default = null):
	## Read a custom field from an LDtk entity node.
	## ADJUST THIS based on how the importer exposes custom fields.
	if node.has_meta(field_name):
		return node.get_meta(field_name)
	return default


func _setup_encounter_zone(node: Node) -> void:
	## Convert an LDtk EncounterZone entity into a functional encounter area.
	var table_id: String = _get_entity_field(node, "encounter_table_id", "route_1")

	# Validate the encounter table exists
	var table_path := "res://data/maps/%s.json" % table_id
	if not FileAccess.file_exists(table_path):
		push_warning("[MapLoader] EncounterZone references unknown table: %s" % table_id)

	var area := Area2D.new()
	area.name = node.name + "_area"
	var script := load("res://scripts/overworld/grass_area.gd")
	if script:
		area.set_script(script)
		area.set("encounter_rate", 0.15)
		area.set("encounter_table_id", table_id)

	# Create collision shape from entity bounds
	# Entity position and size depend on importer output — adjust as needed
	var entity_size: Vector2 = _get_entity_size(node)
	var shape := CollisionShape2D.new()
	var rect := RectangleShape2D.new()
	rect.size = entity_size
	shape.shape = rect
	area.add_child(shape)

	# Position the area at the entity's center
	area.position = node.position
	add_child(area)


func _get_entity_size(node: Node) -> Vector2:
	## Get the pixel size of an LDtk entity.
	## ADJUST THIS based on importer output.
	if node.has_meta("ldtk_size"):
		return node.get_meta("ldtk_size")
	# Fallback: try width/height metadata
	var w: float = _get_entity_field(node, "width", 16.0)
	var h: float = _get_entity_field(node, "height", 16.0)
	return Vector2(w, h)
```

Call `_process_entities()` at the end of `load_level()`:

```gdscript
func load_level(scene_path: String) -> void:
	# ... existing code ...
	_setup_camera_limits()
	_generate_border_walls()
	_process_entities()
	print("[MapLoader] Loaded level: %s" % scene_path)
```

- [ ] **Step 5: Test the encounter zone**

Run the test scene. Walk into the encounter zone area. Verify:
- The encounter triggers when walking through the zone
- The correct encounter table is used
- No errors in console

- [ ] **Step 6: Commit**

```bash
git add scripts/overworld/map_loader.gd maps/
git commit -m "feat: map loader processes EncounterZone entities from LDtk"
```

---

### Task 5: Add Entity Processing — Objects (Buildings, Trees, Bushes, Props)

**Files:**
- Modify: `scripts/overworld/map_loader.gd`
- Modify: `maps/monsterquest.ldtk` (add entity definitions + test placements)

- [ ] **Step 1: Define object entities in LDtk**

In LDtk, create these entity definitions:

**Building:**
- Custom fields: `sprite_key` (Enum: house1, house2, house3, house4, well, gate)
- Size: fixed (the sprite determines visual size)

**Tree:**
- Custom fields: `variant` (Enum: tree1, tree2, tree3, tree4)

**Bush:**
- Custom fields: `variant` (Enum: bush1, bush2, bush3)

**Prop:**
- Custom fields: `sprite_key` (Enum: barrel, crate, bench1, bench3, sign1, sign2, lamppost, haystack, sack, table, plant, bulletin_board, banner, chopped_tree)

Note: In LDtk, these Enum field types should match the exact sprite key strings above.

- [ ] **Step 2: Place test objects in TestRoom**

Switch to the Objects layer. Place one of each entity type to test. Save.

- [ ] **Step 3: Add sprite path constants and object processing to map_loader.gd**

Add sprite constants (copied from `map_builder.gd`):

```gdscript
const SPRITE_DIR := "res://assets/sprites/tilesets/The Fan-tasy Tileset (Free)/Art/"
const SPRITE_PATHS := {
	"house1": "Buildings/House_Hay_1.png",
	"house2": "Buildings/House_Hay_2.png",
	"house3": "Buildings/House_Hay_3.png",
	"house4": "Buildings/House_Hay_4_Purple.png",
	"well": "Buildings/Well_Hay_1.png",
	"gate": "Buildings/CityWall_Gate_1.png",
	"tree1": "Trees and Bushes/Tree_Emerald_1.png",
	"tree2": "Trees and Bushes/Tree_Emerald_2.png",
	"tree3": "Trees and Bushes/Tree_Emerald_3.png",
	"tree4": "Trees and Bushes/Tree_Emerald_4.png",
	"bush1": "Trees and Bushes/Bush_Emerald_1.png",
	"bush2": "Trees and Bushes/Bush_Emerald_2.png",
	"bush3": "Trees and Bushes/Bush_Emerald_3.png",
	"sign1": "Props/Sign_1.png",
	"sign2": "Props/Sign_2.png",
	"barrel": "Props/Barrel_Small_Empty.png",
	"bench1": "Props/Bench_1.png",
	"bench3": "Props/Bench_3.png",
	"bulletin_board": "Props/BulletinBoard_1.png",
	"crate": "Props/Crate_Medium_Closed.png",
	"haystack": "Props/HayStack_2.png",
	"lamppost": "Props/LampPost_3.png",
	"sack": "Props/Sack_3.png",
	"banner": "Props/Banner_Stick_1_Purple.png",
	"table": "Props/Table_Medium_1.png",
	"plant": "Props/Plant_2.png",
	"chopped_tree": "Props/Chopped_Tree_1.png",
}

# Default collision sizes per entity type
const BUILDING_COLLISION := {
	"house1": Vector2(80, 40),
	"house2": Vector2(140, 50),
	"house3": Vector2(80, 40),
	"house4": Vector2(80, 40),
	"well": Vector2(30, 20),
	"gate": Vector2(80, 40),
}

const TREE_COLLISION := Vector2(24, 16)
const BUSH_COLLISION := Vector2(16, 12)

const PROP_COLLISION := {
	"sign1": Vector2(16, 14),
	"sign2": Vector2(16, 14),
	"barrel": Vector2(14, 14),
	"bench1": Vector2(12, 12),
	"bench3": Vector2(12, 12),
	"bulletin_board": Vector2(20, 16),
	"crate": Vector2(16, 14),
	"haystack": Vector2(20, 14),
	"lamppost": Vector2(10, 10),
	"sack": Vector2(12, 12),
	"banner": Vector2(10, 10),
	"table": Vector2(16, 14),
	"plant": Vector2(10, 10),
	"chopped_tree": Vector2(20, 12),
}

var _tex_cache: Dictionary = {}
```

Add sprite loading and object placement methods:

```gdscript
func _load_texture(res_path: String) -> Texture2D:
	var tex = load(res_path)
	if tex == null:
		push_warning("[MapLoader] Failed to load texture: %s" % res_path)
	return tex


func _get_sprite_tex(key: String) -> Texture2D:
	if _tex_cache.has(key):
		return _tex_cache[key]
	if not SPRITE_PATHS.has(key):
		push_warning("[MapLoader] Unknown sprite key: %s" % key)
		return null
	var path: String = SPRITE_DIR + SPRITE_PATHS[key]
	var tex := _load_texture(path)
	if tex:
		_tex_cache[key] = tex
	return tex


func _setup_sprite_object(node: Node, sprite_key: String, collision_size: Vector2) -> void:
	## Create a visible sprite + StaticBody2D at the entity position.
	var tex := _get_sprite_tex(sprite_key)
	if not tex:
		return

	var sprite := Sprite2D.new()
	sprite.texture = tex
	sprite.position = node.position
	# Anchor at bottom center for natural Y-sort layering
	sprite.offset = Vector2(0, -tex.get_height() / 2.0)
	sprite.z_index = int(node.position.y)
	add_child(sprite)

	if collision_size != Vector2.ZERO:
		var body := StaticBody2D.new()
		body.position = node.position
		var shape := CollisionShape2D.new()
		var rect := RectangleShape2D.new()
		rect.size = collision_size
		shape.shape = rect
		shape.position = Vector2(0, -collision_size.y / 2.0)
		body.add_child(shape)
		add_child(body)
```

Update `_process_entities()`:

```gdscript
func _process_entities() -> void:
	for node in _get_all_children(_level_instance):
		var entity_type := _get_entity_type(node)
		match entity_type:
			"EncounterZone":
				_setup_encounter_zone(node)
			"Building":
				var key: String = _get_entity_field(node, "sprite_key", "house1")
				var col: Vector2 = BUILDING_COLLISION.get(key, Vector2(80, 40))
				_setup_sprite_object(node, key, col)
			"Tree":
				var key: String = _get_entity_field(node, "variant", "tree1")
				_setup_sprite_object(node, key, TREE_COLLISION)
			"Bush":
				var key: String = _get_entity_field(node, "variant", "bush1")
				_setup_sprite_object(node, key, BUSH_COLLISION)
			"Prop":
				var key: String = _get_entity_field(node, "sprite_key", "barrel")
				var col: Vector2 = PROP_COLLISION.get(key, Vector2(14, 14))
				_setup_sprite_object(node, key, col)
```

- [ ] **Step 4: Test object rendering**

Run the test scene. Verify:
- Each object type renders at the correct position
- Sprites are anchored at bottom-center (natural depth sorting)
- Collision prevents the player from walking through objects
- Y-sorting works (objects further down screen render in front)

- [ ] **Step 5: Commit**

```bash
git add scripts/overworld/map_loader.gd maps/
git commit -m "feat: map loader places buildings, trees, bushes, and props from LDtk entities"
```

---

### Task 6: Add Entity Processing — NPCs

**Files:**
- Modify: `scripts/overworld/map_loader.gd`
- Modify: `maps/monsterquest.ldtk` (add NPC entity definition + test placement)

- [ ] **Step 1: Define NPC entity in LDtk**

In LDtk, create entity definition:
- Name: `NPC`
- Custom fields: `npc_id` (String) — matches the `dialogue_id` in NPC JSON files

- [ ] **Step 2: Place a test NPC in TestRoom**

Place an NPC entity on the NPCs layer. Set `npc_id` to `"rowan"` (exists in `data/npcs/village.json`). Save.

- [ ] **Step 3: Add NPC loading to map_loader.gd**

Add NPC lookup and creation methods:

```gdscript
## Cache of loaded NPC data: dialogue_id -> entry dict
var _npc_lookup: Dictionary = {}

## Known NPC data files. Hardcoded to avoid DirAccess issues in exported builds.
## Update this list when adding new NPC JSON files.
const NPC_FILES := [
	"res://data/npcs/village.json",
	"res://data/npcs/route_2.json",
	"res://data/npcs/route_3.json",
]


func _build_npc_lookup() -> void:
	## Load all NPC JSON files and build a lookup by dialogue_id.
	for path in NPC_FILES:
		if not FileAccess.file_exists(path):
			push_warning("[MapLoader] NPC file not found: %s" % path)
			continue
		var file := FileAccess.open(path, FileAccess.READ)
		if not file:
			continue
		var json := JSON.new()
		if json.parse(file.get_as_text()) == OK and json.data is Array:
			for entry in json.data:
				if entry is Dictionary and entry.has("dialogue_id"):
					_npc_lookup[entry["dialogue_id"]] = entry


func _setup_npc(node: Node) -> void:
	## Create a functional NPC from an LDtk NPC entity.
	var npc_id: String = _get_entity_field(node, "npc_id", "")
	if npc_id == "":
		push_warning("[MapLoader] NPC entity at %s has no npc_id" % str(node.position))
		return

	if not _npc_lookup.has(npc_id):
		push_warning("[MapLoader] NPC npc_id '%s' not found in data/npcs/" % npc_id)
		return

	var entry: Dictionary = _npc_lookup[npc_id]

	# Apply conditional visibility checks
	if not entry.get("enabled", true):
		return
	var hide_flag: String = entry.get("hide_if_flag", "")
	if hide_flag != "" and GameManager.get_flag(hide_flag):
		return
	var show_flag: String = entry.get("show_if_flag", "")
	if show_flag != "" and not GameManager.get_flag(show_flag):
		return

	var npc_name: String = entry.get("name", "")
	var dialogue_id: String = entry.get("dialogue_id", "")

	if npc_name == "" or dialogue_id == "":
		push_warning("[MapLoader] NPC entry missing name or dialogue_id for npc_id: %s" % npc_id)
		return

	# Build extras dict (all keys except loader-consumed ones)
	const LOADER_KEYS := ["name", "dialogue_id", "tile_x", "tile_y",
						  "enabled", "hide_if_flag", "show_if_flag"]
	var extras := {}
	for key in entry:
		if key not in LOADER_KEYS:
			extras[key] = entry[key]

	# Use the LDtk entity position instead of tile_x/tile_y from JSON
	_create_npc(npc_name, dialogue_id, node.position, extras)


func _create_npc(npc_name: String, dialogue_id: String, pixel_pos: Vector2, extras: Dictionary = {}) -> void:
	## Instantiate a fully functional NPC node.
	## Mirrors the logic from map_builder.gd _create_npc but takes pixel position directly.
	var npc := CharacterBody2D.new()
	npc.name = npc_name.replace(" ", "")
	npc.position = pixel_pos

	var script := load("res://scripts/overworld/npc.gd")
	if script:
		npc.set_script(script)
		npc.set("npc_name", npc_name)
		npc.set("dialogue_id", dialogue_id)
		for key in extras:
			npc.set(key, extras[key])

	# AnimatedSprite2D (required by npc.gd)
	var anim_sprite := AnimatedSprite2D.new()
	anim_sprite.name = "AnimatedSprite2D"
	npc.add_child(anim_sprite)

	# SightRay (required by npc.gd)
	var sight_ray := RayCast2D.new()
	sight_ray.name = "SightRay"
	sight_ray.target_position = Vector2(0, 64)
	npc.add_child(sight_ray)

	# Load sprite from dialogue data
	var npc_data: Dictionary = DialogueManager.get_dialogue_data(dialogue_id)
	var sprite_path: String = npc_data.get("sprite", "")
	var loaded_tex: Texture2D = null
	var sprite_loaded := false
	if sprite_path != "":
		loaded_tex = _load_texture(sprite_path)
		if loaded_tex:
			var npc_sprite := Sprite2D.new()
			npc_sprite.name = "NPCSprite"
			npc_sprite.texture = loaded_tex
			npc_sprite.offset = Vector2(0, -loaded_tex.get_height() / 2.0)
			npc_sprite.z_index = 1
			npc.add_child(npc_sprite)
			sprite_loaded = true

	if not sprite_loaded:
		var placeholder := ColorRect.new()
		placeholder.name = "Placeholder"
		placeholder.size = Vector2(12, 12)
		placeholder.position = Vector2(-6, -6)
		placeholder.color = Color(0.5, 0.5, 0.5)
		npc.add_child(placeholder)

	# Collision
	var col_w := 14.0
	var col_h := 12.0
	if loaded_tex:
		col_w = clampf(float(loaded_tex.get_width()), 10.0, 32.0)
	var col := CollisionShape2D.new()
	var rect := RectangleShape2D.new()
	rect.size = Vector2(col_w, col_h)
	col.position = Vector2(0, -col_h / 2.0)
	col.shape = rect
	npc.add_child(col)

	add_child(npc)
	npc.add_to_group("npc")
```

Update `_process_entities()` to handle NPCs and build lookup first:

```gdscript
func _process_entities() -> void:
	_build_npc_lookup()
	for node in _get_all_children(_level_instance):
		var entity_type := _get_entity_type(node)
		match entity_type:
			"EncounterZone":
				_setup_encounter_zone(node)
			"Building":
				var key: String = _get_entity_field(node, "sprite_key", "house1")
				var col: Vector2 = BUILDING_COLLISION.get(key, Vector2(80, 40))
				_setup_sprite_object(node, key, col)
			"Tree":
				var key: String = _get_entity_field(node, "variant", "tree1")
				_setup_sprite_object(node, key, TREE_COLLISION)
			"Bush":
				var key: String = _get_entity_field(node, "variant", "bush1")
				_setup_sprite_object(node, key, BUSH_COLLISION)
			"Prop":
				var key: String = _get_entity_field(node, "sprite_key", "barrel")
				var col: Vector2 = PROP_COLLISION.get(key, Vector2(14, 14))
				_setup_sprite_object(node, key, col)
			"NPC":
				_setup_npc(node)
```

- [ ] **Step 4: Test NPC functionality**

Run the test scene. Verify:
- Rowan appears at the LDtk-placed position
- Walking up and interacting triggers dialogue
- NPC sprite or placeholder renders correctly
- NPC greet sound plays on proximity

- [ ] **Step 5: Commit**

```bash
git add scripts/overworld/map_loader.gd maps/
git commit -m "feat: map loader creates NPCs from LDtk entities with full behavioral data"
```

---

### Task 7: Add Remaining Entity Types — Wall, MapTransition, SpawnPoint

**Files:**
- Modify: `scripts/overworld/map_loader.gd`
- Modify: `maps/monsterquest.ldtk` (add entity definitions)

- [ ] **Step 1: Define remaining entities in LDtk**

**Wall:**
- Resizable entity (no custom fields)
- Invisible — just a collision barrier

**MapTransition:**
- Resizable entity
- Custom fields: `target_map` (String), `target_spawn` (String)

**SpawnPoint:**
- Fixed-size entity
- Custom fields: `spawn_id` (String)

- [ ] **Step 2: Add Wall processing to map_loader.gd**

```gdscript
func _setup_wall(node: Node) -> void:
	## Create an invisible collision wall from an LDtk Wall entity.
	var wall_size: Vector2 = _get_entity_size(node)
	var body := StaticBody2D.new()
	body.position = node.position
	var col := CollisionShape2D.new()
	var rect := RectangleShape2D.new()
	rect.size = wall_size
	col.shape = rect
	body.add_child(col)
	add_child(body)
```

- [ ] **Step 3: Add SpawnPoint processing**

```gdscript
var _spawn_points: Dictionary = {}  # spawn_id -> Vector2 position


func _setup_spawn_point(node: Node) -> void:
	var spawn_id: String = _get_entity_field(node, "spawn_id", "")
	if spawn_id == "":
		push_warning("[MapLoader] SpawnPoint at %s has no spawn_id" % str(node.position))
		return
	_spawn_points[spawn_id] = node.position


func get_spawn_position(spawn_id: String) -> Vector2:
	## Get a spawn point position by ID. Returns Vector2.ZERO if not found.
	if _spawn_points.has(spawn_id):
		return _spawn_points[spawn_id]
	push_warning("[MapLoader] Unknown spawn_id: %s" % spawn_id)
	return Vector2.ZERO
```

- [ ] **Step 4: Add MapTransition processing**

Create `scripts/overworld/map_transition.gd`:

```gdscript
extends Area2D
## Triggers a map transition when the player enters.
## Includes a brief fade-to-black for visual polish.

@export var target_map: String = ""
@export var target_spawn: String = ""

var _transitioning := false


func _ready() -> void:
	# Ensure we detect the player (collision layer 1)
	collision_layer = 0
	collision_mask = 1
	body_entered.connect(_on_body_entered)


func _on_body_entered(body: Node2D) -> void:
	if body.is_in_group("player") and not _transitioning:
		_transitioning = true
		_transition()


func _transition() -> void:
	if target_map == "" or target_spawn == "":
		push_warning("[MapTransition] Missing target_map or target_spawn")
		_transitioning = false
		return

	# Brief fade to black
	var fade := ColorRect.new()
	fade.color = Color(0, 0, 0, 0)
	fade.size = Vector2(960, 640)  # Match game window size
	fade.z_index = 100
	var canvas := CanvasLayer.new()
	canvas.layer = 100
	canvas.add_child(fade)
	get_tree().current_scene.add_child(canvas)

	# Fade in (0 -> 1 alpha over 0.3s)
	var tween := create_tween()
	tween.tween_property(fade, "color:a", 1.0, 0.3)
	await tween.finished

	# Load the new map
	var map_loader := _find_map_loader()
	if map_loader:
		map_loader.transition_to(target_map, target_spawn)
	else:
		push_error("[MapTransition] Could not find MapLoader in scene tree")

	# Fade out (1 -> 0 alpha over 0.3s)
	var tween_out := create_tween()
	tween_out.tween_property(fade, "color:a", 0.0, 0.3)
	await tween_out.finished
	canvas.queue_free()


func _find_map_loader() -> Node:
	## Walk up the tree to find the MapLoader node.
	var node := get_parent()
	while node:
		if node.has_method("transition_to"):
			return node
		node = node.get_parent()
	return null
```

Add to `map_loader.gd`:

```gdscript
func _setup_map_transition(node: Node) -> void:
	var target_map: String = _get_entity_field(node, "target_map", "")
	var target_spawn: String = _get_entity_field(node, "target_spawn", "")

	if target_map == "" or target_spawn == "":
		push_warning("[MapLoader] MapTransition at %s missing target_map or target_spawn" % str(node.position))

	# Validate target exists (will be a level name in the LDtk project)
	# This can't be fully validated until all levels exist — just log for now

	var area := Area2D.new()
	area.name = node.name + "_transition"
	var script := load("res://scripts/overworld/map_transition.gd")
	if script:
		area.set_script(script)
		area.set("target_map", target_map)
		area.set("target_spawn", target_spawn)

	var entity_size: Vector2 = _get_entity_size(node)
	var shape := CollisionShape2D.new()
	var rect := RectangleShape2D.new()
	rect.size = entity_size
	shape.shape = rect
	area.add_child(shape)

	area.position = node.position
	add_child(area)


func transition_to(level_name: String, spawn_id: String) -> void:
	## Load a new level and place the player at the given spawn point.
	## The level scene path is derived from the LDtk project structure.
	# Determine the scene path — adjust based on importer output
	var scene_path := "res://maps/monsterquest/%s.tscn" % level_name

	load_level(scene_path)

	# Move player to spawn point
	var player := get_parent().get_node_or_null("Player")
	if player and _spawn_points.has(spawn_id):
		player.position = _spawn_points[spawn_id]
	elif player:
		push_warning("[MapLoader] Spawn point '%s' not found in level '%s'" % [spawn_id, level_name])
```

- [ ] **Step 5: Update _process_entities() with all entity types**

```gdscript
func _process_entities() -> void:
	_build_npc_lookup()
	# Process spawn points first so they're available for transitions
	for node in _get_all_children(_level_instance):
		var entity_type := _get_entity_type(node)
		if entity_type == "SpawnPoint":
			_setup_spawn_point(node)

	for node in _get_all_children(_level_instance):
		var entity_type := _get_entity_type(node)
		match entity_type:
			"EncounterZone":
				_setup_encounter_zone(node)
			"Building":
				var key: String = _get_entity_field(node, "sprite_key", "house1")
				var col_size: Vector2 = BUILDING_COLLISION.get(key, Vector2(80, 40))
				_setup_sprite_object(node, key, col_size)
			"Tree":
				var key: String = _get_entity_field(node, "variant", "tree1")
				_setup_sprite_object(node, key, TREE_COLLISION)
			"Bush":
				var key: String = _get_entity_field(node, "variant", "bush1")
				_setup_sprite_object(node, key, BUSH_COLLISION)
			"Prop":
				var key: String = _get_entity_field(node, "sprite_key", "barrel")
				var col_size: Vector2 = PROP_COLLISION.get(key, Vector2(14, 14))
				_setup_sprite_object(node, key, col_size)
			"NPC":
				_setup_npc(node)
			"Wall":
				_setup_wall(node)
			"MapTransition":
				_setup_map_transition(node)
			# SpawnPoint already processed above
```

- [ ] **Step 6: Test all entity types**

Place test instances of Wall, SpawnPoint, and MapTransition in the TestRoom. Run the scene and verify:
- Wall entities block player movement
- SpawnPoints are registered (check with a print statement)
- MapTransition areas are created (full transition testing comes in Phase 3)

- [ ] **Step 7: Commit**

```bash
git add scripts/overworld/map_loader.gd scripts/overworld/map_transition.gd maps/
git commit -m "feat: map loader handles walls, spawn points, and map transitions"
```

**End of Chunk 1. At this point, the full LDtk → Godot pipeline is working with a test map. All entity types are supported. Phase 1 (Proof of Concept) is complete.**

---

## Chunk 2: Village Recreation & Route Migration (Phases 2-4)

### Task 8: Recreate Village Map in LDtk

**Files:**
- Modify: `maps/monsterquest.ldtk` (add Village level)

This task is done primarily in the LDtk application, using `map_builder.gd` as reference for positions.

- [ ] **Step 1: Create Village level in LDtk**

In LDtk, create a new level: "Village" (40 tiles wide × 30 tiles tall = 640 × 480 pixels).

This matches the village portion of the current map (columns 0-39, rows 0-29).

- [ ] **Step 2: Paint Ground layer**

Fill the entire Ground layer with grass (IntGrid value 1). The auto-tile rules should produce random grass variations.

- [ ] **Step 3: Paint Roads layer**

Using `_define_road_layout()` as reference (lines 113-148 of `map_builder.gd`), paint roads:
- Main vertical road: columns 19-20, rows 4-27
- Horizontal road: columns 10-28, rows 12-13
- Village plaza: columns 18-21, rows 11-14
- Western path: columns 12-19, rows 7-8
- Eastern path: columns 20-27, rows 7-8

Only paint the village portion (rows 0-29). Route roads will be in separate levels.

- [ ] **Step 4: Place Building entities**

Using `_place_buildings()` (lines 299-307) as reference:
- house1 at tile (8, 6)
- house3 at tile (28, 6)
- house2 at tile (8, 16)
- house4 at tile (29, 16)
- well at tile (20, 10)

Place on the Objects layer. Set `sprite_key` for each.

- [ ] **Step 5: Place Tree and Bush entities**

Using `_place_trees()` (lines 311-371) as reference. Place trees and bushes on the Objects layer at the same tile positions.

Key areas:
- Top border trees (every 2 tiles along row 1, row 3 where x < 8 or x > 32)
- Village south boundary at row 29 (with gap at columns 18-20 for exit)
- Village east boundary at columns 39-41 (rows 2-28, every 2 tiles)
- Left border trees (columns 1, 3)
- Interior scattered trees and bushes at the listed positions

- [ ] **Step 6: Place Prop entities**

Using `_place_props()` (lines 375-398) as reference:
- sign1 at (18, 4)
- bulletin_board at (22, 10)
- barrels at (5, 16) and (6, 17)
- crates at (12, 6) and (32, 6)
- bench1 at (17, 11)
- lampposts at (21, 7) and (18, 14)
- haystack at (13, 16)

- [ ] **Step 7: Place EncounterZone entities**

Using `_place_encounter_areas()` (lines 402-406) as reference:
- west_grass: position (5, 21), size 8×5 tiles, encounter_table_id = "route_1"
- east_grass: position (27, 21), size 8×5 tiles, encounter_table_id = "route_1"

Also paint tall-grass tiles on the Ground layer in these areas for the visual indicator.

- [ ] **Step 8: Place NPC entities**

Place NPC entities on the NPCs layer for each NPC in `data/npcs/village.json`:
- rowan at (16, 4)
- militia_trainer at (7, 20)
- hedge_witch at (28, 14)
- creature_handler at (14, 24)
- village_guard at (19, 5)
- old_scholar at (23, 10)
- tavern_keeper at (10, 18)
- mysterious_stranger at (34, 18)
- elara at (13, 9)
- sylwen at (22, 17)
- village_merchant at (25, 11)
- mischievous_fairy at (15, 14)
- aqua_monk at (8, 12)
- zacharias at (20, 25)
- mog at (20, 20)
- alexia_ranger at (30, 8)

Set each entity's `npc_id` to the corresponding `dialogue_id`.

Note: LDtk positions are in pixels. Tile (x, y) → pixel position (x*16 + 8, y*16 + 8) for center of tile.

- [ ] **Step 9: Place SpawnPoints**

Add spawn points for map entry:
- "from_route2" at approximately (19, 28) — south village exit, matching where the road leaves
- "default" at (20, 12) — center of village, default starting position

- [ ] **Step 10: Place MapTransition at south exit**

Place a MapTransition entity at the south edge of the village (spanning the road gap at columns 18-20, row 29):
- `target_map` = "Route_2"
- `target_spawn` = "from_village"

- [ ] **Step 11: Place Wall entities for east boundary**

Place a Wall entity along the east village boundary (column 40, rows 0-29) to block access to Route 3 from the village. Size: 32 × 480 pixels.

- [ ] **Step 12: Save and verify import**

Save in LDtk. Switch to Godot and verify the Village level imports correctly.

- [ ] **Step 13: Commit**

```bash
git add maps/
git commit -m "feat: recreate Village map in LDtk with all objects, NPCs, and zones"
```

---

### Task 9: Test Village with Map Loader

**Files:**
- Modify: `scenes/overworld/ldtk_test.tscn` (point to Village level)

- [ ] **Step 1: Update test scene to load Village**

Change the MapLoader's `level_scene_path` to point to the Village level scene.

- [ ] **Step 2: Set player start position**

Set the Player position to match the "default" spawn point: approximately `Vector2(320, 192)` (same as the current overworld.tscn).

- [ ] **Step 3: Full playtest**

Run the scene. Walk the entire village and verify:
- All buildings, trees, bushes, props render in correct positions
- All NPCs are present and interactable
- Encounter zones trigger battles
- Collision works on all objects
- Camera limits match the village bounds
- Border walls prevent leaving the map (except the south exit)
- Y-sorting is correct (objects overlap naturally)
- Conditional NPCs respect flags (e.g., Mog, Zacharias hide/show correctly)

- [ ] **Step 4: Fix any position/rendering issues**

Adjust entity positions in LDtk if anything is off. Re-save and re-test.

- [ ] **Step 5: Commit fixes**

```bash
git add maps/ scripts/
git commit -m "fix: adjust Village map positions for visual parity with original"
```

---

### Task 10: Recreate Route 2 in LDtk

**Files:**
- Modify: `maps/monsterquest.ldtk` (add Route_2 level)

- [ ] **Step 1: Create Route_2 level**

In LDtk, create level "Route_2" (40 tiles wide × 30 tiles tall = 640 × 480 pixels).
This covers the current rows 30-59, columns 0-39.

- [ ] **Step 2: Paint Ground and Roads**

Fill ground with grass. Paint the central road (columns 19-20, full height).
Paint the Route 3 branch road (columns 21+ at row 13-14, heading east — but this road exits the level to the east).

- [ ] **Step 3: Place objects from _build_route_2()**

Using `_place_route2_*` functions as reference:
- sign2 at (21, 1) — relative to this level (was row 31 in the combined map, now row 1)
- Trees, bushes, and props at adjusted positions (subtract 30 from all original Y values)
- Encounter zones: route2_west (4, 6, 10×9), route2_east (26, 6, 10×9), route2_south (9, 20, 8×6) — all with encounter_table_id "route_2"

- [ ] **Step 4: Place NPC — Grix**

NPC entity with `npc_id` = "grix" at pixel position for tile (19, 23) — original was (19, 53), subtract 30.

- [ ] **Step 5: Place SpawnPoints and MapTransitions**

SpawnPoints:
- "from_village" at (19, 1) — north entry from village
- "from_route3" at (39, 13) — east entry from Route 3

MapTransitions:
- North edge transition: target_map = "Village", target_spawn = "from_route2"
- East edge transition: target_map = "Route_3", target_spawn = "from_route2"

- [ ] **Step 6: Save, import, and test**

Run with the loader pointing to Route_2. Verify all elements match the original.

- [ ] **Step 7: Commit**

```bash
git add maps/
git commit -m "feat: recreate Route 2 in LDtk"
```

---

### Task 11: Recreate Route 3 in LDtk

**Files:**
- Modify: `maps/monsterquest.ldtk` (add Route_3 level)

- [ ] **Step 1: Create Route_3 level**

In LDtk, create level "Route_3" (40 tiles wide × 30 tiles tall = 640 × 480 pixels).
This covers the current rows 30-59, columns 40-79.

- [ ] **Step 2: Paint Ground and Roads**

Fill ground with grass. Paint the horizontal road from the west entry (columns 0+, rows 13-14 — was rows 43-44, columns 40-79 in the combined map).

- [ ] **Step 3: Place objects from _build_route_3()**

Using `_place_route3_*` functions as reference — subtract 40 from X and 30 from Y for all positions:
- Encounter zones: route3_north (4, 2, 10×9), route3_south (20, 17, 10×8), route3_far (4, 20, 8×6) — all with encounter_table_id "route_1"
- Trees, bushes, and props at adjusted positions
- sign1 at (2, 13)

- [ ] **Step 4: Place NPCs — Skrag, Urk, Zog, Morginson**

NPC entities from `data/npcs/route_3.json` — adjust positions (subtract 40 from X, 30 from Y):
- skrag: npc_id "skrag" at tile (8, 14)
- urk: npc_id "urk" at tile (11, 4)
- zog: npc_id "zog" at tile (24, 21)
- morginson: npc_id "morginson" at tile (28, 14)

- [ ] **Step 5: Place SpawnPoints and MapTransitions**

SpawnPoints:
- "from_route2" at (1, 13) — west entry from Route 2

MapTransitions:
- West edge: target_map = "Route_2", target_spawn = "from_route3"

- [ ] **Step 6: Save, import, and test**

- [ ] **Step 7: Commit**

```bash
git add maps/
git commit -m "feat: recreate Route 3 in LDtk"
```

---

### Task 12: Integration Test — Full Map Traversal

**Files:**
- Modify: `scenes/overworld/ldtk_test.tscn`

- [ ] **Step 1: Test full traversal**

Start in Village. Walk south to Route 2 transition. Verify:
- Transition fires and loads Route 2
- Player appears at "from_village" spawn point
- Route 2 is fully functional

Walk east to Route 3 transition. Verify the same.

Walk back west to Route 2, then north to Village. Verify round-trip works.

- [ ] **Step 2: Test all NPCs across all maps**

Interact with every NPC. Verify dialogue triggers correctly. Test rival battles.

- [ ] **Step 3: Test all encounters**

Walk through every encounter zone. Verify battles start with the correct creature tables.

- [ ] **Step 4: Fix any issues found**

- [ ] **Step 5: Commit**

```bash
git add maps/ scripts/
git commit -m "fix: integration fixes for full map traversal"
```

---

### Task 13: Replace Overworld Scene and Retire map_builder.gd

**Files:**
- Modify: `scenes/overworld/overworld.tscn` — swap MapBuilder for MapLoader
- Modify: `data/npcs/village.json` — remove tile_x/tile_y
- Modify: `data/npcs/route_2.json` — remove tile_x/tile_y
- Modify: `data/npcs/route_3.json` — remove tile_x/tile_y
- Delete: `scripts/overworld/map_builder.gd` (after confirming parity)

- [ ] **Step 1: Side-by-side comparison**

Run the original `overworld.tscn` and the LDtk `ldtk_test.tscn` side by side. Walk through both and confirm visual and gameplay parity.

- [ ] **Step 2: Check and update save/load system**

Examine the save/load code in `GameManager` (or wherever saves are handled). The save system now needs to store:
- `current_map`: which LDtk level the player is in (e.g. "Village", "Route_2")
- `player_position`: pixel position within that level (already stored, but was relative to a single 80x60 world)

If old save files exist with absolute positions from the single-world system, add a migration check: if `current_map` is missing from the save data, default to "Village" and use the saved position as-is (Village coordinates haven't changed). Log a warning for save migration.

- [ ] **Step 3: Update overworld.tscn**

Modify `scenes/overworld/overworld.tscn` to replace the MapBuilder node with MapLoader:
- Remove the MapBuilder node (script: map_builder.gd)
- Add a MapLoader node (script: map_loader.gd)
- Set `level_scene_path` to the Village level
- Remove TestBattleTrigger node if no longer needed

- [ ] **Step 4: Remove tile_x/tile_y from NPC JSON files**

Remove `tile_x` and `tile_y` fields from every entry in:
- `data/npcs/village.json`
- `data/npcs/route_2.json`
- `data/npcs/route_3.json`

These positions now come from LDtk entities.

- [ ] **Step 5: Delete map_builder.gd**

Delete `scripts/overworld/map_builder.gd`. It's fully replaced by `map_loader.gd`.

The file's history is preserved in git for reference.

- [ ] **Step 6: Final playtest**

Run the updated `overworld.tscn`. Complete a full playthrough:
- Walk the village, interact with all NPCs
- Transition to Route 2, fight encounters, meet Grix
- Transition to Route 3, fight encounters, meet all bosses
- Transition back to Village
- Save and load game
- Verify all systems work

- [ ] **Step 7: Clean up test scene**

Delete `scenes/overworld/ldtk_test.tscn` — it was only for development.

- [ ] **Step 8: Commit**

```bash
git add scenes/overworld/overworld.tscn scripts/overworld/map_loader.gd data/npcs/ scripts/overworld/map_transition.gd
git rm scripts/overworld/map_builder.gd scenes/overworld/ldtk_test.tscn
git commit -m "feat: replace map_builder.gd with LDtk-based map_loader.gd

Completes migration to LDtk map editor. All maps (Village, Route 2,
Route 3) are now defined in LDtk and loaded at runtime via map_loader.gd.
NPC positions come from LDtk entities; tile_x/tile_y removed from JSON."
```

**End of Chunk 2. The migration is complete. New maps can now be created by opening LDtk, painting tiles, placing entities, and saving — no code changes needed.**
