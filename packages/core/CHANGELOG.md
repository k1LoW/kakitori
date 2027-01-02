# Changelog

## [v0.21.2](https://github.com/k1LoW/kakitori/compare/packages/core/v0.21.1...packages/core/v0.21.2) - 2027-01-02

### Dependency Updates ⬆️
- chore(deps-dev): bump vite from 6.4.5 to 6.4.6 in /site by @dependabot[bot] in https://github.com/k1LoW/kakitori/pull/154
### Other Changes
- chore(deps-dev): bump happy-dom from 20.9.0 to 21.0.4 in /packages/core by @k1LoW in https://github.com/k1LoW/kakitori/pull/151
- chore(deps-dev): update pnpm-lock.yaml for vite 6.4.6 by @k1LoW in https://github.com/k1LoW/kakitori/pull/155

## [v0.21.1](https://github.com/k1LoW/kakitori/compare/packages/core/v0.21.0...packages/core/v0.21.1) - 2026-11-18

### Dependency Updates ⬆️
- chore(deps-dev): bump vitest from 4.1.0 to 4.1.11 by @dependabot[bot] in https://github.com/k1LoW/kakitori/pull/144
- chore(deps-dev): bump zod from 3.24.4 to 4.6.6 by @dependabot[bot] in https://github.com/k1LoW/kakitori/pull/148
- chore(deps-dev): bump vite from 6.4.3 to 6.4.5 by @dependabot[bot] in https://github.com/k1LoW/kakitori/pull/149

## [v0.21.0](https://github.com/k1LoW/kakitori/compare/packages/core/v0.20.0...packages/core/v0.21.0) - 2026-07-29

### New Features 🚀
- feat(core): opt-in continuous annotation strip for multi-cell furigana by @k1LoW in https://github.com/k1LoW/kakitori/pull/141
### Fix bug 🐛
- fix(core): capture the stroke pointer on hanzi-writer's SVG, not the layer by @k1LoW in https://github.com/k1LoW/kakitori/pull/142

## [v0.20.0](https://github.com/k1LoW/kakitori/compare/packages/core/v0.19.0...packages/core/v0.20.0) - 2026-07-21

### Breaking Changes 🛠
- fix(core): base tome pause on a release-point neighborhood radius by @k1LoW in https://github.com/k1LoW/kakitori/pull/139
### Other Changes
- docs(skills): add delete + list ops to register-kakitori-questions by @k1LoW in https://github.com/k1LoW/kakitori/pull/137

## [v0.19.0](https://github.com/k1LoW/kakitori/compare/packages/core/v0.18.3...packages/core/v0.19.0) - 2026-07-20

### Breaking Changes 🛠
- fix(core): loosen stationary tail tolerance to 2 units for tome detection by @k1LoW in https://github.com/k1LoW/kakitori/pull/133
### New Features 🚀
- feat(core): add endingNgColor to distinguish tome/hane/harai mistakes by @k1LoW in https://github.com/k1LoW/kakitori/pull/136

## [v0.18.3](https://github.com/k1LoW/kakitori/compare/packages/core/v0.18.2...packages/core/v0.18.3) - 2026-07-20

### Fix bug 🐛
- fix(core): clamp direction dot product so confidence stays in [0, 1] by @k1LoW in https://github.com/k1LoW/kakitori/pull/131
- fix(core): own the writer's touch gesture so scroll can't steal strokes by @k1LoW in https://github.com/k1LoW/kakitori/pull/129

## [v0.18.2](https://github.com/k1LoW/kakitori/compare/packages/core/v0.18.1...packages/core/v0.18.2) - 2026-07-19

### Fix bug 🐛
- fix(core): route block undo to the cell being written, not the captured one by @k1LoW in https://github.com/k1LoW/kakitori/pull/127
### Other Changes
- feat(data): add strokeEndings for grade2 kanji by @k1LoW in https://github.com/k1LoW/kakitori/pull/124

## [v0.18.1](https://github.com/k1LoW/kakitori/compare/packages/core/v0.18.0...packages/core/v0.18.1) - 2026-07-19

### Breaking Changes 🛠
- docs(skills): align kakitori-page skill with question API rename by @k1LoW in https://github.com/k1LoW/kakitori/pull/117
### Other Changes
- feat(data): export ./package.json so consumers can read the version by @k1LoW in https://github.com/k1LoW/kakitori/pull/119
- docs(skills): add kakitori.page question registration skill by @k1LoW in https://github.com/k1LoW/kakitori/pull/121
- docs(skills): guide create-kakitori-questions example sentences by @k1LoW in https://github.com/k1LoW/kakitori/pull/123

## [v0.18.0](https://github.com/k1LoW/kakitori/compare/packages/core/v0.17.1...packages/core/v0.18.0) - 2026-07-11

### Breaking Changes 🛠
- feat(core): expose per-mistake breakdown via CharResult.mistakeEvents by @k1LoW in https://github.com/k1LoW/kakitori/pull/115

## [v0.17.1](https://github.com/k1LoW/kakitori/compare/packages/core/v0.17.0...packages/core/v0.17.1) - 2026-07-11

### Other Changes
- fix(skills): satisfy oxlint curly rule in validate.mjs by @k1LoW in https://github.com/k1LoW/kakitori/pull/114

## [v0.17.0](https://github.com/k1LoW/kakitori/compare/packages/core/v0.16.1...packages/core/v0.17.0) - 2026-07-10

### New Features 🚀
- feat(core): expose outlineShown on CharResult by @k1LoW in https://github.com/k1LoW/kakitori/pull/111
### Other Changes
- feat(data): let set-stroke-endings skip already-configured chars by @k1LoW in https://github.com/k1LoW/kakitori/pull/108
- feat(data): add strokeEndings for grade1 kanji by @k1LoW in https://github.com/k1LoW/kakitori/pull/110

## [v0.16.1](https://github.com/k1LoW/kakitori/compare/packages/core/v0.16.0...packages/core/v0.16.1) - 2026-07-03

### Dependency Updates ⬆️
- chore(deps-dev): bump vite from 6.4.2 to 6.4.3 by @dependabot[bot] in https://github.com/k1LoW/kakitori/pull/107
### Other Changes
- docs: add kakitori skill for Claude Code users by @k1LoW in https://github.com/k1LoW/kakitori/pull/104

## [v0.16.0](https://github.com/k1LoW/kakitori/compare/packages/core/v0.15.1...packages/core/v0.16.0) - 2026-06-10

### Breaking Changes 🛠
- refactor(core)!: normalize CharStrokeResult.points to internal coords by @k1LoW in https://github.com/k1LoW/kakitori/pull/99
- refactor(core)!: keep retained ink on final NG, wipe only on retry start by @k1LoW in https://github.com/k1LoW/kakitori/pull/102
### New Features 🚀
- feat: static restore API for char / block / page results by @k1LoW in https://github.com/k1LoW/kakitori/pull/100
- feat(core): render annotation strip in page.restore by @k1LoW in https://github.com/k1LoW/kakitori/pull/101
- feat(core): block-wide and page-wide leniency options by @k1LoW in https://github.com/k1LoW/kakitori/pull/103
### Dependency Updates ⬆️
- chore(deps-dev): bump vitest from 3.1.3 to 4.1.0 by @dependabot[bot] in https://github.com/k1LoW/kakitori/pull/97

## [v0.15.1](https://github.com/k1LoW/kakitori/compare/packages/core/v0.15.0...packages/core/v0.15.1) - 2026-06-01

### Other Changes
- feat(site): add block Examples section + trim Live Example controls by @k1LoW in https://github.com/k1LoW/kakitori/pull/91
- docs: refresh README vocabulary to match judge → check rename by @k1LoW in https://github.com/k1LoW/kakitori/pull/94
- docs(core): align package.json description with judge → check rename by @k1LoW in https://github.com/k1LoW/kakitori/pull/95
- fix(core): accumulate tome pause across stationary trailing samples by @k1LoW in https://github.com/k1LoW/kakitori/pull/96

## [v0.15.0](https://github.com/k1LoW/kakitori/compare/packages/core/v0.14.0...packages/core/v0.15.0) - 2026-05-21
### Breaking Changes 🛠
- feat(core)!: drawingWidth in display pixels + site char examples by @k1LoW in https://github.com/k1LoW/kakitori/pull/88
### New Features 🚀
- feat(data): add stroke configs for dakuon and handakuon kana by @k1LoW in https://github.com/k1LoW/kakitori/pull/90
### Dependency Updates ⬆️
- chore(deps): bump ws from 8.20.0 to 8.20.1 by @dependabot[bot] in https://github.com/k1LoW/kakitori/pull/87
- chore(deps-dev): bump turbo from 2.5.4 to 2.9.14 by @dependabot[bot] in https://github.com/k1LoW/kakitori/pull/86

## [v0.14.0](https://github.com/k1LoW/kakitori/compare/packages/core/v0.13.2...packages/core/v0.14.0) - 2026-05-21
### Breaking Changes 🛠
- refactor(core)!: replace HANZI_COORD_SIZE (900) with the actual hanzi-writer canvas dims by @k1LoW in https://github.com/k1LoW/kakitori/pull/77
- refactor(core)!: rename judge → check vocabulary across the API by @k1LoW in https://github.com/k1LoW/kakitori/pull/82
- feat(core)!: retry on NG across char / block / page by @k1LoW in https://github.com/k1LoW/kakitori/pull/85
### New Features 🚀
- feat(core): add showAcceptedStroke MountOption to hide hanzi-writer's official ink by @k1LoW in https://github.com/k1LoW/kakitori/pull/80
- feat(core): add correction MountOption for per-char / per-block judgment by @k1LoW in https://github.com/k1LoW/kakitori/pull/81
- feat(core): real block-wide deferral for correction: per-block by @k1LoW in https://github.com/k1LoW/kakitori/pull/83
### Other Changes
- feat(core): add retainStrokes MountOption for paper-like ink retention by @k1LoW in https://github.com/k1LoW/kakitori/pull/79
- feat(core): real page-wide deferral for correction: per-page by @k1LoW in https://github.com/k1LoW/kakitori/pull/84

## [v0.13.2](https://github.com/k1LoW/kakitori/compare/packages/core/v0.13.1...packages/core/v0.13.2) - 2026-05-16
### Other Changes
- docs: refresh tagline to "handwriting practice for kanji, kana, and numbers" by @k1LoW in https://github.com/k1LoW/kakitori/pull/75

## [v0.13.1](https://github.com/k1LoW/kakitori/compare/packages/core/v0.13.0...packages/core/v0.13.1) - 2026-05-12

## [v0.13.0](https://github.com/k1LoW/kakitori/compare/packages/core/v0.12.0...packages/core/v0.13.0) - 2026-05-12
### Breaking Changes 🛠
- feat(core)!: rename StrokeEndingJudgment to StrokeEndingResult by @k1LoW in https://github.com/k1LoW/kakitori/pull/70

## [v0.12.0](https://github.com/k1LoW/kakitori/compare/packages/core/v0.11.0...packages/core/v0.12.0) - 2026-05-12
### Breaking Changes 🛠
- feat(core)!: enrich CharResult + result() singular + collectCharResults by @k1LoW in https://github.com/k1LoW/kakitori/pull/68

## [v0.11.0](https://github.com/k1LoW/kakitori/compare/packages/core/v0.10.0...packages/core/v0.11.0) - 2026-05-08
### Breaking Changes 🛠
- feat!: unified TimedPoint API + mount/judge convergence debug page by @k1LoW in https://github.com/k1LoW/kakitori/pull/57
- feat(core)!: unified CharResult / BlockSnapshot / PageSnapshot by @k1LoW in https://github.com/k1LoW/kakitori/pull/66
### New Features 🚀
- feat(core): block primitive with guided + free cells by @k1LoW in https://github.com/k1LoW/kakitori/pull/60
- feat(core): page primitive with column-flow + multi-surface annotation by @k1LoW in https://github.com/k1LoW/kakitori/pull/63
- feat(core): cell-level undo across char / block / page by @k1LoW in https://github.com/k1LoW/kakitori/pull/65
### Fix bug 🐛
- feat(data): add stroke configs for small kana by @k1LoW in https://github.com/k1LoW/kakitori/pull/61

## [v0.10.0](https://github.com/k1LoW/kakitori/compare/packages/core/v0.9.0...packages/core/v0.10.0) - 2026-05-06
### Breaking Changes 🛠
- feat(core)!: headless-first Char with judge/result + method chaining by @k1LoW in https://github.com/k1LoW/kakitori/pull/56
### New Features 🚀
- feat(core): add reset() and cross-cancel between start/animate by @k1LoW in https://github.com/k1LoW/kakitori/pull/54

## [v0.9.0](https://github.com/k1LoW/kakitori/compare/packages/core/v0.8.0...packages/core/v0.9.0) - 2026-05-05
### Breaking Changes 🛠
- feat(core)!: replace Kakitori class with char namespace by @k1LoW in https://github.com/k1LoW/kakitori/pull/53
### New Features 🚀
- feat(core): always derive animate duration from stroke length by @k1LoW in https://github.com/k1LoW/kakitori/pull/51

## [v0.8.0](https://github.com/k1LoW/kakitori/compare/packages/core/v0.7.0...packages/core/v0.8.0) - 2026-05-05
### Breaking Changes 🛠
- fix(core)!: keep the grid visible while animate() is running by @k1LoW in https://github.com/k1LoW/kakitori/pull/50
### Fix bug 🐛
- fix(core): prevent overlay stacking on rapid animate() calls by @k1LoW in https://github.com/k1LoW/kakitori/pull/48
### Other Changes
- chore: introduce oxlint by @k1LoW in https://github.com/k1LoW/kakitori/pull/49

## [v0.7.0](https://github.com/k1LoW/kakitori/compare/packages/core/v0.6.0...packages/core/v0.7.0) - 2026-05-04
### New Features 🚀
- feat(data): add zenkaku (full-width) Arabic numerals 0-9 by @k1LoW in https://github.com/k1LoW/kakitori/pull/43
- feat(core): redefine tome/hane/harai judgment criteria by @k1LoW in https://github.com/k1LoW/kakitori/pull/44
### Other Changes
- fix: report strokesRemaining in logical-stroke units; document result types by @k1LoW in https://github.com/k1LoW/kakitori/pull/42

## [v0.6.0](https://github.com/k1LoW/kakitori/compare/packages/core/v0.5.0...packages/core/v0.6.0) - 2026-05-03
### New Features 🚀
- feat: add strokeEndingAsMiss option to reject strokes with wrong ending by @k1LoW in https://github.com/k1LoW/kakitori/pull/36
### Fix bug 🐛
- feat: add strokeGroups data for Arabic numerals 0-9 by @k1LoW in https://github.com/k1LoW/kakitori/pull/34
- fix: numeral 7 should be 2 logical strokes, not 1 by @k1LoW in https://github.com/k1LoW/kakitori/pull/38

## [v0.5.0](https://github.com/k1LoW/kakitori/compare/packages/core/v0.4.0...packages/core/v0.5.0) - 2026-05-02
### New Features 🚀
- feat: add number charset (Arabic numerals 0-9) by @k1LoW in https://github.com/k1LoW/kakitori/pull/32
### Other Changes
- feat!: destroy() clears DOM and guards against post-destroy usage by @k1LoW in https://github.com/k1LoW/kakitori/pull/30

## [v0.4.0](https://github.com/k1LoW/kakitori/compare/packages/core/v0.3.0...packages/core/v0.4.0) - 2026-04-30
### Breaking Changes 🛠
- feat!: add showGrid cross-hair guide and DEFAULT_PADDING constant by @k1LoW in https://github.com/k1LoW/kakitori/pull/27
### New Features 🚀
- feat: scale stroke animation duration by stroke length by @k1LoW in https://github.com/k1LoW/kakitori/pull/29

## [v0.3.0](https://github.com/k1LoW/kakitori/compare/packages/core/v0.2.0...packages/core/v0.3.0) - 2026-04-30
### New Features 🚀
- feat: add drawingWidth option by @k1LoW in https://github.com/k1LoW/kakitori/pull/21
- feat: add tests (core + data), fix hane detection, add CI test step by @k1LoW in https://github.com/k1LoW/kakitori/pull/22
### Other Changes
- docs: update release.yml with new changelog categories and labels by @k1LoW in https://github.com/k1LoW/kakitori/pull/24
- feat!: size-independent stroke judgment and replace width/height with size by @k1LoW in https://github.com/k1LoW/kakitori/pull/23
- feat!: rename quiz() to start(), animateCharacter() to animate(), add JSDoc by @k1LoW in https://github.com/k1LoW/kakitori/pull/25
- feat!: rename highlightStroke() to setStrokeColor(), add resetStrokeColor() by @k1LoW in https://github.com/k1LoW/kakitori/pull/26

## [v0.2.0](https://github.com/k1LoW/kakitori/compare/packages/core/v0.1.0...packages/core/v0.2.0) - 2026-04-29
### New Features
- feat: add strokeEndings data for all hiragana characters by @k1LoW in https://github.com/k1LoW/kakitori/pull/12
- feat: add `*` (any) option to set-stroke-endings tool by @k1LoW in https://github.com/k1LoW/kakitori/pull/14
- feat: add Kakitori.render(), charSets export, and gallery demo by @k1LoW in https://github.com/k1LoW/kakitori/pull/17
### Other Changes
- fix: add per-package changelog config to tagpr by @k1LoW in https://github.com/k1LoW/kakitori/pull/15
- fix: use changelogFile instead of changelog in tagpr config by @k1LoW in https://github.com/k1LoW/kakitori/pull/16

## [v0.1.0](https://github.com/k1LoW/kakitori/compare/packages/data/v0.2.0...packages/core/v0.1.0) - 2026-04-29
### New Features
- feat: auto-load character config from @k1low/kakitori-data by @k1LoW in https://github.com/k1LoW/kakitori/pull/9
### Other Changes
- feat: move demo to root and add GitHub Pages deployment by @k1LoW in https://github.com/k1LoW/kakitori/pull/11
