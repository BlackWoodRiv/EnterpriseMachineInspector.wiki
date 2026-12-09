## Scan finished with exit 1

An exit code of 1 can accompany a successfully written report with partial coverage. Check the printed folder and open that report rather than inferring a crash.

## HTML looks unchanged

Verify you are opening the `index.html` from a new scan. The application does not rewrite old reports, and `review` does not generate updated HTML. Check `emi version --json` for the source commit when the build provides it.

## Values are missing or denied

Check the selected modules and the current identity. Use `emi permissions --json` on Windows for supported permission probes; do not assume Administrator access fixes every gap. Do not collect or share production data merely to diagnose a missing field.

[Known test evidence and limits](https://github.com/BlackWoodRiv/EnterpriseMachineInspector/blob/main/docs/module-validation-evidence.md) · [CI audit](https://github.com/BlackWoodRiv/EnterpriseMachineInspector/blob/main/docs/ci-workflow-audit.md)

[[Home]]