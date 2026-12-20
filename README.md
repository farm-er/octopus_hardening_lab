# Octopus Hardening Lab

This project takes a fresh Kubernetes cluster and works on security hardening, we prefered to go by stages where every stage fixes a problem with findings, evidence and results so any one exploring a section of Kubernetes security can check the relevant stage.

## Status

The project is under work

## Project structure

```
octopus_hardening/
├── README.md                 # what the project is, how to reproduce, results table
├── stages/
│   ├── stage-00-baseline/
│   │   ├── README.md         # goal, steps, commands, findings, evidence index
│   │   ├── kustomization.yaml
│   │   ├── manifests/        # what this stage adds or patches
│   │   └── evidence/         # command outputs, scan JSON, Hubble lines, screenshots
│   ├── stage-01-network/
│   └── ...
├── findings/
│   └── F-001-flat-network.md     # one file per finding, linked from stage READMEs
├── report/
│   └── REPORT.md             # aggregated findings, before/after scores
└── scripts/
    ├── apply-stage.ps1       # apply stages 0..N in order
    └── collect-evidence.ps1  # run the scans and save outputs into evidence/
```

## Requirements

Our Octopus Infrastructure running see (need to add link to the other repo) or any similar cluster running on your machine.

- supported version of kubectl and helm on your machine (we need to organize our infrastructure in versions so we can provide a compatibility table with our infra verison without the inner versions so we keepp it clean)
