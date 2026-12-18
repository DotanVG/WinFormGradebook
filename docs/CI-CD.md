# WinForm Gradebook: CI/CD

![CI/CD flow for WinForm Gradebook](ci-cd.svg)

> Snapshot: 2026-12-19. Inspected `master` at `c16114f2f596`. This page describes the observed process; it does not define new checks or deploy rules.

## What runs and where

### Build · local

- Open the solution on Windows in Visual Studio.

### QA · manual

- Run the DotanVeretzkyWinFormGradeBook project.
- No automated CI workflow or test suite found on master.

### Delivery · not verified

- No installer, release automation or hosted target was verified.

## Operational notes

See README and DotanVeretzkyWinFormGradeBook.sln. No example data was inspected.

The README documents how to run it, not how to deploy it.

## Source of truth

- [`README.md`](https://github.com/DotanVG/WinFormGradebook/blob/master/README.md)
