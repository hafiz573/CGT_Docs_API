# Overrides

Native V1.54 behaviour the **mydll** patch changes. Scripts written for Bothax / BooLua V1.50 keep working unchanged.

## GetTile - `extra` field

Since V1.52 the stock [`GetTile`](/v1.54/api/globals#gettile) fills `extra` itself: a copy of the tile's native extra data (`type`, `growth`, `growtime`, `remaining`, `ready`, `harvestable`, ...; `nil` for tiles without extra data). BooLua keeps that table and **adds one field**, `progress`, to every `extra` table, so it is never `nil` while `extra` exists:

```lua
local t = GetTile(x, y)
if t.extra then
  print("progress:", t.extra.progress)  -- number 0.0 .. 1.0, never nil
end
```

| field | type | notes |
|-------|------|-------|
| `extra.progress` | `number` | `0.0`-`1.0` harvest progress for trees/providers, `0` for every other tile with extra data; every other native field is unchanged |

## GetTile - out of bounds

Stock `GetTile` raises a Lua error for coordinates outside the world. BooLua returns **`nil`** instead, so scan loops can test `if t then` without `pcall`.

On PC and Android, calling `GetTile` while you are **not in a world** (menu, loading, world change) also returns `nil` instead of the error *You're not in a world. Go enter a world first!*.

## GetLocal - nil outside a world

Stock [`GetLocal`](/v1.54/api/globals#getlocal) always returns a table: outside a world it is filled with defaults (for example `netid` `-1`), so `if GetLocal() then` is always true. BooLua returns **`nil`** while you are **not in a world** (menu, loading, after exiting), on PC and Android. Inside a world nothing changes.

```lua
local me = GetLocal()
if me then
  LogToConsole("pos: " .. me.pos.x .. ", " .. me.pos.y)
else
  LogToConsole("not in a world")
end
```

::: warning Check before indexing
`GetLocal().pos.x` without a check raises *attempt to index a nil value* outside a world. Right after entering, until your character has spawned, the result can still be the default table (`netid` `-1`).
:::

## GetTile / GetLocal - no engine lock

Stock `GetTile` and [`GetLocal`](/v1.54/api/globals#getlocal) wait for the game's engine lock on every call, about one frame (5-15 ms) when the game is busy. BooLua skips that wait on **both PC and Android**: `GetTile` through the [`_SetGetTileNoLock`](/v1.54/boolua/functions#setgettilenolock) toggle (default ON), `GetLocal` always (no toggle). This is what lets tile-scanning bots (plant/harvest, GrowScan) read thousands of tiles and poll `GetLocal` in a tight loop without stalling. Faster, slightly less safe: a read that races a world change (avatar or map being freed) can return garbage or crash the game.

## SendVariantList - 1-based vectors

Stock [`SendVariantList`](/v1.54/api/globals#sendvariantlist) only accepts vectors as `{[0]=x, [1]=y}` or `{x=x, y=y}`; a 1-based `{x, y}` fails with *Unsupported VariantList value*. BooLua also accepts the Bothax format `{x, y}` / `{x, y, z}`.

## MakeRequest

Stock V1.54 registers a [native `MakeRequest`](/v1.54/api/globals#makerequest) that returns a response table. BooLua changes it so the legacy Bothax/mydll form works too:

- **PC**: the game's registration is redirected to a dispatcher. A URL alone, an HTTP verb in arg 2, or a table in arg 3 runs the game's own function (returns the response); anything else runs BooLua's fire-and-forget version (no return value).
- **Android**: the native registration is skipped and BooLua's binding handles both forms. The game-native form (verb in arg 2 or table in arg 3) waits and returns the same response table as the native one (`status`, `error`, `method`, `content`, `errorMessage`); the legacy form stays fire-and-forget.

See [Added functions](/v1.54/boolua/functions#makerequest).

## RunThread

V1.54 has a [native `RunThread`](/v1.54/api/globals#runthread): a real worker thread with its **own** sandboxed state, so it cannot see the caller's globals, cannot capture tables or functions, and ignores extra arguments. BooLua **replaces it** with the [Bothax-style `RunThread(fn, ...)`](/v1.54/boolua/functions#runthread) on both platforms: the callback is a coroutine of your own script, shares its globals and tables, and receives the extra arguments.

What you give up: the native task's name argument, its own entry in the Scripts tab, and running after the host script ends (BooLua threads stop with their script).

## Standard library and sandbox

Stock V1.54 exposes only base + `math`/`string`/`table` and `os.time` (see [Lua standard library](/v1.54/lua)). BooLua opens the rest: `io`, `os`, `coroutine`, `utf8`, plus `load`, `loadfile`, `dofile`, `getmetatable`/`setmetatable`, `rawget`/`rawset`/`rawequal`/`rawlen`, `collectgarbage` and `warn`.

They are sandboxed (scriptguard): `os.execute` and `io.popen` are **removed**, `package` and `debug` are not opened, and `io.open`, `io.input`, `io.output`, `io.lines`, `os.remove`, `os.rename`, `loadfile` and `dofile` only reach the executor's own scripts folder. Paths outside it fail.
