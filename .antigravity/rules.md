## Garry's Mod DarkRP & WinSCP Live Server Rules

### 1. Live Server & WinSCP Safety (CRITICAL)
- You are editing files directly on a live DarkRP server via WinSCP. Treat every save as production.
- ALWAYS create a `.bak` copy before modifying any existing `.lua` file (unless Git is initialized in that directory).
- Never modify core `gamemodes/darkrp/` files directly; put custom overrides in `addons/darkrpmodification/` and new features in separate folders under `garrysmod/addons/<addon_name>/`.
- Keep edits minimal and atomic; verify the end of the file (`end` / `return`) is intact after saving over SFTP/FTP.
- Never delete `sv.db`, `garrysmod/data/`, or existing configs without explicit user approval.
- Do NOT run standard `luac` to check syntax (GLua uses custom syntax: `continue`, `!=`, `&&`, `||`, `//`, `bit.*`).

### 2. DarkRP Specific Rules
- When editing `darkrpmodification` (`jobs.lua`, `shipments.lua`, `entities.lua`, `categories.lua`), append new items or edit in-place without reordering existing `TEAM_*` definitions, as shifting team indices breaks door ownership and external integrations.
- Never trust client requests for money, weapons, items, or team changes. All `ply:addMoney()`, `ply:canAfford()`, `ply:changeTeam()`, and `ply:Give()` calls must happen strictly on `SERVER` after validation.
- Always use unique, prefixed identifiers for `hook.Add`, `timer.Create`, and `util.AddNetworkString` (e.g., `MyAddon_HookName`) so you never overwrite existing DarkRP or third-party addon hooks.
- Check `DarkRP` global availability or initialize inside `postloadDarkRP` / `Initialize` hooks when registering custom DarkRP commands (`DarkRP.defineChatCommand`) or variables.

### 3. Realm Architecture & File Loading
- Strictly separate `SERVER`, `CLIENT`, and `SHARED` realms.
- Never call `AddCSLuaFile()` on server-only files (`sv_*` or `lua/autorun/server/*`).
- When creating new `cl_*` or `sh_*` files outside `lua/autorun/client/`, ensure `AddCSLuaFile()` is called on the server and `include()` is called on the target realm(s).
- Never expose database credentials, API keys, or admin logic in `shared` or `client` files.

### 4. Net Library & Anti-Exploit Security
- Every `net.Receive` handler on the server must:
  1. Check `if not IsValid(ply) then return end`.
  2. Enforce a per-player cooldown (`CurTime()`) to block net-spam exploits.
  3. Validate permissions (e.g., `ply:IsAdmin()`, job check, distance to NPC/entity) and clamp numeric inputs (`math.Clamp`) before taking action.
- Pre-register all network strings once at file load via `util.AddNetworkString("...")` on `SERVER`.
- Never use `RunString`, `CompileString`, or dynamic remote code execution.

### 5. Performance & GLua Best Practices
- Declare all variables and functions as `local` unless exposing a documented addon namespace.
- Cache global functions (`LocalPlayer`, `CurTime`, `IsValid`, `math.*`, `surface.*`, `draw.*`) and `Material()` / `surface.CreateFont()` calls at the top of the file—never inside `Think`, `Tick`, or `HUDPaint`.
- Prefer `player.Iterator()` and `ents.Iterator()` over `player.GetAll()` and `ents.GetAll()`.
- Always check `IsValid(ent)` inside `timer.Simple` and `timer.Create` callbacks before calling entity/player methods.
