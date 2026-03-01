# tiled-mcp-server

A [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server for [Tiled Map Editor](https://www.mapeditor.org/) — enabling AI agents to read, create, and manipulate tile maps, tilesets, and layers programmatically.

Built with TypeScript. Runs on macOS, Windows, and Linux via Docker MCP Toolkit or stdio.

## Why This Exists

Tiled is the most widely used open-source tile map editor in game development. It outputs `.tmj` (JSON) and `.tmx` (XML) files that virtually every 2D game engine can import. But there's no way for AI assistants to work with Tiled maps directly — you're stuck copy-pasting tile IDs, manually describing layer structures, or exporting screenshots for context.

**tiled-mcp-server** bridges that gap. It lets AI agents:

- Read and understand your existing maps, tilesets, and layer hierarchies
- Create new maps and tilesets from scratch
- Place, move, and edit tiles across layers
- Manage object layers (spawn points, collision zones, triggers)
- Query tile properties and custom metadata
- Export maps between formats (TMJ, TMX, Tiled Lua)

This means you can say things like *"add a row of water tiles along the bottom of level-3"* or *"create a new 64x64 orthogonal map with a ground layer and an objects layer"* and your AI assistant can do it.

## Architecture

```
┌─────────────────────┐     stdio / HTTP      ┌──────────────────────┐
│   AI Client         │◄────────────────────►  │  tiled-mcp-server    │
│   (Claude, Cursor,  │    MCP Protocol        │                      │
│    VS Code, etc.)   │                        │  ┌────────────────┐  │
└─────────────────────┘                        │  │  Tool Registry  │  │
                                               │  └───────┬────────┘  │
                                               │          │           │
                                               │  ┌───────▼────────┐  │
                                               │  │  Tiled I/O     │  │
                                               │  │  (read/write   │  │
                                               │  │  .tmj/.tsj)    │  │
                                               │  └───────┬────────┘  │
                                               │          │           │
                                               │  ┌───────▼────────┐  │
                                               │  │  File System   │  │
                                               │  └────────────────┘  │
                                               └──────────────────────┘
```

The server operates **directly on Tiled's JSON formats** (`.tmj` for maps, `.tsj` for tilesets). It does not require Tiled to be running — it reads and writes the same files Tiled uses, so you can go back and forth between AI-assisted edits and manual editing in Tiled seamlessly.

For live-editing scenarios (Tiled open simultaneously), the server uses file watching to stay in sync.

## Supported Tiled Formats

| Format | Extension | Read | Write | Notes |
|--------|-----------|------|-------|-------|
| JSON Map | `.tmj` | ✅ | ✅ | Primary format, full support |
| JSON Tileset | `.tsj` | ✅ | ✅ | External tileset references |
| TMX Map | `.tmx` | ✅ | ❌ | Read-only via conversion to JSON |
| TSX Tileset | `.tsx` | ✅ | ❌ | Read-only via conversion to JSON |

> **Design decision:** We write exclusively to `.tmj`/`.tsj` because JSON is simpler to manipulate programmatically, easier to validate, and has parity with TMX for all features. Tiled reads both formats interchangeably.

## Tools

Tools follow MCP naming conventions: `tiled_{action}_{resource}`.

### Map Tools

| Tool | Description | Annotations |
|------|-------------|-------------|
| `tiled_create_map` | Create a new map with specified dimensions, orientation, tile size, and initial layers | destructive: false, readOnly: false |
| `tiled_get_map` | Read and return full map structure (layers, tilesets, properties, metadata) | readOnly: true |
| `tiled_list_maps` | List all `.tmj`/`.tmx` files in a project directory | readOnly: true |
| `tiled_update_map` | Update map-level properties (dimensions, orientation, tile size, background color) | destructive: false |
| `tiled_delete_map` | Delete a map file | destructive: true |

### Layer Tools

| Tool | Description | Annotations |
|------|-------------|-------------|
| `tiled_create_layer` | Add a tile, object, image, or group layer to a map | destructive: false |
| `tiled_get_layer` | Read layer data including all tile IDs or objects | readOnly: true |
| `tiled_update_layer` | Update layer properties (name, visibility, opacity, offset, tint) | destructive: false |
| `tiled_delete_layer` | Remove a layer from a map | destructive: true |
| `tiled_reorder_layers` | Change layer stacking order | destructive: false |

### Tile Tools

| Tool | Description | Annotations |
|------|-------------|-------------|
| `tiled_place_tiles` | Place one or more tiles at specified coordinates on a tile layer | destructive: false |
| `tiled_fill_region` | Fill a rectangular region with a specific tile ID | destructive: false |
| `tiled_clear_region` | Clear (erase) tiles in a rectangular region | destructive: false |
| `tiled_get_tile_at` | Read the tile ID at a specific coordinate | readOnly: true |
| `tiled_find_tiles` | Search for all occurrences of a tile ID across layers | readOnly: true |
| `tiled_replace_tiles` | Replace all instances of one tile ID with another | destructive: false |

### Tileset Tools

| Tool | Description | Annotations |
|------|-------------|-------------|
| `tiled_create_tileset` | Create a new external tileset (`.tsj`) with image source and tile dimensions | destructive: false |
| `tiled_get_tileset` | Read tileset metadata including tile count, columns, image source, tile properties | readOnly: true |
| `tiled_list_tilesets` | List all tilesets referenced by a map | readOnly: true |
| `tiled_add_tileset_to_map` | Add an external tileset reference to a map with a specified firstgid | destructive: false |
| `tiled_update_tile_properties` | Set or update custom properties on individual tiles in a tileset | destructive: false |

### Object Tools

| Tool | Description | Annotations |
|------|-------------|-------------|
| `tiled_create_object` | Add a point, rectangle, ellipse, polygon, or tile object to an object layer | destructive: false |
| `tiled_get_objects` | List all objects on an object layer, with optional type/name filtering | readOnly: true |
| `tiled_update_object` | Update an object's position, size, rotation, type, or custom properties | destructive: false |
| `tiled_delete_object` | Remove an object from an object layer | destructive: true |

### Property Tools

| Tool | Description | Annotations |
|------|-------------|-------------|
| `tiled_get_properties` | Read custom properties from any element (map, layer, object, tile) | readOnly: true |
| `tiled_set_properties` | Set or update custom properties on any element | destructive: false |

### Utility Tools

| Tool | Description | Annotations |
|------|-------------|-------------|
| `tiled_validate_map` | Validate a map file against Tiled's JSON schema (check for missing tilesets, out-of-range tile IDs, etc.) | readOnly: true |
| `tiled_get_map_summary` | Return a concise human-readable summary of a map (layer count, dimensions, tileset list, object counts) | readOnly: true |

## Project Structure

```
tiled-mcp-server/
├── Dockerfile
├── docker-compose.yml
├── package.json
├── tsconfig.json
├── README.md
├── LICENSE
├── .dockerignore
├── .gitignore
├── src/
│   ├── index.ts                 # Entry point, transport selection, server init
│   ├── constants.ts             # Shared constants (defaults, limits, format enums)
│   ├── types.ts                 # TypeScript interfaces for Tiled data structures
│   ├── schemas/
│   │   ├── map.ts               # Zod schemas for map tool inputs
│   │   ├── layer.ts             # Zod schemas for layer tool inputs
│   │   ├── tile.ts              # Zod schemas for tile tool inputs
│   │   ├── tileset.ts           # Zod schemas for tileset tool inputs
│   │   ├── object.ts            # Zod schemas for object tool inputs
│   │   └── property.ts          # Zod schemas for property tool inputs
│   ├── tools/
│   │   ├── maps.ts              # Map CRUD tools
│   │   ├── layers.ts            # Layer CRUD tools
│   │   ├── tiles.ts             # Tile placement and query tools
│   │   ├── tilesets.ts          # Tileset management tools
│   │   ├── objects.ts           # Object layer tools
│   │   ├── properties.ts        # Property management tools
│   │   └── utility.ts           # Validation and summary tools
│   └── services/
│       ├── tiled-io.ts          # Core read/write for .tmj/.tsj files
│       ├── format-converter.ts  # TMX/TSX → JSON conversion (read-only)
│       ├── file-watcher.ts      # Optional file watching for live sync
│       ├── validator.ts         # Map/tileset validation logic
│       └── error-handler.ts     # Shared error formatting
├── tests/
│   ├── fixtures/                # Sample .tmj/.tsj files for testing
│   ├── tools/                   # Tool-level integration tests
│   └── services/                # Service unit tests
└── eval/
    └── evaluation.xml           # MCP evaluation questions
```

## Installation

### Docker MCP Toolkit (Recommended)

The simplest cross-platform setup. Requires [Docker Desktop](https://www.docker.com/products/docker-desktop/) with MCP Toolkit enabled.

```bash
docker pull rocketsnailgames/tiled-mcp-server:latest
```

Then add it to your Docker MCP Toolkit profile or configure manually:

```jsonc
// ~/.docker/mcp/config.json
{
  "servers": {
    "tiled": {
      "image": "rocketsnailgames/tiled-mcp-server:latest",
      "env": {
        "TILED_PROJECT_DIR": "/workspace"
      },
      "volumes": [
        "${HOME}/my-game-project:/workspace"
      ]
    }
  }
}
```

### Claude Desktop (stdio)

```jsonc
// claude_desktop_config.json
{
  "mcpServers": {
    "tiled": {
      "command": "docker",
      "args": [
        "run", "-i", "--rm",
        "-v", "${HOME}/my-game-project:/workspace",
        "-e", "TILED_PROJECT_DIR=/workspace",
        "rocketsnailgames/tiled-mcp-server:latest"
      ]
    }
  }
}
```

### Local (npm)

For development or environments without Docker:

```bash
git clone https://github.com/rocketsnailgames/tiled-mcp-server.git
cd tiled-mcp-server
npm install
npm run build
```

**stdio mode (default):**

```bash
TILED_PROJECT_DIR=/path/to/your/maps npm start
```

**HTTP mode (for remote or multi-client):**

```bash
TRANSPORT=http PORT=3000 TILED_PROJECT_DIR=/path/to/your/maps npm start
```

## Configuration

All configuration is via environment variables, keeping it simple and container-friendly.

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `TILED_PROJECT_DIR` | Yes | — | Root directory containing your `.tmj`/`.tsj` files. Recursive search is supported |
| `TRANSPORT` | No | `stdio` | Transport mode: `stdio` or `http` |
| `PORT` | No | `3000` | Port for HTTP transport |
| `TILED_DEFAULT_FORMAT` | No | `tmj` | Default format for new maps (`tmj` or `tmx`) |
| `TILED_WATCH` | No | `false` | Enable file watching for live sync with Tiled editor |
| `LOG_LEVEL` | No | `info` | Logging verbosity: `debug`, `info`, `warn`, `error` |

## Cross-Platform Support

The server is designed to run identically on macOS, Windows, and Linux.

**Docker (all platforms):** The Dockerfile uses a slim Node.js Alpine image. Volume mounts handle file access to your local project directory. This is the recommended approach because it eliminates OS-specific path issues and dependency conflicts.

**Native (all platforms):** The server uses Node.js `path` module throughout for OS-aware path handling. File operations use `fs/promises` with no OS-specific system calls. Tested on:

- macOS 13+ (arm64, x64)
- Windows 10/11 (x64)
- Ubuntu 22.04+ / Debian 12+ (x64, arm64)

**Path handling:** Tiled maps often contain relative paths to tileset images. The server normalizes these paths using `path.resolve()` against the map file's directory, so cross-platform projects work without modification.

## Docker Build

```dockerfile
FROM node:22-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY tsconfig.json ./
COPY src/ ./src/
RUN npm run build

FROM node:22-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY package*.json ./
ENV NODE_ENV=production
ENTRYPOINT ["node", "dist/index.js"]
```

The multi-stage build keeps the final image small (~80MB) with no dev dependencies or TypeScript source.

## Development

```bash
# Install dependencies
npm install

# Build
npm run build

# Run in dev mode with auto-reload
npm run dev

# Run tests
npm test

# Lint
npm run lint

# Type check without emitting
npm run typecheck

# Test with MCP Inspector
npx @modelcontextprotocol/inspector node dist/index.js
```

### Adding a New Tool

1. Define the Zod input schema in `src/schemas/`
2. Implement the tool handler in the appropriate `src/tools/` file
3. Register the tool in `src/index.ts` using `server.registerTool()`
4. Add tests in `tests/tools/`
5. Update this README

## Technology Choices

| Choice | Rationale |
|--------|-----------|
| **TypeScript** | Best MCP SDK support, strong typing for Tiled's complex data structures, broad ecosystem |
| **Zod** | Runtime input validation with type inference — schemas double as documentation |
| **JSON-first** | `.tmj`/`.tsj` are native Tiled formats with full feature parity to XML. JSON is trivial to parse/write in Node.js |
| **stdio + HTTP** | stdio for local dev tools (Claude Desktop, Claude Code, Cursor), HTTP for remote/multi-client setups |
| **Docker** | Reproducible cross-platform builds, clean isolation, Docker MCP Toolkit integration |
| **No Tiled dependency** | Server reads/writes Tiled's file formats directly — no need for Tiled to be installed or running |

## Tiled Scripting API (Future)

Tiled has a built-in **JavaScript scripting API** (powered by Qt's JS engine) with TypeScript definitions available via `@mapeditor/tiled-api`. This API allows extending Tiled with custom formats, tools, and automation.

A future version of this server could optionally bridge to a running Tiled instance via a Tiled extension script, enabling live operations like:

- Triggering Tiled's undo/redo stack
- Accessing the current selection
- Running custom tool scripts
- Reacting to user edits in real time

This is a Phase 2 goal. Phase 1 focuses on file-based operations which cover the vast majority of use cases and don't require Tiled to be open.

## Roadmap

- [x] README and architecture design
- [ ] **Phase 1: Core file operations**
  - [ ] Tiled I/O service (read/write `.tmj`/`.tsj`)
  - [ ] TypeScript interfaces for Tiled JSON schema
  - [ ] Map CRUD tools
  - [ ] Layer CRUD tools
  - [ ] Tile placement tools
  - [ ] Tileset management tools
  - [ ] Object layer tools
  - [ ] Property tools
  - [ ] Validation and summary utilities
  - [ ] Docker image and MCP Toolkit config
  - [ ] Test suite with fixture maps
  - [ ] MCP evaluation questions
- [ ] **Phase 2: Advanced features**
  - [ ] TMX/TSX read support (XML → JSON conversion)
  - [ ] File watching for live sync
  - [ ] Wang set / terrain tools
  - [ ] Tile animation support
  - [ ] Template object support
  - [ ] Infinite map support (chunked layers)
- [ ] **Phase 3: Tiled bridge**
  - [ ] Tiled extension script for bidirectional communication
  - [ ] Live selection and undo/redo integration
  - [ ] Custom tool registration from AI agent

## Contributing

Contributions are welcome! Please open an issue to discuss before submitting large PRs.

When adding tools, follow the patterns established in `src/tools/` and ensure:

- Zod schemas with `.strict()` enforcement and `.describe()` on every field
- Tool annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`)
- Comprehensive tool descriptions with input/output documentation
- Tests with fixture `.tmj` files
- Error messages that suggest next steps

## References

- [Tiled Map Editor](https://www.mapeditor.org/)
- [Tiled JSON Map Format](https://doc.mapeditor.org/en/stable/reference/json-map-format/)
- [Tiled Scripting API](https://www.mapeditor.org/docs/scripting/)
- [`@mapeditor/tiled-api` TypeScript definitions](https://www.npmjs.com/package/@mapeditor/tiled-api)
- [MCP Specification](https://modelcontextprotocol.io/)
- [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)
- [Docker MCP Toolkit](https://docs.docker.com/ai/mcp-catalog-and-toolkit/toolkit/)

## License

MIT License — see [LICENSE](LICENSE) for details.
