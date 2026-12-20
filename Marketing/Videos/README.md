# Marketing videos

Every video made for Blazium marketing so far, with what it shows, how it was made and where it is used. `catalog.json` has the same list in machine-readable form.

## Naming

- `hub/hub-<what>.mp4`: Blazium Hub recordings and clips cut from them.
- `tools/<product>-<what>.mp4`: CLI, toolchain, crash reporter, launcher, skills and subagents.
- `modules/module-<module>-walkthrough.mp4`: one per engine module. Each has a matching `-card.png` (title card) and `-results.png` (last frame of the test run).
- `modules/module-<module>-editor.mp4`: one per engine module, a tour of its test project in the editor (see below).

Masters are H.264 MP4. Make GIFs from them when a page needs one; don't commit GIFs here.

## Module walkthroughs

Each walkthrough is a title card, the module's test project (file list and a real test file), the real Autowork run on the released Blazium 0.9.83 editor for Windows (Godot 4.8 line), and a result card. Nothing in the terminal is typed by hand: the output is the run's own log, filtered with the `sls` pattern shown on screen.

`Status` says whether a clip is safe to publish: `ready` means every test passed, `needs-fix` means the run shows failures or stopped early, `withdrawn` means the module is no longer offered.

| Module | Group | Result on 0.9.83 | Status | Length | Used in |
|---|---|---|---|---|---|
| [AI Context](modules/module-ai-context-walkthrough.mp4) | AI in games | 29 tests, 251 checks, 0 failing | ready | 28 s | articles ai-context-module, ai_context_module_tests README, blazium.app /features |
| [AI Controller](modules/module-ai-controller-walkthrough.mp4) | AI in games | 14 tests, 168 checks, 0 failing | ready | 27 s | articles ai-controller-module, ai_controller_module_tests README, blazium.app /features |
| [Analytics](modules/module-analytics-walkthrough.mp4) | Quality, safety and telemetry | smoke test, no errors | ready | 23 s | analytics_module_tests README, blazium.app /features |
| [Anticheat](modules/module-anticheat-walkthrough.mp4) | Quality, safety and telemetry | 8 tests, 64 checks, 0 failing | ready | 27 s | articles anticheat-module, anticheat_module_tests README, blazium.app /features |
| [Asset Tags](modules/module-assettags-walkthrough.mp4) | Editor and AI agents | 13 tests, 103 checks, 0 failing | ready | 28 s | assettags_module_tests README, blazium.app /features |
| [Autowork](modules/module-autowork-walkthrough.mp4) | Quality, safety and telemetry | 49 tests, 118 checks, 0 failing | ready | 29 s | articles autowork-testing-framework-module, autowork_module_tests README, blazium.app /features |
| [Blazium Games SDK](modules/module-blazium-games-walkthrough.mp4) | Stores, platforms and identity | 28 tests, 258 checks passing, 1 failing | needs-fix | 28 s | blazium_games_module_tests README |
| [BigNum](modules/module-clickertools-walkthrough.mp4) | Content and gameplay | 17 tests, 44 checks, 0 failing | ready | 27 s | articles bignum-integration, clickertools_module_tests README, blazium.app /features |
| [ColdStorage](modules/module-coldstorage-walkthrough.mp4) | Editor and AI agents | 6 tests, 75 checks, 0 failing | ready | 27 s | articles coldstorage-module, coldstorage_module_tests README, blazium.app /features |
| [Crash Reporter](modules/module-crash-reporter-walkthrough.mp4) | Quality, safety and telemetry | smoke test, no errors | ready | 23 s | articles crash-reporter-module, crash_reporter_module_tests README, blazium.app /features |
| [Crowd Control](modules/module-crowdcontrol-walkthrough.mp4) | Streaming and live ops | 18 tests, 19 checks, 0 failing | ready | 28 s | articles crowd-control-module, crowdcontrol_module_tests README, blazium.app /features |
| [DDDBrowser](modules/module-dddbrowser-walkthrough.mp4) | Content and gameplay | 11 tests, 197 checks, 0 failing | withdrawn | 28 s | - |
| [Device Autorun](modules/module-device-autorun-walkthrough.mp4) | Export targets | 7 tests, 42 checks, 0 failing | ready | 26 s | articles windows-export-targets, device_autorun_module_tests README, blazium.app /features |
| [Discord Social SDK](modules/module-discord-walkthrough.mp4) | Stores, platforms and identity | 6 tests, 5 checks, 0 failing | ready | 27 s | discord_module_tests README, blazium.app /features |
| [CSV](modules/module-dotcsv-walkthrough.mp4) | Data and files | 41 tests, 293 checks, 0 failing | ready | 27 s | articles dotcsv-module, dotcsv_module_tests README, blazium.app /features |
| [DotENV](modules/module-dotenv-walkthrough.mp4) | Data and files | 27 tests, 81 checks, 0 failing | ready | 27 s | articles dotenv-module, dotenv_module_tests README, blazium.app /features |
| [INI files](modules/module-dotini-walkthrough.mp4) | Data and files | 35 tests, 101 checks, 0 failing | ready | 28 s | articles dotini-module, dotini_module_tests README, blazium.app /features |
| [ENet Server](modules/module-enetserver-walkthrough.mp4) | Networking and servers | 18 tests, 58 checks, 0 failing | ready | 28 s | articles new-enet-module, enetserver_module_tests README, blazium.app /features |
| [ENet over WebRTC](modules/module-games-enet-webrtc-walkthrough.mp4) | Networking and servers | smoke test, 3 errors | needs-fix | 22 s | games_enet_webrtc_module_tests README |
| [GIF](modules/module-gif-walkthrough.mp4) | Content and gameplay | 38 tests, 175 checks, 0 failing | ready | 28 s | articles gif-module, gif_module_tests README, blazium.app /features |
| [GOAP](modules/module-goap-walkthrough.mp4) | AI in games | 12 tests, 37 checks, 0 failing | ready | 27 s | articles goap-module, goap_module_tests README, blazium.app /features |
| [HTTP Server](modules/module-httpserver-walkthrough.mp4) | Networking and servers | 6 tests, 27 checks, 0 failing | ready | 27 s | articles http-server-module, httpserver_module_tests README, blazium.app /features |
| [Interactive DVD](modules/module-inter-dvd-walkthrough.mp4) | Export targets | 24 tests, 203 checks, 0 failing | ready | 28 s | articles interactive-dvd-export, inter_dvd_module_tests README, blazium.app /features |
| [IRC Client](modules/module-irc-walkthrough.mp4) | Streaming and live ops | 13 tests, 0 checks, 0 failing | ready | 27 s | irc_module_tests README, blazium.app /features |
| [JSON files](modules/module-json-walkthrough.mp4) | Data and files | 15 tests, 119 checks, 0 failing | ready | 28 s | articles json-module, json_module_tests README, blazium.app /features |
| [Agent Client Protocol](modules/module-justaacp-walkthrough.mp4) | Editor and AI agents | 34 tests, 164 checks passing, 2 failing | needs-fix | 28 s | justaacp_module_tests README |
| [MCP server](modules/module-justamcp-walkthrough.mp4) | Editor and AI agents | crashed during the run (access violation in test_catalog_sweep.gd) | needs-fix | 33 s | justamcp_module_tests README |
| [JWT](modules/module-jwttool-walkthrough.mp4) | Stores, platforms and identity | 19 tests, 104 checks, 0 failing | ready | 27 s | articles jwttool-module, jwttool_module_tests README, blazium.app /features |
| [Kick API](modules/module-kickapi-walkthrough.mp4) | Streaming and live ops | 5 tests, 2 checks, 0 failing | ready | 27 s | kickapi_module_tests README, blazium.app /features |
| [Live Wallpaper](modules/module-livewallpaper-walkthrough.mp4) | Export targets | 12 tests, 42 checks, 0 failing | ready | 27 s | articles windows-export-targets, livewallpaper_module_tests README, blazium.app /features |
| [llama.cpp](modules/module-llama-cpp-walkthrough.mp4) | AI in games | 27 tests, 285 checks, 0 failing | ready | 28 s | articles local-ai-llama-cpp-and-sherpa-onnx, llama_cpp_module_tests README, blazium.app /features |
| [Luau](modules/module-luau-walkthrough.mp4) | Content and gameplay | 46 tests, 131 checks, 0 failing | ready | 30 s | luau_module_tests README, blazium.app /features |
| [Multi-user editor](modules/module-multiuser-editor-walkthrough.mp4) | Editor and AI agents | 19 tests, 359 checks, 0 failing | ready | 28 s | articles multiuser-editor-module, multiuser_editor_module_tests README |
| [Navmesh Export](modules/module-navimesh-export-walkthrough.mp4) | Content and gameplay | 15 tests, 80 checks, 0 failing | ready | 28 s | articles navmesh-export-module, navimesh_export_module_tests README, blazium.app /features |
| [Obfuscation](modules/module-obfuscation-walkthrough.mp4) | Quality, safety and telemetry | 22 tests, 272 checks, 0 failing | ready | 28 s | articles obfuscation-module, obfuscation_module_tests README, blazium.app /features |
| [OBS Client](modules/module-obsclient-walkthrough.mp4) | Streaming and live ops | 9 tests, 0 checks, 0 failing | ready | 28 s | obsclient_module_tests README, blazium.app /features |
| [OpenSSL TLS](modules/module-openssl-tls-walkthrough.mp4) | Networking and servers | 18 tests, 212 checks, 0 failing | ready | 28 s | articles openssl-tls-module, openssl_tls_module_tests README, blazium.app /features |
| [Web portals](modules/module-portals-walkthrough.mp4) | Stores, platforms and identity | 19 tests, 315 checks, 0 failing | ready | 28 s | articles web-portals-module, portals_module_tests README, blazium.app /features |
| [RCON](modules/module-rcon-walkthrough.mp4) | Networking and servers | 8 tests, 21 checks, 0 failing | ready | 27 s | articles rcon-module, rcon_module_tests README, blazium.app /features |
| [Remote Control](modules/module-remote-control-walkthrough.mp4) | Editor and AI agents | 8 tests, 54 checks passing, 1 failing | needs-fix | 28 s | remote_control_module_tests README |
| [Screensaver](modules/module-screensaver-walkthrough.mp4) | Export targets | 15 tests, 81 checks, 0 failing | ready | 27 s | articles windows-export-targets, screensaver_module_tests README, blazium.app /features |
| [Semantic Search](modules/module-semanticsearch-walkthrough.mp4) | Editor and AI agents | 12 tests, 128 checks, 0 failing | ready | 28 s | semanticsearch_module_tests README, blazium.app /features |
| [Sherpa-ONNX speech](modules/module-sherpa-onnx-walkthrough.mp4) | AI in games | 23 tests, 306 checks, 0 failing | ready | 28 s | articles local-ai-llama-cpp-and-sherpa-onnx, sherpa_onnx_module_tests README, blazium.app /features |
| [Social exports](modules/module-socialexports-walkthrough.mp4) | Stores, platforms and identity | 27 tests, 367 checks, 0 failing | ready | 28 s | articles blazium-youtube-playables-integration, socialexports_module_tests README, blazium.app /features |
| [Socket.IO Client](modules/module-socketio-walkthrough.mp4) | Networking and servers | 7 tests, 34 checks, 0 failing | ready | 27 s | articles socketio-client-module, socketio_module_tests README, blazium.app /features |
| [SQLite](modules/module-sqlite3-walkthrough.mp4) | Data and files | 56 tests, 179 checks, 0 failing | ready | 30 s | articles sqlite3-module, sqlite3_module_tests README, blazium.app /features |
| [Steamworks](modules/module-steam-walkthrough.mp4) | Stores, platforms and identity | 3 tests, 1 checks, 0 failing | ready | 27 s | steam_module_tests README, blazium.app /features |
| [Tiled Importer](modules/module-tiled-importer-walkthrough.mp4) | Content and gameplay | 9 tests, 696 checks, 0 failing | ready | 27 s | articles tiled-importer-module, tiled_importer_module_tests README, blazium.app /features |
| [Town SDK](modules/module-town-sdk-walkthrough.mp4) | Networking and servers | run did not reach the test summary | withdrawn | 27 s | - |
| [TrenchBroom](modules/module-trenchbroom-walkthrough.mp4) | Content and gameplay | 26 tests, 375 checks, 0 failing; the engine then crashes on exit, after the summary | ready | 28 s | articles trenchbroom-module, trenchbroom_module_tests README, blazium.app /features |
| [Twitch API](modules/module-twitchapi-walkthrough.mp4) | Streaming and live ops | 6 tests, 1 checks, 0 failing | ready | 27 s | twitchapi_module_tests README, blazium.app /features |
| [Warcry voice](modules/module-warcry-walkthrough.mp4) | Networking and servers | 14 tests, 119 checks passing, 3 failing | needs-fix | 27 s | warcry_module_tests README |
| [Microsoft GDK](modules/module-xbox-walkthrough.mp4) | Stores, platforms and identity | 76 tests, 16 checks passing, 85 failing | needs-fix | 31 s | xbox_module_tests README |

## Module editor tours

A second video for each module, made in the editor instead of a terminal. After the module's title card, the 0.9.83 editor opens the module's test project and looks around it the way a person would:

1. It browses the `tests` folder in the FileSystem dock.
2. It reads up to two test scripts in the script editor.
3. It opens the built-in help for the module's main classes.
4. It adds the module's node to a new scene and selects it in the inspector.
5. It opens the project's own scenes and plays the main scene in the Game tab, when the project has them.
6. It presses Play on a small test-runner scene, which runs the project's Autowork tests in the game window and shows the totals.

A small editor plugin drives each step at a reading pace. The recording is taken from the editor's own window, so nothing else on the desktop is in it. Each project is a throwaway copy, and nothing was changed in the test repos.

Some test suites call editor-only APIs. In a game window those tests fail even though they pass from the command line, so those tours leave the test run out and say why in `Result`. `Status` works like the walkthroughs: `needs-fix` means the run shown on screen has failures.

| Module | Group | Result | Status | Length |
|---|---|---|---|---|
| [AI Context](modules/module-ai-context-editor.mp4) | AI in games | 29 tests, 251 checks passing, 0 failing (run in the editor's game window) | ready | 52 s |
| [AI Controller](modules/module-ai-controller-editor.mp4) | AI in games | 14 tests, 168 checks passing, 0 failing (run in the editor's game window) | ready | 54 s |
| [Analytics](modules/module-analytics-editor.mp4) | Quality, safety and telemetry | Test run not shown: its tests are a command-line smoke script, not Autowork tests. Command-line result: smoke test, no errors | ready | 34 s |
| [Anticheat](modules/module-anticheat-editor.mp4) | Quality, safety and telemetry | 8 tests, 64 checks passing, 0 failing (run in the editor's game window) | ready | 44 s |
| [Asset Tags](modules/module-assettags-editor.mp4) | Editor and AI agents | Test run not shown: its tests need the editor itself, so a game-window run would show failures the command-line run doesn't. Command-line result: 13 tests, 103 checks, 0 failing | ready | 40 s |
| [Autowork](modules/module-autowork-editor.mp4) | Quality, safety and telemetry | 49 tests, 118 checks passing, 0 failing (run in the editor's game window) | ready | 55 s |
| [Blazium Games SDK](modules/module-blazium-games-editor.mp4) | Stores, platforms and identity | 28 tests, 258 checks passing, 1 failing (run in the editor's game window) | needs-fix | 50 s |
| [BigNum](modules/module-clickertools-editor.mp4) | Content and gameplay | 17 tests, 44 checks passing, 0 failing (run in the editor's game window) | ready | 38 s |
| [ColdStorage](modules/module-coldstorage-editor.mp4) | Editor and AI agents | Test run not shown: its tests need the editor itself, so a game-window run would show failures the command-line run doesn't. Command-line result: 6 tests, 75 checks, 0 failing | ready | 45 s |
| [Crash Reporter](modules/module-crash-reporter-editor.mp4) | Quality, safety and telemetry | Test run not shown: its tests are a command-line smoke script, not Autowork tests. Command-line result: see the walkthrough | ready | 35 s |
| [Crowd Control](modules/module-crowdcontrol-editor.mp4) | Streaming and live ops | 18 tests, 19 checks passing, 0 failing (run in the editor's game window) | ready | 40 s |
| [DDDBrowser](modules/module-dddbrowser-editor.mp4) | Content and gameplay | 11 tests, 197 checks passing, 0 failing (run in the editor's game window) | ready | 54 s |
| [Device Autorun](modules/module-device-autorun-editor.mp4) | Export targets | 7 tests, 42 checks passing, 0 failing (run in the editor's game window) | ready | 63 s |
| [Discord Social SDK](modules/module-discord-editor.mp4) | Stores, platforms and identity | 6 tests, 5 checks passing, 0 failing (run in the editor's game window) | ready | 72 s |
| [CSV](modules/module-dotcsv-editor.mp4) | Data and files | 41 tests, 293 checks passing, 0 failing (run in the editor's game window) | ready | 49 s |
| [DotENV](modules/module-dotenv-editor.mp4) | Data and files | 27 tests, 81 checks passing, 0 failing (run in the editor's game window) | ready | 46 s |
| [INI files](modules/module-dotini-editor.mp4) | Data and files | 35 tests, 101 checks passing, 0 failing (run in the editor's game window) | ready | 45 s |
| [ENet Server](modules/module-enetserver-editor.mp4) | Networking and servers | 18 tests, 58 checks passing, 0 failing (run in the editor's game window) | ready | 56 s |
| [ENet over WebRTC](modules/module-games-enet-webrtc-editor.mp4) | Networking and servers | Test run not shown: its tests are a command-line smoke script, not Autowork tests. Command-line result: see the walkthrough | ready | 31 s |
| [GIF](modules/module-gif-editor.mp4) | Content and gameplay | 38 tests, 175 checks passing, 0 failing (run in the editor's game window) | ready | 69 s |
| [GOAP](modules/module-goap-editor.mp4) | AI in games | 12 tests, 37 checks passing, 0 failing (run in the editor's game window) | ready | 63 s |
| [HTTP Server](modules/module-httpserver-editor.mp4) | Networking and servers | 6 tests, 27 checks passing, 0 failing (run in the editor's game window) | ready | 46 s |
| [Interactive DVD](modules/module-inter-dvd-editor.mp4) | Export targets | 24 tests, 203 checks passing, 0 failing (run in the editor's game window) | ready | 79 s |
| [IRC Client](modules/module-irc-editor.mp4) | Streaming and live ops | 13 tests, 0 checks passing, 0 failing (run in the editor's game window) | ready | 48 s |
| [JSON files](modules/module-json-editor.mp4) | Data and files | Test run not shown: its tests need the editor itself, so a game-window run would show failures the command-line run doesn't. Command-line result: 15 tests, 119 checks, 0 failing | ready | 34 s |
| [Agent Client Protocol](modules/module-justaacp-editor.mp4) | Editor and AI agents | Test run not shown: its tests need the editor itself, so a game-window run would show failures the command-line run doesn't. Command-line result: 34 tests, 164 checks passing, 2 failing | ready | 46 s |
| [MCP server](modules/module-justamcp-editor.mp4) | Editor and AI agents | Test run not shown: the command-line test run crashes. Command-line result: crashed during the run (access violation in test_catalog_sweep.gd) | ready | 66 s |
| [JWT](modules/module-jwttool-editor.mp4) | Stores, platforms and identity | 19 tests, 104 checks passing, 0 failing (run in the editor's game window) | ready | 57 s |
| [Kick API](modules/module-kickapi-editor.mp4) | Streaming and live ops | 5 tests, 2 checks passing, 0 failing (run in the editor's game window) | ready | 49 s |
| [Live Wallpaper](modules/module-livewallpaper-editor.mp4) | Export targets | 12 tests, 42 checks passing, 0 failing (run in the editor's game window) | ready | 64 s |
| [llama.cpp](modules/module-llama-cpp-editor.mp4) | AI in games | 27 tests, 285 checks passing, 0 failing (run in the editor's game window) | ready | 51 s |
| [Luau](modules/module-luau-editor.mp4) | Content and gameplay | 46 tests, 129 checks passing, 0 failing (run in the editor's game window) | ready | 58 s |
| [Multi-user editor](modules/module-multiuser-editor-editor.mp4) | Editor and AI agents | Test run not shown: its tests need the editor itself, so a game-window run would show failures the command-line run doesn't. Command-line result: see the walkthrough | ready | 54 s |
| [Navmesh Export](modules/module-navimesh-export-editor.mp4) | Content and gameplay | 15 tests, 80 checks passing, 0 failing (run in the editor's game window) | ready | 69 s |
| [Obfuscation](modules/module-obfuscation-editor.mp4) | Quality, safety and telemetry | 22 tests, 272 checks passing, 0 failing (run in the editor's game window) | ready | 52 s |
| [OBS Client](modules/module-obsclient-editor.mp4) | Streaming and live ops | 9 tests, 0 checks passing, 0 failing (run in the editor's game window) | ready | 43 s |
| [OpenSSL TLS](modules/module-openssl-tls-editor.mp4) | Networking and servers | 18 tests, 212 checks passing, 0 failing (run in the editor's game window) | ready | 45 s |
| [Web portals](modules/module-portals-editor.mp4) | Stores, platforms and identity | 19 tests, 315 checks passing, 0 failing (run in the editor's game window) | ready | 50 s |
| [RCON](modules/module-rcon-editor.mp4) | Networking and servers | 8 tests, 21 checks passing, 0 failing (run in the editor's game window) | ready | 51 s |
| [Remote Control](modules/module-remote-control-editor.mp4) | Editor and AI agents | Test run not shown: its tests need the editor itself, so a game-window run would show failures the command-line run doesn't. Command-line result: see the walkthrough | ready | 40 s |
| [Screensaver](modules/module-screensaver-editor.mp4) | Export targets | 15 tests, 81 checks passing, 0 failing (run in the editor's game window) | ready | 79 s |
| [Semantic Search](modules/module-semanticsearch-editor.mp4) | Editor and AI agents | Test run not shown: its tests need the editor itself, so a game-window run would show failures the command-line run doesn't. Command-line result: 12 tests, 128 checks, 0 failing | ready | 39 s |
| [Sherpa-ONNX speech](modules/module-sherpa-onnx-editor.mp4) | AI in games | 23 tests, 306 checks passing, 0 failing (run in the editor's game window) | ready | 62 s |
| [Social exports](modules/module-socialexports-editor.mp4) | Stores, platforms and identity | 27 tests, 367 checks passing, 0 failing (run in the editor's game window) | ready | 59 s |
| [Socket.IO Client](modules/module-socketio-editor.mp4) | Networking and servers | 7 tests, 34 checks passing, 0 failing (run in the editor's game window) | ready | 53 s |
| [SQLite](modules/module-sqlite3-editor.mp4) | Data and files | 56 tests, 179 checks passing, 0 failing (run in the editor's game window) | ready | 68 s |
| [Steamworks](modules/module-steam-editor.mp4) | Stores, platforms and identity | 3 tests, 1 checks passing, 0 failing (run in the editor's game window) | ready | 70 s |
| [Tiled Importer](modules/module-tiled-importer-editor.mp4) | Content and gameplay | 9 tests, 696 checks passing, 0 failing (run in the editor's game window) | ready | 62 s |
| [Town SDK](modules/module-town-sdk-editor.mp4) | Networking and servers | Test run not shown: the test runner found no tests in a game window. Command-line result: see the walkthrough | ready | 34 s |
| [TrenchBroom](modules/module-trenchbroom-editor.mp4) | Content and gameplay | Test run not shown: its tests need the editor itself, so a game-window run would show failures the command-line run doesn't. Command-line result: 26 tests, 375 checks, 0 failing; the engine then crashes on exit, after the summary | ready | 40 s |
| [Twitch API](modules/module-twitchapi-editor.mp4) | Streaming and live ops | 6 tests, 1 checks passing, 0 failing (run in the editor's game window) | ready | 55 s |
| [Warcry voice](modules/module-warcry-editor.mp4) | Networking and servers | 14 tests, 121 checks passing, 5 failing (run in the editor's game window) | needs-fix | 53 s |
| [Microsoft GDK](modules/module-xbox-editor.mp4) | Stores, platforms and identity | 76 tests, 16 checks passing, 85 failing (run in the editor's game window) | needs-fix | 64 s |

## Product tours

| Video | Product | Shows | Made from | Size | Length | Used in |
|---|---|---|---|---|---|---|
| [hub-full-flow-demo.mp4](hub/hub-full-flow-demo.mp4) | Blazium Hub | Full Hub walkthrough in demo mode: signed out (Projects, Templates, Editors, Add-ons, Learn, News, Settings), then signed in (Dashboard, Publish, crash and bug windows, Analytics). | Hub --demo-showcase=full, demo data | 1280x720 | 173 s | blazium-hub README, blazium.app /download/hub |
| [hub-clip-projects.mp4](hub/hub-clip-projects.mp4) | Blazium Hub | Projects page: folder path with the eye toggle and the version picker. | Cut from the Hub demo tour | 960x540 | 16 s | blazium.app /download/hub |
| [hub-clip-templates.mp4](hub/hub-clip-templates.mp4) | Blazium Hub | Templates page: browsing and opening a template. | Cut from the Hub demo tour | 960x540 | 16 s | blazium.app /download/hub |
| [hub-clip-news.mp4](hub/hub-clip-news.mp4) | Blazium Hub | News page: Engine filter and an opened article. | Cut from the Hub demo tour | 960x540 | 18 s | blazium.app /download/hub |
| [hub-clip-dashboard.mp4](hub/hub-clip-dashboard.mp4) | Blazium Hub | Signing in and the Blazium Games dashboard. | Cut from the Hub demo tour | 960x540 | 23 s | blazium.app /download/hub, blazium.app /platform |
| [hub-clip-bug-window.mp4](hub/hub-clip-bug-window.mp4) | Blazium Hub | A bug ticket opened in its own window: report, filtered log, screenshot, Mark fixed. | Cut from the Hub demo tour | 960x540 | 24 s | blazium.app /download/hub |
| [cli-tour.mp4](tools/cli-tour.mp4) | blazium-cli | Real terminal session: installing an editor, listing projects and remote-controlling a running editor. | Real commands | 1280x720 | 36 s | blazium-cli README, blazium.app /download/cli |
| [toolchain-tour.mp4](tools/toolchain-tour.mp4) | Blazium Toolchain | Real terminal session: installing and checking console toolchains. | Real commands | 1280x720 | 32 s | blazium-toolchain README, blazium.app /download/toolchain |
| [toolchain-n64-quad.mp4](tools/toolchain-n64-quad.mp4) | Blazium Toolchain | A Nintendo 64 build running in the Ares emulator. | Real build, emulator capture | 480x360 | 3 s | blazium-toolchain README, blazium.app /download/toolchain |
| [crash-reporter-tour.mp4](tools/crash-reporter-tour.mp4) | Blazium Crash Reporter | The crash reporter window: reading a report, adding a note and sending it. | Real app | 900x640 | 11 s | blazium_crash_reporter README, blazium.app /download/crash-reporter |
| [games-launcher-tour.mp4](tools/games-launcher-tour.mp4) | Blazium Games Launcher | Launcher tour with sample data: library, game page, checkout, wallet, friends and chat. | Launcher sample data | 1280x800 | 41 s | games_launcher README, blazium.app /platform |
| [skills-tour.mp4](tools/skills-tour.mp4) | Blazium Skills | Real terminal session in the skills repo: building and validating packs, checking examples, trigger evals. | Real commands | 1280x720 | 23 s | blazium-skills README, blazium.app /ai-agents |
| [subagents-tour.mp4](tools/subagents-tour.mp4) | Blazium Subagents | Real terminal session: installing the agents and skills from npm and reading the orchestrator. | Real commands | 1280x720 | 26 s | blazium-subagents README, blazium.app /ai-agents |

## Adding a video

1. Put the MP4 in the folder for its product and name it with the pattern above.
2. Add an entry to `catalog.json` (file, product, shows, source, recorded, used_in).
3. Add a row to the matching table here.
