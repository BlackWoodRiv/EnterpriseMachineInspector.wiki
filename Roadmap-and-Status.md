## Compare the plan with actual evidence

[Project status](https://github.com/BlackWoodRiv/EnterpriseMachineInspector/blob/main/docs/project-status.md) is the evidence-backed snapshot. It shows each delivery criterion and separates implementation from fixture and Windows evidence. It is not a release-readiness percentage.

[Master Plan](https://github.com/BlackWoodRiv/EnterpriseMachineInspector/blob/main/EMI-MASTER-PLAN-v1.0.0.md) defines the product and release gates. [Development Status](https://github.com/BlackWoodRiv/EnterpriseMachineInspector/blob/main/DEVELOPMENT-STATUS.md) tracks ongoing work, owners and exact evidence. [CI workflow audit](https://github.com/BlackWoodRiv/EnterpriseMachineInspector/blob/main/docs/ci-workflow-audit.md) separates historical failures from current checks.

## Module completion queue

[Wave H: 60 module-completion tasks](https://github.com/BlackWoodRiv/EnterpriseMachineInspector/blob/main/docs/module-completion-wave-h.md) maps unfinished work across 39 modules. The queue names concrete acceptance tests, dependencies and external prerequisites. Creation of a task does not raise its module percentage. Follow the [remaining Wave G gates](https://github.com/BlackWoodRiv/EnterpriseMachineInspector/blob/main/docs/module-completion-wave-g-open-gates.md) for carryovers and the [current source-of-truth status](https://github.com/BlackWoodRiv/EnterpriseMachineInspector/blob/main/docs/project-status.md) for the latest verified counts.

## What the hosted checks prove

- [IIS and application-log fixture](https://github.com/BlackWoodRiv/EnterpriseMachineInspector/actions/runs/48318888833/job/148355670992): isolated IIS configuration and synthetic W3C observations reached the EMI analyzers. Effective shared IIS configuration and live discovery are not verified.
- [Windows Event Log fixture](https://github.com/BlackWoodRiv/EnterpriseMachineInspector/actions/runs/48325629998/job/148379815230): a synthetic channel verified UTC and level filtering, permission denial, unchanged records and cleanup. Structured fields survived an injected message-format failure; the real Application channel was not read.

A clean hosted smoke does not substitute for the full OS and privilege matrix, desktop Excel, signing or operator acceptance. Use synthetic examples only; never publish real reports or credentials here.

[[Home]]