# Lulu

<img src="docs/assets/lulu-icon.png" width="112" alt="Lulu's green cat icon" />

**Your local AI workspace for Mac.** Lulu downloads models, runs them on this Mac, and serves an OpenAI-compatible API. A native window manages the engines, the library and the server. Closing that window leaves Lulu in the menu bar, with the server and downloads still running.

Lulu requires macOS 14 or later. Apple Silicon runs MLX and GGUF. Intel Macs run GGUF through llama.cpp. The app is free under the MIT license. Engines and models are installed separately and stay on this Mac.

[Download the latest release](https://github.com/Falcao-SL/Lulu/releases/latest) · [Site](https://lulu.falcaosl.com) · [User guide](docs/guia.md)

![Lulu overview, with the local server, memory and generation speed](site/screens/overview.webp)

## The project

Lulu is the place where a local model becomes something you can chat with or hand to another app. It installs the inference engine, keeps the model files in plain folders, starts the server, and checks that the API answers before it writes a client configuration.

The chat opens in the browser. Replies stream from the model on this Mac. Conversations are stored in `~/.lulu/chats.sqlite3` and can be exported as Markdown. Compatible models accept PNG and JPEG images, and WAV, MP3 and FLAC audio, up to 4 MB per file and 12 MB per conversation.

When the last window closes, Lulu leaves the Dock and stays in the menu bar. From there you can open the chat, switch models, purge memory, or quit.

## How to use it

1. Download the DMG for your Mac from [the latest release](https://github.com/Falcao-SL/Lulu/releases/latest). Releases are signed with a Developer ID and notarized by Apple.
2. Open **Engines** and install an engine that matches the Mac and the model format. MLX is installed with `uv`. llama.cpp is installed with Homebrew, or you can point Lulu at a llama.cpp build you compiled yourself. MLX runs only on Apple Silicon.

   ![Built-in MLX and GGUF engines in Lulu](site/screens/engines.webp)

3. Open **Models**. **Discover** searches Hugging Face, **Library** lists what is already on disk, and **Downloads** shows the queue. MLX files go to `~/models/mlx`. GGUF files go to `~/models/gguf`. An MLX model needs its weights, configuration and tokenizer. A GGUF model may also need a multimodal projector. The queue can be paused, and it resumes a partial file instead of starting over. Use **Refresh** after you add files by hand.

   ![Recommended models and model search in Lulu](site/screens/models.webp)

4. On **Overview**, choose **Start model**. When the server is available, **Open chat** opens the browser. Context and port live under **Server → Context and port**. The usual endpoint is `http://127.0.0.1:8000/v1`, and it listens only on this Mac. Stop the server before changing the model, the context or the port. llama.cpp requires the API key that Lulu stores in the Keychain. The clients Lulu configures receive that same key.

   ![Local API endpoint and server controls in Lulu](site/screens/server.webp)

5. On **Server → Use on this Mac**, connect OpenCode, Codex, Claude Code, Aider, Zed or Pi after the server is available. Lulu reads `/v1/models` and checks the route before it writes the client settings. Codex needs a llama.cpp server that offers `/v1/responses`. Claude Code needs `/v1/messages`. For Zed, add the local key in **Agent Settings → LLM Providers → Lulu**. With an MLX model running and OpenBot Desktop closed, **OpenBot** registers the local provider and opens the app.

**Performance** shows process memory, model weights, KV cache, context and generation speed when the engine reports them. A dash means that number is not available yet. **Purge memory** stops the server and asks macOS to release inactive memory. macOS asks for an administrator password, and it does not promise a particular amount of freed memory.

![Generation speed and unified memory in Lulu](site/screens/performance.webp)

The menu bar shows the running endpoint, installed models and recommendations for this Mac. **Settings** reopens the window. **Quit** ends Lulu.

| Light | Dark |
| --- | --- |
| ![Lulu menu bar, light appearance](site/screens/tray-light.webp) | ![Lulu menu bar, dark appearance](site/screens/tray-dark.webp) |

**Appearance**, at the bottom of the sidebar, chooses Light, Dark or System. The same choice applies to the chat in the browser.

A Hugging Face token is optional. Save it from **Models** and Lulu keeps it in the Keychain. A token already present in the environment can still be used after the saved key is removed.

The [user guide](docs/guia.md) covers downloads, context limits, the engine catalog and troubleshooting. The guide is in Portuguese.

## Videos

Select a poster to open the video.

[![Getting started with Lulu: install an engine](site/screens/getting-started-poster.jpg)](site/screens/getting-started.mp4)

[Getting started](site/screens/getting-started.mp4) walks through installing an engine and downloading a model.

[![A tour of Lulu, from performance to the menu bar](site/screens/tour-poster.jpg)](site/screens/tour.mp4)

[Tour](site/screens/tour.mp4) moves through the window and the menu bar. The [same tour in dark appearance](site/screens/tour-dark.mp4) is recorded separately. Both videos also play on the [site](https://lulu.falcaosl.com).

## Stack

The app is one Swift package, `Sources/LocalLLMManager`, built with the Swift compiler for macOS 14. The interface is SwiftUI and AppKit. There is no separate backend service: Lulu starts the engine as a local process and talks to it over HTTP.

| Piece | Role |
| --- | --- |
| Swift, SwiftUI and AppKit | The Mac app, including the menu bar |
| mlx-lm and mlx-vlm | Text, and text plus vision, on Apple Silicon. Installed with `uv` |
| llama.cpp | GGUF models on Apple Silicon and Intel, with an OpenAI-compatible server |
| SQLite | Chat history in `~/.lulu/chats.sqlite3` |
| Keychain | The Hugging Face token and the local API key |
| Sparkle | Update checks against the signed appcast |
| Homebrew and `uv` | Engine installation |
| HyperFrames | The getting-started and tour videos |

Python is used by the MLX engines and by the release scripts. The website in `site` is static HTML, CSS and JavaScript.

## Build and distribution

Install the Xcode Command Line Tools and the macOS SDK, then run `make build`. The app is written to `build/Lulu.app`. `make package` creates a DMG and a ZIP. Set `ARCH=x86_64` for Intel or `ARCH=arm64` for Apple Silicon.

Each push to `main` starts the macOS release workflow. It builds both architectures, signs and notarizes the installers, and publishes versioned ZIP and DMG files, stable DMG names and SHA-256 checksums. That pipeline needs Developer ID signing and Apple notarization credentials. A local build uses ad hoc signing.

## Source layout

- [`Sources/LocalLLMManager/App`](Sources/LocalLLMManager/App) is the entry point, navigation and shared application state.
- [`Features`](Sources/LocalLLMManager/Features) holds models, engines, the server, performance, chat, integrations, the menu bar and updates.
- [`Infrastructure`](Sources/LocalLLMManager/Infrastructure) handles Hugging Face requests and transfers, Keychain access and server probes.
- [`Shared`](Sources/LocalLLMManager/Shared) holds the design system, branding and system utilities.
- `Resources` holds app assets, `Scripts` holds build and release scripts, and `site` is the product website.

## Data and privacy

Models live in `~/models/mlx` and `~/models/gguf`. Session data and logs live in `~/.lulu/`. Inference runs on this Mac. Searching for models, downloading them and installing engines use the network.

## License

[MIT](LICENSE).
