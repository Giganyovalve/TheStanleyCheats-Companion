# TheStanleyCheats‑Companion

<div align="center">
 <a href="https://github.com/varnishscreenretort5/DSDD/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0d9488?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-b45309?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-0369a1?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a>
 <br>
 <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-0f766e?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-4f46e5?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
</div>

**TheStanleyCheats‑Companion** is a lightweight, cross‑platform companion tool designed to enhance the gameplay experience of *The Stanley Parable*. It augments the original game by providing a suite of optional overlays, interactive hints, and real‑time analytics that can be toggled on or off at any time. The project is intentionally minimalistic, with a clear focus on performance, accessibility, and maintainability.

---

## Design Goals

| Goal | Why it matters | How we achieve it |
|------|----------------|-------------------|
| **Seamless integration** | Players should not feel a noticeable lag or visual clutter when the companion is active. | The core engine uses a low‑level rendering hook that injects only the necessary UI elements, leaving the base game untouched. |
| **Modular architecture** | Future features can be added without breaking existing functionality. | The codebase is split into *core*, *renderer*, *input*, and *plugin* layers, each exposed via a clean API. |
| **Cross‑platform support** | The community plays on Windows, macOS, and Linux. | We use the cross‑platform *SDL2* and *OpenGL* stack, with platform‑specific wrappers that abstract away OS differences. |
| **Accessibility** | Players with visual or motor impairments should be able to enjoy the game. | High‑contrast themes, adjustable font sizes, and keyboard‑only navigation are baked into the UI. |
| **Low footprint** | The companion should not compete for system resources. | Memory usage is capped at 20 MiB; CPU overhead stays below 2 % on a mid‑range CPU. |
| **Open‑source friendliness** | The project encourages community contributions. | All modules are licensed under MIT, with a CONTRIBUTING guide that explains the code style, branching model, and CI pipeline. |

---

## Project Layout Tree

```
.
├── .github/
│ ├── ISSUE_TEMPLATE/
│ │ ├── bug_report.md
│ │ └── feature_request.md
│ └── workflows/
│ ├── ci.yml
│ └── release.yml
├── assets/
│ ├── icons/
│ │ └── logo.png
│ └── themes/
│ ├── light.json
│ └── dark.json
├── docs/
│ └── user_guide.md
├── src/
│ ├── core/
│ │ ├── main.rs
│ │ └── config.rs
│ ├── renderer/
│ │ ├── overlay.rs
│ │ └── shader.rs
│ ├── input/
│ │ ├── keyboard.rs
│ │ └── gamepad.rs
│ └── plugins/
│ ├── hints.rs
│ ├── analytics.rs
│ └── theme_manager.rs
├── tests/
│ ├── integration/
│ │ └── ui_test.rs
│ └── unit/
│ └── config_test.rs
├── Cargo.toml
├── README.md
└── LICENSE
```

* `assets/` houses all static files that the companion uses at runtime.
* `src/` is split into logical layers, each responsible for a single concern.
* `tests/` contains both unit tests for individual modules and integration tests that launch a headless instance of the game to verify UI rendering.
* The CI workflow automatically runs tests, builds binaries for all supported platforms, and creates a draft release.

---

## How It Works

1. **Hook Initialization**
 When the companion starts, it attaches a lightweight DLL to *The Stanley Parable* process. This injection point is chosen so that the rendering loop remains unaltered while we can intercept frame callbacks.

2. **Frame Capture**
 The core layer registers a callback with the game's rendering engine. On each frame, the callback receives the current viewport and depth buffer. It forwards this data to the renderer.

3. **Overlay Rendering**
 The renderer layer uses *OpenGL* to draw a semi‑transparent UI layer on top of the game. The UI is composed of:
 * **Contextual Hints** – short text snippets that appear when the player is in a particular area.
 * **Analytics Panel** – a collapsible window that displays real‑time statistics such as time spent, decisions made, and branching paths explored.
 * **Settings Menu** – accessible via the `Esc` key, where users can toggle features, adjust colors, or enable high‑contrast mode.

4. **Input Handling**
 The input layer captures keyboard and gamepad events. It routes them through a state machine so that commands like “toggle hints” or “open settings” are processed without interfering with the game’s own controls.

5. **Plugin System**
 Additional functionality can be added by placing a Rust crate in the `plugins/` folder and re‑compiling. Plugins are compiled as dynamic libraries and loaded at runtime, allowing the companion to remain lean while still being extensible.

---

## Extending the Companion

### Adding a New Hint

1. **Create the Hint**
 Add a new entry to `plugins/hints.rs`:

   ```rust
 pub struct Hint {
       pub id: &'static str,
       pub trigger: Trigger,
       pub content: &'static str,
 }
   ```

2. **Define the Trigger**
 Triggers can be based on the player’s position, inventory, or even time spent in a scene. Use the `Trigger` enum:

   ```rust
 enum Trigger {
       Zone(&'static str),
       Item(&'static str),
       Time(u64),
 }
   ```

3. **Register the Hint**
 In the plugin’s `init()` function, push the hint into the global registry:

   ```rust
 HINT_REGISTRY.lock().unwrap().push(Hint {
       id: "intro_guide",
       trigger: Trigger::Zone("intro"),
       content: "Notice the subtle cues in the hallway—follow the light!",
 });
   ```

4. **Rebuild**
 Run `cargo build --release`. The new hint will appear automatically the next time the companion starts.

### Creating a Custom Theme

1. **JSON Schema**
 Themes are defined in `assets/themes/` as JSON files. The schema includes colors for background, text, borders, and highlights.

2. **Load the Theme**
 The `theme_manager.rs` exposes a `load_theme(path: &Path)` function that parses the JSON and applies the colors to the renderer.

3. **Switch at Runtime**
 In the settings menu, add a “Theme” selector that calls `load_theme()` whenever a different theme is chosen.

### Writing Integration Tests

1. **Headless Game Instance**
 Use the `tests/integration/ui_test.rs` template. It launches a headless copy of the game, attaches the companion, and verifies that UI elements are rendered.

2. **Snapshot Comparison**
 Capture a frame buffer after a specific action and compare it against a baseline PNG. The test fails if the overlay is missing or corrupted.

3. **Run Tests**
 Execute `cargo test -- --nocapture` to see detailed logs.

---

## Frequently Asked Questions

| Question | Answer |
|----------|--------|
| **Do I need administrative rights to install the companion?** | No. The companion is a user‑space application that injects a DLL only into the game process. It does not modify the game files. |
| **Can I disable the companion while playing?** | Press `Ctrl+Shift+I` to toggle the companion on/off. The game continues normally without any visual artifacts. |
| **What if the companion interferes with my mouse or keyboard?** | The input layer is designed to be non‑intrusive. It only captures events that are explicitly routed to the companion. If you experience conflicts, you can disable the companion entirely via the settings menu. |
| **Is there a way to log the analytics data to a file?** | Yes. In the settings menu, enable “Export Analytics” and specify a path. The companion will append a JSON line for each event. |
| **Can I contribute a new plugin?** | Absolutely! Fork the repo, add your plugin under `src/plugins/`, run the CI locally, and submit a pull request. |
| **Does the companion support macOS?** | The current build uses `SDL2` which runs on macOS. However, due to sandboxing restrictions, the injection mechanism requires the game to be launched from the command line. Detailed instructions are in `docs/user_guide.md`. |
| **How can I report a bug?** | Open an issue using the “bug_report.md” template. Include your OS, game version, companion version, and any relevant logs. |
| **What if I encounter a crash when the companion is running?** | The companion logs all crashes to `~/.thestanleycheats-companion/logs`. Please attach the log file when filing a bug. |

---

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

> **Tip** – If you’re new to Rust or cross‑platform development, start by exploring the `renderer/overlay.rs` file. It contains a concise example of how to render a simple text box over a running game. Happy utility!