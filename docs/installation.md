# Installation and runtime prerequisites

## Required software

The README identifies WhiteboxTools 2.4.0 as the reference binary. Bash is required for the documented scripts; PowerShell can be used on Windows with the matching binary. The sample DEM/LAS data are generated synthetically by the patterns.

Obtain WhiteboxTools 2.4.0 from the official [WhiteboxTools project](https://www.whiteboxgeo.com/), selecting the correct OS/architecture archive and verifying its provenance. Extract it into a dedicated tools directory. Do not assume the historical Node-1 path exists on other machines.

Set the binary location explicitly:

Linux/macOS:
```bash
export WHITEBOX_TOOLS_BIN="/path/to/whitebox_tools"
"$WHITEBOX_TOOLS_BIN" --version
```

Windows PowerShell:
```powershell
$env:WHITEBOX_TOOLS_BIN = "C:\path\to\whitebox_tools.exe"
& $env:WHITEBOX_TOOLS_BIN --version
```

## Runtime validation boundary

Pattern 01 requests version/tool help and does not run terrain algorithms. The README says CI does not install WhiteboxTools or validate live CLI behavior; synthetic LAS/terrain algorithms remain pending against the exact 2.4.0 binary. Confirm the CLI spellings on the selected host before running scripts. Keep generated files in a disposable output directory.

**Status: vendor binary installation and path setup documented; terrain, hydrology, and LiDAR algorithm outputs remain unverified.**
