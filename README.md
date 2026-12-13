# SlayThe‑Cheats

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-4f46e5?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-16a34a?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-e11d48?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-db2777?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-b45309?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
</div>

*A lightweight, extensible framework for detecting and neutralising unwanted game‑play modifications in real‑time.*

---

## Table of Contents

| # | Section | Description |
|---|---------|-------------|
| 1 | [Overview](#overview) | What the project does and why it matters |
| 2 | [Prerequisites](#prerequisites) | System requirements and dependencies |
| 3 | [Installation](#installation) | Step‑by‑step guide for getting the code up and running |
| 4 | [Quick Start](#quick-start) | Minimal example that demonstrates the core workflow |
| 5 | [Advanced Usage](#advanced-usage) | Detailed scenarios, custom rule creation and integration |
| 6 | [Configuration Options](#configuration-options) | Complete table of tunable parameters |
| 7 | [Supported Platforms](#supported-platforms) | Compatibility matrix for operating systems, runtimes and game engines |
| 8 | [Contributing](#contributing) | How to propose improvements, report bugs and submit pull requests |
| 9 | [License](#license) | Legal terms governing the use of this software |

---

## Overview

Modern multiplayer experiences rely on fair competition. When a player modifies a client in ways that give them an advantage, the integrity of the match is compromised and the community suffers. **SlayThe‑Cheats** is a **modular, real‑time detection engine** that runs alongside a game client or server and monitors for patterns that are indicative of prohibited alterations.

Key goals of the project:

* **Performance‑first** – the detection loop is designed to consume less than 1 % of a typical game frame budget on modern hardware.
* **Extensibility** – a plugin‑based architecture lets developers add new rule‑sets without touching the core.
* **Cross‑engine support** – works with Unity, Unreal, Godot and native C++ pipelines through a thin abstraction layer.
* **Transparency** – every detection event is logged with a reproducible proof‑of‑concept utility, making it easy for administrators to audit decisions.

The repository contains the core engine, a set of reference rule‑packs, and a small CLI utility for local testing.

---

## Prerequisites

Before cloning the repository, ensure that your development environment satisfies the following conditions:

| Component | Minimum Version | Reason |
|-----------|----------------|--------|
| **Operating System** | Windows 10 (64‑bit) / macOS 12 / Ubuntu 20.04 or newer | Provides the necessary system APIs for low‑level monitoring |
| **.NET SDK** | 7.0 | The engine is written in C# and targets .NET 7 for LTS support |
| **C++ Toolchain** | Visual Studio 2022 (Windows) / clang‑14 (Linux/macOS) | Required only if you compile native plugins |
| **Python** | 3.10+ (optional) | Used by the `slay-cli` helper for quick scriptable tests |
| **Git** | 2.30+ | For cloning and contributing |

Optional but recommended:

* **Docker** – for reproducing the CI environment locally.
* **Visual Studio Code** with the C# and C++ extensions – improves the editing experience.

---

## Installation

The following instructions assume a fresh system with the prerequisites already installed.

1. **Clone the repository**

   ```bash
 git clone https://github.com/your‑org/SlayThe‑Cheats.git
 cd SlayThe‑Cheats
   ```

2. **Restore .NET dependencies**

 The solution uses the standard NuGet workflow. Run the restore command from the repository root:

   ```bash
 dotnet restore
   ```

3. **Build the core library**

   ```bash
 dotnet build -c Release
   ```

 The compiled binaries will appear under `./artifacts/Release`.

4. **(Optional) Build native plugins**

 If you plan to use the C++ rule‑packs, open the `NativePlugins.sln` solution in Visual Studio (Windows) or run the makefile on Linux/macOS:

   ```bash
 cd NativePlugins
 mkdir build && cd build
 cmake .. -DCMAKE_BUILD_TYPE=Release
 make
   ```

 The resulting `.dll` / `.so` files are placed in `../artifacts/Native`.

5. **Install the CLI helper**

 The command‑line utility is distributed as a Python package for convenience.

   ```bash
 pip install -e ./slay-cli
   ```

 After installation, you should be able to run `slay` from any terminal.

6. **Verify the installation**

   ```bash
 slay --version
 # Expected output: SlayThe-Cheats CLI version 1.0.0
   ```

If any step fails, consult the **Troubleshooting** subsection at the end of the *Advanced Usage* section.

---

## Quick Start

Below is a minimal example that demonstrates how to initialise the detection engine, load a built‑in rule‑set and run a short monitoring session against a dummy process.

```csharp
using SlayTheCheats;
using SlayTheCheats.Rules;

// 1. Create a new engine instance
var engine = new DetectionEngine();

// 2. Load the default rule pack (covers common memory‑tampering patterns)
engine.LoadRulePack(RulePack.Default);

// 3. Attach the target process – replace with your own PID or launch a test executable
int targetPid = Process.GetCurrentProcess().Id;
engine.AttachToProcess(targetPid);

// 4. Subscribe to detection events
engine.OnViolationDetected += (sender, ev) =>
{
    Console.WriteLine($"[ALERT] {ev.RuleName} triggered at {ev.Timestamp}");
    Console.WriteLine($"  Details: {ev.Details}");
};

// 5. Run the engine for a short period
engine.Start();
await Task.Delay(TimeSpan.FromSeconds(10));
engine.Stop();

Console.WriteLine("Monitoring finished.");
```

**Explanation of the flow**

| Step | What happens | Why it matters |
|------|--------------|----------------|
| 1 | Instantiates the core `DetectionEngine`. | The engine coordinates all monitoring components. |
| 2 | Registers a collection of pre‑written detection rules. | Rules encapsulate the logic that decides whether an observed behaviour is suspicious. |
| 3 | Binds the engine to a specific OS process. | The engine needs a handle to read memory, intercept system calls, etc. |
| 4 | Registers a callback that receives a `ViolationEvent`. | Allows the host application to react (log, warn, disconnect). |
| 5 | Starts the monitoring loop, then stops after 10 seconds. | Demonstrates a controlled lifecycle for testing. |

Run the snippet with `dotnet run --project Samples/QuickStart`. You should see a series of console messages if the sample process exhibits any of the default rule conditions (e.g., unexpected memory writes).

---

## Advanced Usage

### Custom Rule Development

The framework encourages developers to author their own rules. A rule is simply a class that implements `IRule`. The following skeleton shows the required members:

```csharp
public sealed class MyCustomRule : IRule
{
    public string Id => "com.example.mycustomrule";
    public string Description => "Detects rapid injection of native libraries beyond a threshold.";

    // Called once when the rule is first registered.
    public void Initialise(IDetectionContext ctx) { /* allocate resources */ }

    // Core logic – executed each engine tick.
    public Violation? Evaluate()
    {
        // Example: inspect the list of loaded modules.
        var modules = ctx.GetLoadedModules();
        if (modules.Count(m => m.IsNative && m.LoadTime > ctx.StartTime) > 5)
        {
            return new Violation(this.Id, "Too many native modules loaded quickly.");
        }
        return null;
    }

    // Cleanup when the engine shuts down.
    public void Dispose() { /* free resources */ }
}
```

To register the rule:

```csharp
engine.RegisterRule(new MyCustomRule());
```

The rule receives a read‑only `IDetectionContext` that supplies helpers such as `GetMemoryRegions()`, `GetNetworkTraffic()` and `GetProcessInfo()`. By keeping the interface small, the engine remains portable across runtimes.

### Integrating with Game Engines

#### Unity

1. Add the compiled `SlayTheCheats.dll` to the `Assets/Plugins` folder.
2. In a MonoBehaviour, create and manage a `DetectionEngine` instance:

   ```csharp
 public class CheatMonitor : MonoBehaviour
 {
       private DetectionEngine _engine;

       void Awake()
       {
           _engine = new DetectionEngine();
           _engine.LoadRulePack(RulePack.Default);
           _engine.AttachToProcess(Process.GetCurrentProcess().Id);
           _engine.OnViolationDetected += HandleViolation;
           _engine.Start();
       }

       void OnDestroy()
       {
           _engine.Stop();
           _engine.Dispose();
       }

       private void HandleViolation(object sender, ViolationEvent ev)
       {
           Debug.LogWarning($"Cheat detected: {ev.RuleName}");
           // Optionally trigger an in‑game penalty or disconnect.
       }
 }
   ```

3. Build the project as usual; the engine will start automatically when the scene loads.

#### Unreal Engine

The C++ plugin located in `Plugins/Unreal/` provides a thin wrapper around the native detection core. After compiling the plugin with the Unreal Build Tool, expose a Blueprint node called **StartCheatDetection**. The node accepts a `ProcessHandle` and returns a `DetectionResult` structure that can be inspected in the editor.
