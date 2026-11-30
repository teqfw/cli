# @teqfw/cli

<img src="skills/teqfw-cli/assets/teqfw.png" alt="TeqFW" width="64">

[![npm version](https://img.shields.io/npm/v/@teqfw/cli)](https://www.npmjs.com/package/@teqfw/cli)
[![CI](https://github.com/teqfw/cli/actions/workflows/ci.yml/badge.svg)](https://github.com/teqfw/cli/actions/workflows/ci.yml)
[![License](https://img.shields.io/npm/l/@teqfw/cli)](LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-included-blue)](skills/teqfw-cli/SKILL.md)

> **Human-governed. Agent-built. Agent-ready.**

`@teqfw/cli` is the optional standard Node.js process host for TeqFW
applications. Its `teq` executable composes the application, starts declared
components, selects a command, and coordinates execution and shutdown.

## Why use it

A shared process host lets applications run finite maintenance commands and long-running services with the same composition and lifecycle conventions.
Packages contribute command and lifecycle metadata; the host retains control
of composition and process status. CLI loads configuration before starting
participants and shuts them down in reverse startup order.

## Getting started

Requires Node.js 20 or newer. In a host application, install the package as a
production dependency and list available commands:

```sh
npm install @teqfw/cli
npm exec -- teq help
```

The output includes the built-in `cfg:sort` command. npm also makes `teq`
available in package scripts. Application commands come from installed package
metadata; for example, `teq web:start` requires a package that declares it.
Use `teq version` to print the host application's version.

## Agent Skill

The package includes the version-matched [teqfw-cli skill](skills/teqfw-cli/SKILL.md),
with composition, command, configuration, and lifecycle contracts. A host can
mount the installed skill in its own catalog:

```sh
mkdir -p .agents/skills
ln -s ../../node_modules/@teqfw/cli/skills/teqfw-cli .agents/skills/teqfw-cli
```

A globally installed skill is another option. Installing the npm package does
not automatically activate the skill; the local mount tracks the installed version.

## Scope and limitations

The host owns the Container configurator and default command; plugins do not
configure the Container or set process exit status. CLI is optional and applies
to Node.js hosts, not browser runtimes. Runtime modules under `src/` are
DI-addressed rather than a direct import API. See the skill for explicit host
selection, dotenv options, signals, and command integration.

## Part of Tequila Framework

Tequila Framework (TeqFW) is an open-source JavaScript platform for building and
evolving modular web applications with AI coding agents under human direction.
Alex Gusev created and governs the platform; Codex agents write and maintain its
code under his direction. Package Agent Skills give coding agents version-matched
guidance; deployed applications do not require an agent to run.

[TeqFW website](https://teqfw.com/) · [TeqFW packages](https://github.com/teqfw) ·
[ADSM](https://leanpub.com/adsm-en) ·
[Platform Agent Skill on npm](https://www.npmjs.com/package/@flancer32/skill-teqfw-platform) ·
[Alex Gusev](https://wiredgeese.com/) · [GitHub](https://github.com/flancer64)

## License

[Apache License 2.0](LICENSE).
