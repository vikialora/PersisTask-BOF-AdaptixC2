# PersisTask-BOF for AdaptixC2 / Kharon

A Beacon Object File (BOF) for Windows scheduled task persistence via COM objects. OPSEC-friendly — no `schtasks.exe` spawned.

Forked from [giovannicolonna/PersisTask-BOF-AdaptixC2](https://github.com/giovannicolonna/PersisTask-BOF-AdaptixC2) with bug fixes and an Adaptix `.axs` extension script.

## Bug Fixes

| Bug | Impact | Fix |
|-----|--------|-----|
| Impossible condition in `GetUserInfo()`: `if (*userStr == NULL && *userStr)` | Dead code, no cleanup on failure | Removed dead code |
| `KERNEL32$LocalFree()` used on `HeapAlloc`'d memory | Heap corruption / agent crash | Changed to `intFree()` |
| No NULL check on `userStr` before passing to COM calls | NULL BSTR passed to `put_UserId` crashes agent | Added NULL guard with graceful abort |

## Files

```
persistask.c          # Fixed BOF source
persistask.x64.o      # Compiled BOF (x64)
persistask.axs        # Adaptix extension script (Beacon/Kharon/Gopher)
Makefile              # Build config
common/               # Headers (beacon.h, bofdefs.h, taskschd.h)
```

## Usage

### Load Extension
1. Open Adaptix **AxScript Manager**
2. Load `persistask.axs`
3. Ensure `persistask.x64.o` is in the same directory

### Commands

**Create a persistence task:**
```
persistask-add --name <taskname> --cmd <command>
```

**Remove a task:**
```
persistask-remove --name <taskname>
```

### Example
```
persistask-add --name Updater --cmd C:\ProgramData\payload.exe
persistask-remove --name Updater
```

## How It Works

- Uses COM interfaces (`ITaskService`, `ITaskFolder`, `ITaskDefinition`) to interact with Windows Task Scheduler directly
- Creates a **logon trigger** task that runs as the current user
- No child process spawned — all COM calls happen inline

## Beacon APIs Used

| API | Purpose |
|-----|---------|
| `BeaconDataParse` | Parse packed arguments |
| `BeaconDataExtract` | Extract individual string args |
| `BeaconPrintf` | Output/error reporting |

All three are supported by Beacon, Kharon, and Gopher agents.

## Compile

```bash
make
```

Requires `x86_64-w64-mingw32-gcc` (mingw-w64).

## Supported Agents

- Beacon
- Kharon
- Gopher

Windows targets only.
