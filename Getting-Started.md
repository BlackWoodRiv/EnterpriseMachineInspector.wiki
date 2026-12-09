## Publish and run

Use the .NET SDK pinned in the repository. Publish the self-contained Windows x64 executable from the source checkout:

```powershell
dotnet publish src/EMI.Console -c Release -r win-x64 --self-contained -p:PublishSingleFile=true -p:DebugType=none -o artifacts/win-x64
```

In the published directory on Windows, run `.\emi.exe` to open the interactive menu. Option 4 shows module delivery progress. For scripting, `emi.exe plan --profile quick` previews the module selection and `emi.exe scan --profile quick` writes a new local report. Exit 1 may mean a successful report with partial coverage. Use the actual directory printed by the scan.

[Build and run commands](https://github.com/BlackWoodRiv/EnterpriseMachineInspector#quick-start-on-windows-x64) · [[Reports]]

[[Home]]