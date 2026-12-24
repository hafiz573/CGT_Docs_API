# What's new in V1.55

Changes to the Lua API since **V1.54**, from diffing the API reference embedded in both binaries. The V1.54 docs stay available under [V1.54](/v1.54/).

## Added (5)

- `output, error = CryptString(input, symmetricalKey)` - Encrypt a string with XChaCha20-Poly1305, or decrypt a string previously returned by CryptString.
- `hash = Sha256(input)` - Compute SHA-256 twice (SHA-256d).
- `content, error = LoadTextFile(filename)` - Read a text file from this script's data folder.
- `ok, error = SaveTextFile(filename [, content])` - Create or replace a text file in this script's data folder. The directory is created automatically.
- `ok, error = DeleteTextFile(filename)` - Delete a text file from this script's data folder and free its quota space.

## Changed (1)

### Client.PlaySound

**notes**

- V1.54: Queued for the game thread; true means accepted, not completed. Keep the script alive until its command is processed. OnClientCommand('sound', originalPath, success) reports whether the backend started playback (1 or 0). Honors the game's sound setting; missing assets, muted audio or a failed backend can report 0. Does not download missing sounds or loop playback.
- V1.55: The game thread processes accepted sounds after normal script completion. Stopping the script or exiting with an error cancels pending sounds. While the script is running, OnClientCommand('sound', originalPath, success) reports whether playback started (1 or 0). Honors the game's sound setting and uses installed assets.

**example**

```lua
-- V1.54
Client.PlaySound('audio/dialog_open.wav')
Sleep(-1)
-- V1.55
Client.PlaySound('audio/dialog_open.wav')
```

## Removed (0)

- None
