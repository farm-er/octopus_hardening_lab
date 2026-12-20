# Stage 01: Baseline

## Problem

You can't secure what you haven't measured.

## What this stage does

Deploys Online Boutique <tag> unchanged into `shop` and records its exposure.

## Reproduce

1. Restore the `cluster-ready` snapshot
2. kubectl apply -k stages/stage-01-baseline
3. Run the commands in "Measure"

## Findings

| ID | Finding | Severity | Standard |
| F-001 | No NetworkPolicies: every pod can reach every pod | High | NSA-CISA network separation |
| ... | (from the inventory and Kubescape output) |

## Scores (before)

Kubescape NSA: \_\_%

## Evidence

evidence/inventory.txt, evidence/kubescape-nsa.json, ...
