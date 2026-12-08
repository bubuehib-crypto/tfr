# Port to GD 2.2091 / Geode v6 (UNCOMPILED - needs a real build)

Changed:
- mod.json: geode 6.0.0, gd 2.2091, version 2.1.0, server_api 4.1.0
- GManager::save hook -> `bool save(bool async)` (GD 2.2091 signature; verify against bindings)
- std::filesystem boundary moved behind src/utils/PathCompat.hpp (dirs::getSaveDir() is asp::fs::Path in v6; pathToString removed)
- ModifyServerPopup: setCloseButtonSpr, TextInput::setTextColor (replace removed getInputNode())
- server_api include goes through src/utils/ServerAPI.hpp (CLI 4 strips include/)

Still required:
- km7dev.server_api must be ported/built for 2.2091 first (separate repo; it used per-version memory offsets).
- Build with Geode CLI 4.x (`geode build`) or the included GitHub Actions workflow, then test in-game.
