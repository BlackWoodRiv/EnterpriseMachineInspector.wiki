## Read the report from its own directory

Open `index.html` from the exact report folder your scan created. The dashboard works offline; search, status filters and keyboard links help navigate it. Module details stay closed until opened. Execution coverage is not severity or compliance.

Use `emi validate --report DIRECTORY` to check integrity, not authorship. `emi review --report DIRECTORY` can produce limited JSON, CSV, text, NDJSON or XLSX views without a new scan. Exporting writes a separate bundle and leaves the original intact. Stable-field comparison requires you to confirm both reports describe the same machine.

[Review commands](https://github.com/BlackWoodRiv/EnterpriseMachineInspector/blob/main/docs/report-review.md) · [Formats and evidence boundaries](https://github.com/BlackWoodRiv/EnterpriseMachineInspector/blob/main/docs/report-export-matrix.md)

[[Home]]