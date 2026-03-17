# LDtk Map Editor Integration — Design Spec

## Problem

MonsterQuest's maps are entirely hardcoded in `map_builder.gd` (~1000+ lines). All tile placement, building positions, tree layouts, props, and encounter areas are defined in GDScript. Adding or modifying a map requires code changes, making it inaccessible to non-coders and slow to iterate on.

Only encounter tables (`data/maps/*.json`) and NPC data (`data/npcs/*.json`) are data-driven. The spatial layout — where everything physically goes — is procedural code.

## Solution

Adopt **LDtk (Level Designer Toolkit)** as an external visual map editor and build a Godot import/loading pipeline to replace the hardcoded map generation.

### Why LDtk

- Best-in-class WYSIWYG experience for 2D pixel-art games
- Auto-tiling (paint terrain, it picks correct edge/corner tiles automatically)
- Entity system with custom fields for placing game objects
- Non-coder friendly UI
- Exports to JSON — fits the project's data-driven architecture
- Free and open-source
- Active Godot 4 importer plugin available ([godot-ldtk-importer](https://github.com/heygleeson/godot-ldtk-importer))

### Alternatives Considered

- **Tiled**: Industry standard, mature, but less WYSIWYG and steeper learning curve for non-coders.
- **Custom web editor**: Maximum control, but weeks-to-months of development effort building an editor instead of the game.

## Architecture

### Data Flow

```
LDtk Editor → .ldtk JSON file → Importer Plugin → Godot Scene → Map Loader → Playable Map
```

Three components:

1. **LDtk (external app)** — visual map design. Tilesets, auto-tiling, entity placement with custom fields.
2. **LDtk Godot Importer Plugin** — community plugin that reads `.ldtk` files and produces Godot scenes with TileMapLayers and entity placeholder nodes.
3. **Custom Map Loader (GDScript)** — replaces `map_builder.gd`. Walks imported scene, wires up game logic on entity nodes.

### Separation of Concerns

- **LDtk** handles spatial data: where things are placed on the map.
- **Existing JSON files** handle behavioral data: encounter tables, NPC dialogue, quest data.
- **Map Loader** bridges the two: reads entity custom fields to look up the right JSON data.

## LDtk Project Structure

### Tilesets

- Import existing Fan-tasy Tileset PNGs (ground, road), or adopt a new tileset that works better with LDtk auto-tiling
- Define auto-tile rules for terrain edges/corners
- Grid size: 16x16 pixels

### Layers (bottom to top)

| # | Layer | Type | Purpose |
|---|-------|------|---------|
| 1 | Ground | IntGrid + auto-tile | Grass variants, dirt, water |
| 2 | Roads | IntGrid + auto-tile | Paths and roads with auto-edges |
| 3 | Objects | Entity | Buildings, trees, props (collidable) |
| 4 | Zones | Entity | Encounter areas, map transitions, spawn points |
| 5 | NPCs | Entity | NPC placement |

### Entity Definitions

| Entity | Custom Fields | Purpose |
|--------|--------------|---------|
| **Building** | `sprite_key` (enum: house1, house2, house3, house4, well, gate) | Collidable structure |
| **Tree** | `variant` (enum: tree1, tree2, tree3, tree4) | Collidable vegetation |
| **Bush** | `variant` (enum: bush1, bush2, bush3) | Smaller collidable vegetation |
| **Prop** | `sprite_key` (enum: barrel, crate, bench1, bench3, sign1, sign2, lamppost, haystack, sack, table, plant, bulletin_board, banner, chopped_tree) | Decorative/collidable object |
| **EncounterZone** | `encounter_table_id` (string) | Battle trigger area (visual grass painted on tile layer) |
| **MapTransition** | `target_map` (string), `target_spawn` (string) | Connects maps at edges |
| **SpawnPoint** | `spawn_id` (string) | Player entry point on a map |
| **NPC** | `npc_id` (string) | Links to NPC JSON data by dialogue_id |
| **Wall** | _(no fields — size defined by entity bounds)_ | Invisible collision barrier |

## Godot Import & Loading

### Import Pipeline

The `.ldtk` file lives at `res://maps/monsterquest.ldtk`. The importer plugin auto-imports on file change, producing one Godot scene per LDtk level (e.g., Village, Route_2, Route_3).

**Importer handles:**
- TileMapLayers for ground and road (correct tiles already placed)
- Entity placeholder nodes at correct pixel coordinates
- Layer ordering and Y-sorting

### Map Loader (replaces map_builder.gd)

Walks the imported scene tree and wires up game logic:

| Entity Type | Loader Action |
|-------------|---------------|
| EncounterZone | Attach `grass_area.gd`, set `encounter_table_id`, create Area2D + collision shape from entity bounds. Visual grass is painted on a dedicated tile layer in LDtk (no more ColorRect overlay). |
| NPC | Look up NPC entry in `data/npcs/*.json` by matching `npc_id` to the entry's `dialogue_id`. Apply the same conditional logic as current `_load_npcs_from_file`: check `hide_if_flag`, `show_if_flag`, `enabled`. Attach `npc.gd`, configure all behavioral fields (quest, rival, merchant, line-of-sight, etc.). Position comes from LDtk entity; `tile_x`/`tile_y` in JSON become ignored. |
| Building | Load sprite from assets by `sprite_key`, create `StaticBody2D` + collision |
| Tree | Load tree sprite by `variant`, create `StaticBody2D` + collision |
| Bush | Load bush sprite by `variant`, create `StaticBody2D` + collision |
| Prop | Load prop sprite by `sprite_key`, create collision |
| MapTransition | Attach transition script, set `target_map` and `target_spawn` |
| SpawnPoint | Register in spawn point dictionary for map entry |
| Wall | Create invisible `StaticBody2D` + collision shape from entity bounds |

### NPC Data Flow

NPCs use a **single source of truth** for each concern:
- **Position**: LDtk entity placement (authoritative). The `tile_x`/`tile_y` fields in NPC JSON files are ignored by the Map Loader and should be removed in Phase 4.
- **Behavior**: NPC JSON files (authoritative). All quest, dialogue, rival, merchant, and visibility data stays in `data/npcs/*.json`.

The Map Loader resolves NPC entities as follows:
1. Read the `npc_id` custom field from the LDtk entity (e.g. `"rowan"`)
2. Scan all NPC JSON files (`data/npcs/*.json`) for the entry whose `dialogue_id` matches `npc_id`
3. Apply conditional visibility checks (`hide_if_flag`, `show_if_flag`, `enabled`) against GameManager story flags
4. If visible, instantiate the NPC node at the LDtk entity position and configure all behavioral fields

This approach uses `dialogue_id` as a stable string key rather than a fragile array index.

### Map Switching & Camera

The current game uses a single continuous 80x60 tile world. With LDtk, there are two options:

**Option chosen: Scene-based transitions.** Each LDtk level becomes its own Godot scene. `MapTransition` entities at map edges trigger scene changes with a brief fade transition. This is simpler to implement and scales better as more maps are added.

**Camera per scene:** The Map Loader sets camera limits based on the LDtk level's pixel dimensions (`level.pxWid`, `level.pxHei`). This replaces the current `_update_camera_limits()` function. Each scene gets its own camera bounds automatically.

**Map border collisions:** The Map Loader auto-generates invisible `StaticBody2D` collision walls at the four edges of each level, based on level dimensions. For internal barriers (e.g. blocking passage until a quest is complete), use `Wall` entities placed in LDtk.

## What Changes

### Removed
- `map_builder.gd` hardcoded placement functions: `_place_buildings()`, `_place_trees()`, `_place_props()`, `_place_encounter_areas()`, `_build_route_2()`, `_build_route_3()`
- Procedural tile generation code (road neighbor logic, random grass selection)
- Hardcoded map dimensions (`MAP_W`, `MAP_H`, `VILLAGE_W`)

### Unchanged
- `data/maps/*.json` — encounter tables
- `data/npcs/*.json` — NPC behavioral data (tile_x/tile_y fields ignored by Map Loader, removed in Phase 4)
- `grass_area.gd` — encounter trigger logic
- All game systems: battle, dialogue, save/load, audio
- All autoloads: GameManager, BattleManager, DataLoader, AudioManager, DialogueManager

### Added
- `.ldtk` project file and per-level data
- LDtk Godot importer plugin (addons/)
- `map_loader.gd` — new script replacing `map_builder.gd`
- Map transition system for multi-scene maps

## Migration Strategy

### Phase 1 — Setup & Proof of Concept (Spike)
- Install LDtk and Godot importer plugin
- Create LDtk project with existing tilesets
- Build one small test map (room with grass, trees, one NPC)
- Write minimal Map Loader
- **Validate importer plugin capabilities:** (a) how IntGrid auto-tile layers import (as TileMapLayer?), (b) how entity custom fields are exposed in the Godot scene tree, (c) compatibility with the project's Godot 4.6.1 version
- Validate full pipeline end-to-end — this phase is a spike; if the importer has blocking limitations, evaluate alternatives before proceeding

### Phase 2 — Recreate the Village
- Rebuild Village in LDtk matching current layout
- Define all entity types with custom fields
- Flesh out Map Loader for all entity types
- Achieve feature parity with current `map_builder.gd` for the Village

### Phase 3 — Recreate Routes 2 & 3
- Build Route 2 and Route 3 as separate LDtk levels
- Implement MapTransition entities connecting maps
- Add SpawnPoints for map entry/exit

### Phase 4 — Retire map_builder.gd
- Remove old procedural generation code
- Remove `tile_x`/`tile_y` fields from NPC JSON files (LDtk is now the single source of truth for position)
- Update overworld scene to load starting map via new system

### Phase 5 — New Content
- Creating new maps is now: open LDtk, paint, save
- No code changes needed for new maps

Each phase is independently testable. The old `map_builder.gd` stays functional until Phase 4.

## Testing Strategy

### Manual Smoke Test (per phase)
- Launch game, walk around, talk to NPCs, trigger encounters
- Verify visual fidelity matches LDtk preview

### Runtime Validation (in Map Loader)
- On map load, validate every `encounter_table_id` exists in `data/maps/`
- Validate every NPC entity's `npc_id` resolves to a matching `dialogue_id` in `data/npcs/`
- Validate every MapTransition's `target_map` and `target_spawn` resolve to real levels/spawn points
- Log warnings for unresolved references (don't crash)

### Regression Guard
- Side-by-side playthrough of old vs new before retiring `map_builder.gd`
- Keep `map_builder.gd` on a branch as reference after removal

## Version Control

The `.ldtk` project file is a large JSON blob. To keep diffs manageable:
- Enable LDtk's "Save levels to separate files" option — each level gets its own `.ldtkl` file
- Commit `.ldtk` and `.ldtkl` files directly to git (they're text/JSON, not binary)
- Add `*.ldtk linguist-language=JSON` to `.gitattributes` for better GitHub diff rendering
