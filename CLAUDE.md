# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

The Plugin Freedom System is an AI-assisted JUCE plugin development system enabling conversational creation of professional VST3, AU, and AAX audio plugins for macOS. It uses a contract-based architecture where immutable specifications drive implementation through specialized subagents.

## Build Commands

### Building a Plugin

```bash
# Full build and installation (7-phase pipeline)
scripts/build-and-install.sh <PluginName>

# Build only (skip installation)
scripts/build-and-install.sh <PluginName> --no-install

# Force CMake reconfiguration (deletes build/ first)
scripts/build-and-install.sh <PluginName> --reconfigure

# Verbose output with detailed logs
scripts/build-and-install.sh <PluginName> --verbose

# Dry run (show commands without executing)
scripts/build-and-install.sh <PluginName> --dry-run
```

Build logs are saved to: `logs/<PluginName>/build_TIMESTAMP.log`

### Testing

```bash
# Run validation tests (pluginval)
/test <PluginName>

# Manual DAW testing
/show-standalone <PluginName>  # Opens plugin UI for visual inspection
```

## Core Architecture Concepts

### Contract-Based Development

Every plugin has immutable contracts in `plugins/<PluginName>/.ideas/`:

- **creative-brief.md** - Vision, sonic goals, UX principles, product name
- **parameter-spec.md** - Complete parameter definitions (IDs, types, ranges, defaults, mappings)
- **architecture.md** - DSP design, signal flow, processing components
- **plan.md** - Implementation strategy, complexity score, phase breakdown

These contracts are **single source of truth** during implementation. All stages reference the same specs to prevent drift.

### Stage-Based Implementation

Implementation progresses through 3 stages, each handled by a specialized subagent:

1. **Stage 1 - Build System Ready** (`foundation-shell-agent`)
   - Creates CMakeLists.txt and project structure
   - Implements all APVTS parameters from parameter-spec.md
   - Sets up state management (getStateInformation/setStateInformation)
   - **Does NOT compile** - just creates files

2. **Stage 2 - Audio Engine Working** (`dsp-agent`)
   - Implements processBlock and DSP algorithms
   - Maps parameters to audio processing
   - For complex plugins (complexity ≥3), implements incrementally by phases (2.1, 2.2, etc.)
   - **Does NOT compile** - just edits/creates files

3. **Stage 3 - UI Integrated** (`gui-agent`)
   - Integrates WebView HTML/CSS/JS from finalized mockup
   - Creates parameter bindings (relay system + attachments)
   - Configures CMakeLists.txt for WebView (juce_add_binary_data, JUCE_WEB_BROWSER=1)
   - **Does NOT compile** - just edits/creates files

**Critical:** Subagents NEVER run builds. The `plugin-workflow` orchestrator delegates to `build-automation` skill for compilation/validation after each stage.

### Validation After Each Stage

After stages 1-3 complete, `validation-agent` runs automatically:
- **Stage 1:** Compile-time validation only (APVTS parameters must compile)
- **Stage 2:** Compile-time + basic runtime validation (processBlock must work)
- **Stage 3:** Compile-time + enhanced runtime validation (UI integration + parameter binding tests)
- **Blocking:** If validation fails with `continue_to_next_stage: false`, workflow stops until issues resolved

Validation is continuous and automatic - no separate validation stage.

### Dispatcher Pattern

Each stage runs in a **fresh subagent context**:
- Orchestrator (`plugin-workflow` skill) loads contracts in parallel
- Constructs minimal prompt with plugin name + stage + Required Reading
- Invokes subagent via Task tool
- Waits for JSON report
- Runs validation-agent
- Executes checkpoint protocol (auto-commit, state update, menu/auto-progress)

**No context accumulation:** Clean separation prevents cross-contamination and minimizes token usage.

### Phase-Aware Dispatch (Complex Plugins)

For plugins with complexity ≥3, stages 2-3 implement incrementally:
- Orchestrator detects phases in plan.md (### Phase 2.1, ### Phase 2.2, etc.)
- Loops through phases sequentially
- Invokes subagent once per phase with phase-specific prompt
- Runs validation after each phase
- **Never send "Implement ALL phases"** - this causes compilation errors

### Checkpoint Protocol

After every stage/phase completion:
1. Verify state update (subagent updated .continue-here.md and PLUGINS.md)
2. Fallback state update (orchestrator updates if subagent didn't)
3. Invoke validation-agent (BLOCKING on runtime failures)
4. Auto-commit changes with git
5. Verify checkpoint completed successfully
6. Handle checkpoint (present menu in manual mode, or auto-progress in express mode)

### Workflow Modes

Set in `.claude/preferences.json`:

```json
{
  "workflow": {
    "mode": "express",        // "express" or "manual" (default: "manual")
    "auto_install": false,    // Auto-install after Stage 3 (default: false)
    "auto_package": false     // Auto-create PKG installer (default: false)
  }
}
```

- **Manual mode:** Present decision menu after each stage (full control)
- **Express mode:** Auto-progress through stages (2-3 min faster), drops to manual on any error
- **Command-line override:** `/implement <Name> --express` or `--manual`

## Required Reading (Critical Patterns)

Before generating ANY plugin code, agents MUST read: `troubleshooting/patterns/juce8-critical-patterns.md`

Key patterns enforced:
1. `juce_generate_juce_header()` MUST be called after `target_link_libraries()` in CMakeLists.txt
2. Prefer individual module headers (`#include <juce_audio_processors/juce_audio_processors.h>`) over `<JuceHeader.h>`
3. WebView requires `juce::juce_gui_extra` module + `JUCE_WEB_BROWSER=1` flag
4. Effects need input+output buses, instruments need output-only bus
5. APVTS manages UI ↔ Audio thread communication (never call processBlock from UI)
6. Parameter IDs must match between APVTS, UI bindings, and processing code
7. Use `juce::ParameterID { "id", 1 }` format (not bare string) in JUCE 8

## Project Structure

```
plugins/<PluginName>/
├── .ideas/                    # Contracts (immutable during impl)
│   ├── creative-brief.md
│   ├── parameter-spec.md
│   ├── architecture.md
│   ├── plan.md
│   └── mockups/
│       └── v[N]-ui.html       # Finalized UI mockup
├── Source/
│   ├── PluginProcessor.h/cpp  # APVTS, processBlock, DSP
│   └── PluginEditor.h/cpp     # WebBrowserComponent, parameter bindings
├── WebUI/                     # Production HTML/CSS/JS (extracted from mockup)
│   ├── index.html
│   ├── styles.css
│   └── app.js
├── CMakeLists.txt             # JUCE configuration
└── NOTES.md                   # Lifecycle timeline, known issues
```

Global files:
- `PLUGINS.md` - Plugin registry with status/version/type
- `.continue-here.md` - Active workflow state (only exists during paused workflows)
- `troubleshooting/` - Dual-indexed knowledge base (build-failures/, runtime-issues/, gui-issues/, patterns/)

## WebView UI System

Plugins use web-based interfaces (HTML/CSS/JS) rendered via JUCE's WebView:

### Mockup → Implementation Flow

1. **Mockup creation** (`ui-design-agent`): Creates `v[N]-ui.html` in `plugins/<Name>/.ideas/mockups/`
2. **Finalization** (`ui-finalization-agent`): Extracts HTML/CSS/JS to `WebUI/`, generates parameter-spec.md
3. **Integration** (`gui-agent` in Stage 3): Binds WebView to APVTS parameters via relay system

### Parameter Binding Architecture

```cpp
// PluginEditor.h
std::unique_ptr<juce::WebBrowserComponent> webView;
std::unordered_map<juce::String, float*> parameterRelays; // Thread-safe parameter cache

// JavaScript → C++ communication
webView->evaluateJavascript("receiveParameterUpdate('gain', 0.75)");

// C++ → JavaScript updates
timerCallback() {
    for (auto& param : parameterRelays) {
        float value = *param.second;
        webView->evaluateJavascript("receiveParameterUpdate('" + param.first + "', " + String(value) + ")");
    }
}
```

Parameter IDs in `parameter-spec.md` MUST match:
- APVTS parameter IDs in PluginProcessor
- HTML element IDs in v[N]-ui.html
- JavaScript relay keys in app.js

## Troubleshooting System

### Knowledge Base

`troubleshooting/` contains dual-indexed documentation:
- Categorized by problem type (build-failures/, runtime-issues/, gui-issues/, dsp-issues/)
- YAML frontmatter for fast lookup (tags, dates, severity)
- Captured via `/doc-fix` command after solving problems

### Investigation Tiers

Use `plugin-improve` skill's graduated research protocol:

1. **Level 0 (Inline):** Check error message, review recent changes (30 sec)
2. **Level 1 (Quick):** Search troubleshooting docs, scan contracts (1-2 min)
3. **Level 2 (Moderate):** Multi-file investigation, JUCE docs lookup (3-5 min)
4. **Level 3 (Deep):** Invoke `/research` for parallel multi-agent investigation (5-10 min)

### Common Build Issues

**JuceHeader.h not found:**
- Cause: Missing `juce_generate_juce_header()` in CMakeLists.txt
- Solution: Add after `target_link_libraries()`, before `target_compile_definitions()`

**WebView not working:**
- Cause: Missing `juce::juce_gui_extra` module or `JUCE_WEB_BROWSER=1` flag
- Solution: Add both to CMakeLists.txt

**Parameter binding broken:**
- Cause: ID mismatch between parameter-spec.md, APVTS, and HTML
- Solution: Verify IDs match exactly (case-sensitive)

## State Management

### Plugin Status States

Tracked in `PLUGINS.md`:
- **💡 Ideated** - Creative brief exists, no implementation
- **🚧 Stage N** - In development (specific stage number)
- **✅ Working** - Completed Stage 3, not installed
- **📦 Installed** - Deployed to system folders
- **🐛 Has Issues** - Known problems (combines with other states)

### Workflow State

When workflow pauses, `.continue-here.md` contains:
- Current plugin name
- Current stage/phase
- Workflow mode (manual/express)
- Next action
- Git checkpoint hash

Resume with: `/continue <PluginName>`

### State Reconciliation

If state files are inconsistent:
```bash
/reconcile <PluginName>  # Reconcile .continue-here.md ↔ PLUGINS.md ↔ contracts
```

## Slash Commands

### Development Workflow
- `/dream` - Brainstorm concept, create creative brief
- `/plan <Name>` - Research and design DSP architecture (Stage 0)
- `/implement <Name>` - Build plugin through stages 1-3
- `/continue <Name>` - Resume paused workflow
- `/improve <Name>` - Modify completed plugin (with versioning and regression testing)

### Quality Assurance
- `/test <Name>` - Run validation suite (pluginval)
- `/research [topic]` - Deep investigation (3-level protocol)
- `/doc-fix` - Document solved problems for knowledge base
- `/add-critical-pattern` - Add current problem to Required Reading

### Deployment
- `/install-plugin <Name>` - Install to system folders (~/.Library/Audio/Plug-Ins/)
- `/uninstall <Name>` - Remove binaries (keep source)
- `/show-standalone <Name>` - Preview UI in standalone mode
- `/package <Name>` - Create branded PKG installer

### Lifecycle Management
- `/clean` - Interactive cleanup menu (uninstall/reset/destroy)
- `/reconcile <Name>` - Reconcile state between planning and implementation
- `/clear-cache <Name>` - Clear validation cache
- `/reset-to-ideation <Name>` - Remove implementation, keep idea/mockups
- `/destroy <Name>` - Complete removal (with verified backup)

## Development Philosophy

### Contract Enforcement

Subagents MUST block immediately if contracts are missing or malformed:

```json
{
  "agent": "dsp-agent",
  "status": "failure",
  "outputs": {
    "error_type": "missing_contract",
    "contract_file": "parameter-spec.md"
  },
  "issues": [
    "BLOCKING ERROR: parameter-spec.md not found",
    "This contract is REQUIRED for Stage 2 implementation"
  ],
  "ready_for_next_stage": false
}
```

**Never guess or infer missing specifications** - contract violations should block implementation.

### Subagent Responsibilities

Subagents (foundation-shell-agent, dsp-agent, gui-agent):
- **DO:** Read contracts, create/edit source files, return JSON reports
- **DON'T:** Run cmake, run builds, test compilation, invoke builds themselves

Build verification is handled by orchestrator → build-automation skill after subagent completes.

### Version Management

Use semantic versioning on improvements:
- **Patch (1.0.X):** Bug fixes, no new features
- **Minor (1.X.0):** New features, backward compatible
- **Major (X.0.0):** Breaking changes (parameter removal/renaming, DSP algorithm changes)

`plugin-improve` skill handles:
- Automatic versioning (bumps version in CMakeLists.txt)
- Git-based state tracking (branches, commits)
- Backup verification before destructive operations
- Regression testing (rebuild + validation after changes)
- Changelog automation (CHANGELOG.md updates)

### Safety Features

1. **Validation is blocking:** Errors must be fixed before progressing
2. **Express mode drops to manual on errors:** No silent failures
3. **Backups verified before destruction:** `/destroy` requires clean git state + verified backup
4. **Regression testing on modifications:** `/improve` rebuilds and validates after changes
5. **State reconciliation available:** `/reconcile` fixes inconsistencies between state files

## Installation Locations

After `/install-plugin <Name>`, binaries are copied to:
- VST3: `~/Library/Audio/Plug-Ins/VST3/<ProductName>.vst3`
- AU: `~/Library/Audio/Plug-Ins/Components/<ProductName>.component`
- AAX: `~/Library/Application Support/Avid/Audio/Plug-Ins/<ProductName>.aaxplugin`

PRODUCT_NAME is extracted from CMakeLists.txt (may differ from directory name).

DAW caches are cleared automatically during installation (Logic, Ableton, Pro Tools).

## System Dependencies

Validated and installed via `/setup`:
- Xcode Command Line Tools (`xcode-select --install`)
- JUCE 8.0.0+ (audio plugin framework)
- Python 3.8+ (build scripts)
- CMake 3.15+ (build system)
- pluginval (plugin validation tool - VST3/AU only)
- AAX SDK (optional - for Pro Tools AAX format)
- Git

Configuration saved to: `.claude/system-config.json`

## Important Constraints

1. **Never modify contracts during implementation** - they are immutable after planning
2. **Never skip validation** - it runs automatically after each stage
3. **Never run builds from subagents** - only orchestrator delegates to build-automation
4. **Never send "Implement ALL phases" to subagents** - use phase-aware dispatch
5. **Always read Required Reading before code generation** - prevents repeat mistakes
6. **Always verify parameter ID consistency** - across parameter-spec.md, APVTS, and UI
