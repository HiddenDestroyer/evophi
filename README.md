> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

<div align="center">

<h1 id="services">
  <a href="https://github.com/Koishi-CE" target="_blank">
    <img src=".github/assets/koishi-ce-wordmark.svg" alt="Koishi-CE" width="514">
    <br>
    <img src=".github/assets/services-wordmark.svg" alt="Services" width="257">
  </a>
</h1>

[![CI](https://img.shields.io/github/actions/workflow/status/Koishi-CE/services/ci.yml?style=flat-square&label=CI)](https://github.com/Koishi-CE/services/actions/workflows/ci.yml)
&emsp;
[![codecov](https://img.shields.io/codecov/c/gh/Koishi-CE/services?style=flat-square&logo=codecov)](https://codecov.io/gh/Koishi-CE/services)
&emsp;
[![Bun](https://img.shields.io/badge/runtime-Bun-f472b6?style=flat-square&logo=bun)](https://bun.sh)
&emsp;
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](./LICENSE)

<p>
  <a href="#列表">List</a> •
  <a href="#开发">Development</a> •
  <a href="#许可与来源">License & Provenance</a> •
  <a href="#english">English</a>
</p>

</div>

> [!NOTE]\
> A collection of plugins that provide foundational services to other Koishi plugins, built for [Koishi-CE](https://github.com/Koishi-CE/koishi). For its scope and engineering ground rules, see [docs/reference/architecture.md](./docs/reference/architecture.md).

---

## List

| Package | Description |
| --- | --- |
| [am-i-alt](./packages/am-i-alt) | Am I an alt? A cross-platform alt-account detection service: heuristic verdicts based on Discord account age / QQ level / Telegram ID distribution, combined with the binding table to give a cross-platform conclusion; injects the `ctx.amIAlt` service |
| [cron](./packages/cron) | Scheduled task service: `ctx.cron(input, callback)` registers recurring tasks from cron expressions, scheduled natively via Bun.cron, immune to the upstream `setTimeout` 32-bit overflow storm bug, with support for `tz` timezone configuration |
| [puppeteer](./packages/puppeteer) | Browser service built on puppeteer-core: `ctx.puppeteer` (open pages / render screenshots / SVG), `ctx.canvas` (2D drawing translated through CDP and executed in-page, zero native dependencies), and the `component:html` component |

The three packages are independent of one another (no mutual dependencies), all ESM-only, with `peerDependencies` pointing at `@koishi-ce/koishi ^1.0.0`.

---

## Development

```bash
bun install          # 仓根执行一次
bun run check        # 全量门禁：lint → typecheck → test → 自研门禁五连（提交前必跑）
bun run build        # 按包构建（产物 packages/*/lib/index.mjs + .d.ts）
bun test             # 全量测试
```

- Development handbook (environment / the eight-part gate composition / coding conventions / how to write tests / known pitfalls): [docs/guides/development.md](./docs/guides/development.md)
- Repository structure and dependency discipline: [docs/reference/architecture.md](./docs/reference/architecture.md)
- Release process (changesets + CI release chain): [docs/process/release.md](./docs/process/release.md)
- Contributing guide: [.github/CONTRIBUTING.md](./.github/CONTRIBUTING.md); standing repository conventions: [AGENTS.md](./AGENTS.md)

**Every change in this repository goes through a PR; pushing directly to `main` is not allowed**; merges are carried out by maintainers.

---

## License & Provenance

All packages are **MIT** (root [LICENSE](./LICENSE)), with no license-based partitioning. Provenance of each package:

| Package | Source | Copyright |
| --- | --- | --- |
| `@koishi-ce/plugin-am-i-alt` | Adopted from the community plugin `koishi-plugin-am-i-alt` (Oppenheymu), rewritten to this repository's standards | © 2026-present Oppenheymu and Koishi-CE contributors |
| `@koishi-ce/plugin-cron` | Migrated in from [Koishi-CE/koishi](https://github.com/Koishi-CE/koishi) (upstream originates from [koishijs/koishi](https://github.com/koishijs/koishi)) | © 2019-present Shigma and Koishijs contributors; © 2026-present Koishi-CE contributors |
| `@koishi-ce/plugin-puppeteer` | Refactored and ported from `packages/core` of [koishijs/koishi-plugin-puppeteer](https://github.com/koishijs/koishi-plugin-puppeteer) | © Shigma et al.; © 2026-present Oppenheymu and Koishi-CE contributors |

Every hand-written source file carries an SPDX identifier header (enforced by `check:spdx`); for detailed provenance and port baselines, see each package's README and section 7 of [docs/reference/architecture.md](./docs/reference/architecture.md).

---

## English
Services is the **service-plugin** monorepo of the [Koishi-CE](https://github.com/Koishi-CE) organization: it collects Koishi plugins that provide foundation services to other plugins — `ctx.amIAlt`, `ctx.cron`, `ctx.puppeteer`, `ctx.canvas` and friends. All packages are ESM-only, Bun-first, and published under the `@koishi-ce` scope with `peerDependencies` pointing at `@koishi-ce/koishi`.

Every change goes through a pull request; `main` is protected by repository rulesets (signed commits, linear history, merge queue, required status checks). Start with [docs/guides/development.md](./docs/guides/development.md) for the toolchain and gate layout; [docs/reference/architecture.md](./docs/reference/architecture.md) describes the package layout and dependency discipline.

*Not affiliated with the official Koishijs organization. Koishi-CE packages are community redistributions; see the [Koishi-CE project](https://github.com/Koishi-CE/koishi) for details.*


---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
