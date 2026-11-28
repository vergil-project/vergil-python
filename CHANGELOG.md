# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/)
and this project adheres to [Semantic Versioning](https://semver.org/).

## [1.0.7] - 2026-11-28

### CI

- stop granting actions: read to the security job (#97)
- read the automation App secrets from the automation environment (#100)

### Chores

- sync the managed files with the released templates (#99)
- refresh upstream inputs (#101)
- refresh upstream inputs (#105)
- sync the managed files with the released templates (#106)
- sync the managed files with the released templates (#107)
- sync the managed files with the released templates (#108)

### Features

- the daily agent audit (#103)

## [1.0.6] - 2026-11-17

### Chores

- sync the managed files with the released templates (#87)
- add the path-fence allowlist and say refresh PRs merge themselves (#89)
- refresh upstream inputs (#91)
- let a runtime.toml checksum change only with its series' version (#92)

## [1.0.5] - 2026-11-15

### CI

- move the nightly ops cron to the 01:xx UTC hour (#83)

### Chores

- sync the vergil-managed .gitignore block (#66)
- sync the vergil-managed .gitignore block (#71)
- refresh upstream inputs (#67)
- sync the hook guard shim with the managed copy (#77)
- sync the managed .claude/settings.json (#79)
- sync the managed files with the released templates (#81)

### Documentation

- note that validate-custom runs in PR CI as quality / custom (#64)
- steering and settings sweep (epic 558) (#69)
- say the runtime.toml header comes from RUNTIME_HEADER (#73)
- sync the template's build/ exception line (#75)

## [1.0.4] - 2026-10-26

### CI

- stop passing container-tag to cd-release (#44)
- run the upstream refresh nightly (#58)

### Chores

- sync the vergil-managed .gitignore block (#49)

### Documentation

- update the runtime package pattern for the per-series, derived runtime (#42)

### Features

- build one package per listed series, refreshed by an upstream-refresh hook (#56)
- add a new leading-edge series once the version window has it (#57)

## [1.0.3] - 2026-10-22

### Chores

- repo hook
- add the report-only dependabot.yml (#33)

### Features

- move the runtime series to CPython 3.15 (#35)

## [1.0.2] - 2026-10-21

### CI

- run the update-deps hook tests via scripts/bin/validate-custom (#19)

### Chores

- repo hook
- turn off Claude Code co-author attribution (#24)

### Documentation

- describe the dependency-update hook and stop duplicating the runtime pin (#20)
- list scripts/bin/validate-custom in the repository layout (#22)

### Features

- publish one runtime package per Python series (#27)

## [1.0.1] - 2026-10-16

### Documentation

- update release status and document the release flow (#10)

### Features

- add the dependency-update hook for the PBS runtime pin (#12)

## [1.0.0] - 2026-10-07

### Bug fixes

- use secrets: inherit so package-sign receives the environment secrets (#4) (#5)

### Chores

- step 3 - vergil.toml
- step 4 - config files
- step 6 - CI/CD workflows

### Features

- vergil-python runtime package (pinned PBS CPython 3.14.8) (#3)
