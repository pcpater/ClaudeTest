# Intercept C++ MFC DLL ↔ Delphi Communication

> **Branch:** `claude/intercept-cpp-delphi-comm-28uQ8`  
> **Date:** 2026-04-24  
> **Repo:** `pcpater/claudetest`

---

## Table of Contents

1. [Conversation Transcript](#conversation-transcript)
2. [Implementation Plan](#implementation-plan)

---

## Conversation Transcript

**User:**
> I have a c++ mfc dll which acts as a device simulator. It gets in and output
> from a Delphi app. There is a configurator binfile it reads at start. Can we
> intercept the communication between c++ app and Delphi app?

---

**Claude:** Explored the repository (found it empty — just README + .gitignore),
then asked three clarifying questions:

1. What communication mechanism does the DLL use to talk to the Delphi app?
2. What is the goal of the interception?
3. Do you have existing source code to add to this repo?

---

**User answers:**

| Question | Answer |
|----------|--------|
| IPC method | DLL exports (LoadLibrary / GetProcAddress) — Delphi loads the DLL directly and calls exported C functions |
| Goal | Log / monitor traffic — record all calls and data passing between the DLL and Delphi for debugging or analysis |
| Source code | Yes — will share the C++ DLL source |

> *Side note from user:* "There are no files yet. I want just to plan for now."

---

**Claude:** Wrote the initial plan (with-source path) and presented it for review.

---

**User:**
> Can we do without the source of the c++ dll?

---

**Claude:** Yes — updated the plan with a **binary-only path** using:

- `dumpbin /exports` to extract function names from the compiled DLL
- DLL Export Forwarding via `.def` (Option A — transparent, no logging) to verify the shim works
- Naked trampoline stubs (Option B) or Microsoft Detours (Option C) for call-name logging without knowing parameter types
- Incremental reverse-engineering (debugger breakpoints) to discover parameter types over time

---

**User:** Approved the plan.

---

**Claude:** Started Phase 1 implementation setup — interrupted by user.

---

**User:**
> Stop for now. I will doublecheck if the source is available. How can I read
> both plans — with and without source — later in a VS Code session on my
> laptop? Can you store the plans?

---

**Claude:** Explained the plan was in `/root/.claude/plans/` on the remote
machine and offered to commit it to the repo so it travels via `git pull`.

---

**User:**
> Please do. Please also add a full transcript of this conversation to it.

---

## Implementation Plan

### Context

A C++ MFC DLL acts as a device simulator. A Delphi application loads it via
`LoadLibrary`/`GetProcAddress` and calls its exported functions. The DLL also
reads a binary configurator file at startup. The goal is to non-invasively log
all calls (function name, parameters, return values, timestamps) passing
between the two sides — without modifying the Delphi app or the original DLL.

---

### Source Code Availability

**Source not required.** The proxy DLL can be built from the compiled binary
alone using the binary-only path described below. Having source enables richer
parameter logging; without it we can still log every call name, timestamp, and
(with extra reverse-engineering) parameter values.

---

### Approach: Proxy DLL (DLL Shim)

A **Proxy DLL** sits between Delphi and the real DLL:

```
Delphi app
   │  LoadLibrary("DeviceSimulator.dll")  ← loads the PROXY
   ▼
Proxy DLL  ──────────────────────────────────────────────────────┐
  • logs call + params                                            │
  • forwards to real DLL via GetProcAddress                       │
  • logs return value                                             │
   │  LoadLibrary("DeviceSimulator_real.dll")  ← loads real DLL  │
   ▼                                                              │
Real MFC DLL (renamed)  ◄────────────────────────────────────────┘
  • reads DeviceSimulator.bin at startup
  • performs actual device simulation
```

The Delphi app is untouched. The original DLL is simply renamed (`_real`
suffix). The proxy has the same filename and exports as the original.

---

### Repository Structure (to be created)

```
ClaudeTest/
├── OriginalDLL/          # Original MFC DLL source (user will add)
│   ├── DeviceSimulator.vcxproj
│   ├── *.cpp / *.h
│   └── DeviceSimulator.def   ← export list (key for proxy generation)
│
├── ProxyDLL/             # New proxy DLL project
│   ├── ProxyDLL.vcxproj
│   ├── dllmain.cpp       # DllMain: loads real DLL, initializes logger
│   ├── ProxyExports.cpp  # One stub per exported function
│   ├── Logger.h/.cpp     # Thread-safe timestamped logger
│   └── RealDLL.h         # HMODULE + FARPROC pointers for real DLL
│
├── ConfigReader/         # Standalone binary config parser
│   ├── ConfigReader.h/.cpp
│   └── main.cpp          # CLI tool to dump .bin file contents
│
└── docs/
    └── interception-plan.md  ← this file
```

---

### Binary-Only Path (no source needed)

#### Step 1 — Extract exports from the compiled DLL

```bat
dumpbin /exports DeviceSimulator.dll
```

This gives every exported function name and ordinal. A small Python script
converts this list into C++ proxy stub skeletons automatically.

#### Step 2 — Generate generic forwarding stubs

Without knowing parameter types, use one of two techniques:

**Option A — DLL Export Forwarding (zero logging, transparent)**

Write a `.def` file with forwarding directives:

```
EXPORTS
  SendCommand    = DeviceSimulator_real.SendCommand
  GetStatus      = DeviceSimulator_real.GetStatus
  ...
```

The linker builds a proxy DLL with no code at all — pure OS-level forwarding.
Use this to verify the rename/proxy approach works before adding logging.

**Option B — Naked trampoline stubs (call-name logging)**

Each stub is a `__declspec(naked)` function that:

1. Saves registers / flags
2. Logs the function name + timestamp (no param values)
3. Jumps to the real function via a stored `FARPROC` pointer

This logs every call without touching the stack layout, so calling convention
doesn't matter.

**Option C — Microsoft Detours (richest, easiest)**

[Microsoft Detours](https://github.com/microsoft/detours) patches the real
DLL's export table at runtime. Each hook function logs call + return, then
calls the original. No need to know parameter types for basic logging; types
can be added incrementally as they are reverse-engineered.

**Recommended order:** A → confirm proxy works → B or C for logging.

#### Step 3 — Reverse-engineer parameter types incrementally

Run the Delphi app with a debugger (x64dbg / WinDbg) attached, set breakpoints
on the real exports, and read the stack/registers to discover param types one
function at a time. Add typed logging to each stub as types become known.

---

### With-Source Path (once DLL source is available)

When the C++ MFC DLL source is added to `OriginalDLL/`:

1. Read the `.def` file (or all `__declspec(dllexport)` declarations in headers)
   to get the exact function signatures with parameter types.
2. A Python script generates fully-typed proxy stubs — one per export — in
   `ProxyDLL/ProxyExports.cpp`.
3. Each stub logs all parameters with correct types (integers, strings, buffer
   hex dumps, structs), calls the real function, and logs the return value.
4. Parse the binary configurator file using the exact struct layout the DLL
   uses — producing human-readable `ConfigReader.exe` output.

---

### Component Details

#### `dllmain.cpp` — Proxy entry point

- `DllMain(DLL_PROCESS_ATTACH)`:
  - Open log file (timestamped, e.g. `intercept_20260424_120000.log`)
  - `LoadLibrary("DeviceSimulator_real.dll")` → store `HMODULE g_hReal`
  - Resolve all exported function pointers via `GetProcAddress`
- `DllMain(DLL_PROCESS_DETACH)`: flush + close log, `FreeLibrary(g_hReal)`

#### `ProxyExports.cpp` — Per-export stubs (with-source example)

```cpp
// Original export: int __stdcall SendCommand(int deviceId, BYTE* buf, int len)
typedef int (__stdcall *PFN_SendCommand)(int, BYTE*, int);
static PFN_SendCommand real_SendCommand = nullptr;

extern "C" __declspec(dllexport)
int __stdcall SendCommand(int deviceId, BYTE* buf, int len) {
    Logger::Log("SendCommand", "deviceId=%d len=%d data=%s",
                deviceId, len, HexDump(buf, len).c_str());
    int ret = real_SendCommand(deviceId, buf, len);
    Logger::Log("SendCommand", "-> return %d", ret);
    return ret;
}
```

#### `Logger.h/.cpp` — Thread-safe logger

- Uses `CRITICAL_SECTION` (or `std::mutex`) to guard file writes
- Each line: `[ISO-timestamp] [thread-id] FUNC_NAME direction params`
- Configurable: file path, also optionally `OutputDebugString` for VS debugger
- `HexDump(BYTE*, int)` utility for buffer parameters

#### `ConfigReader/` — Binary config parser

- Reads the `.bin` file the real DLL loads at startup
- Initially: hex dump + best-effort structure detection (magic bytes, known offsets)
- Once DLL source is available: implement the exact struct layout
- CLI tool: `ConfigReader.exe DeviceSimulator.bin` → human-readable output

---

### Deployment Steps (once built)

1. Build `DeviceSimulator_real.dll` from original source (or rename the binary)
2. Build `DeviceSimulator.dll` (the proxy) — same exports, same calling conventions
3. Place both DLLs and the `.bin` config file in the Delphi app's working directory
4. Run Delphi app normally → `intercept_*.log` is written automatically

---

### Implementation Phases

| Phase | Work | Depends on |
|-------|------|------------|
| 1 | Repo structure, Logger, dllmain skeleton | Nothing |
| 2 | `dumpbin` export list → Python generator → forwarding `.def` (Option A) | Compiled DLL binary |
| 3 | Replace forwarding stubs with naked trampolines or Detours hooks (Option B/C) | Phase 2 |
| 4 | ConfigReader: hex-dump `.bin` file, identify structure offsets with a hex editor | `.bin` file |
| 5 | Incrementally add typed param logging as types are reverse-engineered | Phase 3 |
| 5b | (if source available) Generate fully-typed stubs + ConfigReader from source | DLL source |

---

### Verification

- Build both DLLs with matching export names and calling conventions
- Run Delphi app; confirm no crash (proxy loaded successfully)
- Inspect `intercept_*.log`: every call should appear with params and return value
- Use `dumpbin /exports DeviceSimulator.dll` to verify proxy exports match originals
- Run `ConfigReader.exe` against the `.bin` file and verify output is intelligible

---

### Key Risk

**Calling convention mismatch**: Delphi default is `register` (Delphi-specific)
for Delphi-to-Delphi calls, but when it uses `GetProcAddress` it expects the
convention declared in the DLL's header (usually `__stdcall` or `cdecl` for
C-exported functions). Must match exactly to avoid stack corruption. Once the
DLL source is shared, verify all export declarations carefully.
