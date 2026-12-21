# ctrlX PLC Engineering: Scripting API

Automate PLC project tasks (build, deploy, debug, variable access) via the
CODESYS Script Engine built into **ctrlX WORKS / ctrlX PLC Engineering**.

## ⚠️ Verfügbarkeit (ctrlX WORKS 4.6.x)

`CODESYSScript.exe` ist in der Standardinstallation von ctrlX WORKS **nicht vorhanden**.

- Launcher: `C:\Program Files\ctrlX WORKS\ctrlxworks.Studio.Launcher.exe`
- Kein `CODESYS\`-Unterordner mit Skript-Engine

→ **Für Automatisierung die Engineering REST API (port 9002) verwenden:**
- Build, Download, Start: `recipes/plc/deploy-and-start.md`
- POUs/GVLs anlegen und editieren: `recipes/plc/create-pou-gvl.md`
- API-Referenz (alle Job-Typen, Ports, nodeUrl): `reference/apps/plc/engineering-api-v2.md`

## Open and build an older project in ctrlX PLC Engineering 4.x

Verified with ctrlX PLC Engineering 4.6.3 and Engineering REST API 2.11.0
using an offline ARM64 project from ctrlX PLC 3.6.3.

1. Inspect the active file and compiler via `GET /projects/current`. Discover
   the device and application names from `GET /devices` and its children; do
   not assume the device is named `Device`. Confirm the application is offline.
   Save intended pending edits and back up the project before updating it.
2. Submit `ProjectJob` via `POST /jobs` with `action: Close` and wait for
   `Done`. Then submit `ProjectJob` with `action: Open`, the original file
   `path`, and `projectEnvironment: SetAllToNewest`. Poll `GET /jobs/{id}`
   after each job and stop on `Failed` or timeout. This can update the compiler
   and device descriptions, not just library references.
3. Check `compilerVersion` in `GET /projects/current` and `deviceInfo.version`
   in `GET /devices/{encodedDevicePath}` separately from `profileName`. In the
   tested case, the compiler moved to `3.5.21.60` and the ARM64 device
   description to `4.6.20.0`, but `profileName` still read `ctrlX PLC 3.6.3`.
   Report a remaining old profile label; do not claim that it changed.
4. Read `GET /devices/{encodedLibraryManagerPath}` and its library children
   to check `effectiveVersion` and `resolutionInfo`. Append `library-manager`
   to the discovered application path and URL-encode the entire path, including
   the child name when reading a library. Compare against installed versions
   from `GET /library-repositories/System` if a reference does not resolve.
   A 4.x product version does not imply 4.x library versions: in the tested
   setup `Standard` and `IoStandard` remained on 3.5.x and the unresolved
   `3SLicense` resolved to `3.5.21.50`. Do not replace libraries by major
   version alone.
5. Run `BuildJob` with `action: GenerateCode`. Require both `state: Done`
   and zero compiler errors in `jobResultInfo`. Save with `ProjectJob`
   (`action: Save`) and verify the project and resolved references after
   reopening without another update (`projectEnvironment: DoNotUpdate`).
   No device login or download is needed for an offline build.

If `GenerateCode` reports an invalid project handle (`-1`), check the IDE
Messages pane for underlying diagnostics before retrying the same request.
In the tested older project, the IDE reported `C0510` for an unavailable
compiler and missing library versions. If the original target environment
must remain unchanged, validate the POU in a separate offline project using
the installed compiler. That validates the POU, not the original project's
build or runtime behavior.

Falls `CODESYSScript.exe` doch vorhanden ist (andere Installation):

```
"C:\Program Files\Bosch Rexroth\ctrlX WORKS\CODESYS\CODESYSScript.exe" script.py
```

The script engine is a Python interpreter embedded in ctrlX WORKS. Scripts run
in the same process as the IDE, so all CODESYS automation objects are available.

---

## 1. Open a Project and Build

```python
# Open project
proj = projects.open(r"C:\MyProject\MyProject.project")

# Find Application node
app = proj.find("Application", recursive=True)[0]

# Compile — errors appear in the CODESYS message window
result = app.build()
if result.has_errors:
    raise RuntimeError("Build failed")
```

---

## 2. Deploy to ctrlX (Download + Start)

The device connection (IP, credentials) must be configured in the project's
device object beforehand.

```python
# Login — OnlineChangeOption.Try = use online change if possible, else full download
online = app.device.login(OnlineChangeOption.Try, True)

# Download application to controller
online.download()

# Start PLC program
online.start()
```

To stop and disconnect cleanly:

```python
online.stop()
online.logout()
proj.close()
```

---

## 3. Online Change (code update without full stop)

```python
# Modify a POU's code in the open project
pou = proj.find("FB_MyBlock", recursive=True)[0]
pou.textual_code = "rOut := rIn * 1.5;"

# Build with online change
app.build()
online = app.device.login(OnlineChangeOption.Try, True)
online.download()   # applies as online change if compatible
```

---

## 4. Read and Write Variables at Runtime

```python
# Read a variable (use dot-notation: POU.Variable or GVL.Variable)
val = online.read_value("GVL.rSetpoint")
print(f"rSetpoint = {val}")

# Write a variable
online.write_value("GVL.rSetpoint", 42.5)

# Read a struct member
temp = online.read_value("PRG_Main.stData.rTemperature")
```

---

## 5. Breakpoints and Step Debugging

> Interactive single-step debugging requires the IDE. Via script, breakpoints
> can be set/cleared and execution resumed.

```python
# Set breakpoint at line 15 in FB_MyBlock
online.set_breakpoint("FB_MyBlock", 15)

# Resume execution after hitting a breakpoint
online.resume()

# List active breakpoints
for bp in online.breakpoints:
    print(bp)

# Clear a specific breakpoint
online.clear_breakpoint("FB_MyBlock", 15)
```

---

## 6. Create POUs Programmatically

```python
app = proj.find("Application", recursive=True)[0]

# Create a new Function Block
fb = app.create_pou("FB_NewBlock", PouType.FunctionBlock, "StructuredText")

# Write declaration and implementation
fb.textual_declaration = """\
VAR_INPUT
    rIn : REAL;
END_VAR
VAR_OUTPUT
    rOut : REAL;
END_VAR
"""
fb.textual_code = "rOut := rIn * 2.0;"

proj.save()
```

---

## 7. Headless CI/CD (Batch)

```bat
@echo off
set CSPY="C:\Program Files\Bosch Rexroth\ctrlX WORKS\CODESYS\CODESYSScript.exe"
%CSPY% build_and_deploy.py
if errorlevel 1 (echo BUILD FAILED & exit /b 1)
echo Build and deploy OK
```

---

## Capability Overview

| Task                          | Via Script |
|-------------------------------|------------|
| Build / compile               | ✅          |
| Download to PLC               | ✅          |
| Online Change                 | ✅          |
| Start / Stop                  | ✅          |
| Read / Write variables        | ✅          |
| Set / clear breakpoints       | ✅          |
| Create POUs / FBs             | ✅          |
| Interactive step debugging    | ❌ IDE only |

---

## References

- [CODESYS ScriptEngine Reference](https://help.codesys.com/webapp/_cds_python_generic;product=ScriptEngine;version=4.4.0.0)
- [ctrlX AUTOMATION Community](https://developer.community.boschrexroth.com/)
