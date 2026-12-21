## [1.0.1](https://github.com/xability/maidr-skill/compare/v1.0.0...v1.0.1) (2026-12-21)


### Bug Fixes

* **bundle:** vendor maidr.js 5.2.0 ([e51ccc8](https://github.com/xability/maidr-skill/commit/e51ccc8d432791b871dee8034a337da9e50eea74))

# [1.0.0](https://github.com/xability/maidr-skill/compare/v0.2.6...v1.0.0) (2026-12-14)


### Bug Fixes

* **bundle:** vendor maidr.js 5.0.0 ([7baaf04](https://github.com/xability/maidr-skill/commit/7baaf041f59241c9de7255897d213045b8e93d6f))
* **bundle:** vendor maidr.js 5.1.0 ([31f07c1](https://github.com/xability/maidr-skill/commit/31f07c1217e1497674ba67f9ffc78445a62bb712))


### chore

* relicense under MIT ([#43](https://github.com/xability/maidr-skill/issues/43)) ([a82a713](https://github.com/xability/maidr-skill/commit/a82a713c9cb6c98354c9dbc1bb416e488daf9540))


### BREAKING CHANGES

* maidr-skill is now licensed under the MIT License instead of GPL-3.0.

## [0.2.6](https://github.com/xability/maidr-skill/compare/v0.2.5...v0.2.6) (2026-11-23)


### Bug Fixes

* **bundle:** vendor maidr.js 4.18.0 ([9975245](https://github.com/xability/maidr-skill/commit/9975245f1b0a10eaa02022955edb47789445351b))
* **bundle:** vendor maidr.js 4.18.1 ([09423ef](https://github.com/xability/maidr-skill/commit/09423ef18db0bed8bfe842aecd011888ecf37a6a))

## [0.2.5](https://github.com/xability/maidr-skill/compare/v0.2.4...v0.2.5) (2026-11-09)


### Bug Fixes

* **bundle:** vendor maidr.js 4.17.0 ([be3b7d4](https://github.com/xability/maidr-skill/commit/be3b7d4007db5ccdd7465e8f1dd93c623c2d9563))


### Reverts

* move CI concurrency change into a reviewed PR ([6b654ab](https://github.com/xability/maidr-skill/commit/6b654ab96106574b3a5ee4f49b8f894da7b0b618)), closes [#44](https://github.com/xability/maidr-skill/issues/44)

## [0.2.4](https://github.com/xability/maidr-skill/compare/v0.2.3...v0.2.4) (2026-10-26)


### Bug Fixes

* **bundle:** vendor maidr.js 4.16.0 ([bc21685](https://github.com/xability/maidr-skill/commit/bc216856f01d34165b8f79a0dadab8a03137aa03))
* **skill:** embed MAIDR runtime for ChatGPT Work CSP ([#33](https://github.com/xability/maidr-skill/issues/33)) ([dd4049b](https://github.com/xability/maidr-skill/commit/dd4049b7677241c3ca992c915bb8d15d51437352))
* **skill:** emit marked native references for Work charts ([#41](https://github.com/xability/maidr-skill/issues/41)) ([21e34ad](https://github.com/xability/maidr-skill/commit/21e34ad0eb6db40b03cc575b1a546178dca0317d))
* **skill:** preserve Work chart mark geometry and intrinsic size ([#35](https://github.com/xability/maidr-skill/issues/35)) ([8fd238e](https://github.com/xability/maidr-skill/commit/8fd238efd7e3be62b19422b92a7b65b89f2106a5))
* **skill:** read maidr's live region and know its sequence and venn types ([#42](https://github.com/xability/maidr-skill/issues/42)) ([cdc6069](https://github.com/xability/maidr-skill/commit/cdc6069e4c1a46a1844d3370257d1e7a35abc740)), closes [xability/maidr#1435](https://github.com/xability/maidr/issues/1435)
* **skill:** render MAIDR in Claude native inline HTML ([#39](https://github.com/xability/maidr-skill/issues/39)) ([9f370b3](https://github.com/xability/maidr-skill/commit/9f370b31dcb44074212157827938ba560a01b696))
* **skill:** require Python execution before hand-authored chat charts ([#38](https://github.com/xability/maidr-skill/issues/38)) ([751f13e](https://github.com/xability/maidr-skill/commit/751f13e85e059d10dba256e808eb662fc65c2587))
* **skill:** validate bar magnitude axis for data sonification ([#37](https://github.com/xability/maidr-skill/issues/37)) ([6120463](https://github.com/xability/maidr-skill/commit/612046350306fa6c65d064b7c5525d1ffaf691ce))

## [0.2.3](https://github.com/xability/maidr-skill/compare/v0.2.2...v0.2.3) (2026-10-12)


### Bug Fixes

* **bundle:** vendor maidr.js 4.12.0 ([6e548f5](https://github.com/xability/maidr-skill/commit/6e548f520e0ebf693e04c1953ff5238cdce054df))
* **bundle:** vendor maidr.js 4.13.0 ([2479cca](https://github.com/xability/maidr-skill/commit/2479cca7180cb131b43c13194147e8775fea8697))
* **bundle:** vendor maidr.js 4.14.0 ([aee0be0](https://github.com/xability/maidr-skill/commit/aee0be0a6cb81b6b6fe22d4c045704fc0aa80774))
* **bundle:** vendor maidr.js 4.15.0 ([3660301](https://github.com/xability/maidr-skill/commit/36603012773c2372fd118aaf797fc9132d8b3487))
* **checker:** accept maidr.js 4.14.0's new trace types; add example prompts to the README ([#24](https://github.com/xability/maidr-skill/issues/24)) ([d27b19f](https://github.com/xability/maidr-skill/commit/d27b19f42e55f3e53a0c27766f1af6b4b4fe0ca2))
* **skill:** leave charts in the conversation to maidr-mcp's show_chart ([#25](https://github.com/xability/maidr-skill/issues/25)) ([3c5c1a5](https://github.com/xability/maidr-skill/commit/3c5c1a5f1a7e9888966f5af6e64318347f0f2efc))

## [0.2.2](https://github.com/xability/maidr-skill/compare/v0.2.1...v0.2.2) (2026-10-01)


### Bug Fixes

* publish a privacy policy for the ChatGPT / Codex plugin directory ([#23](https://github.com/xability/maidr-skill/issues/23)) ([2d8d290](https://github.com/xability/maidr-skill/commit/2d8d290683ebdfd855b65a87cbf3060340b600f9))

## [0.2.1](https://github.com/xability/maidr-skill/compare/v0.2.0...v0.2.1) (2026-10-01)

# [0.2.0](https://github.com/xability/maidr-skill/compare/v0.1.1...v0.2.0) (2026-10-01)


### Bug Fixes

* keep Plotly and Bokeh charts working through to_artifact.py ([#18](https://github.com/xability/maidr-skill/issues/18)) ([8d528a8](https://github.com/xability/maidr-skill/commit/8d528a81bcd57d4ab9cbb9b612185731b783e70b))


### Features

* show accessible charts in ChatGPT Work through its visualize surface ([#19](https://github.com/xability/maidr-skill/issues/19)) ([feb69cc](https://github.com/xability/maidr-skill/commit/feb69cc1c540e2b66630f963dcf352166c4cb733))

## [0.1.1](https://github.com/xability/maidr-skill/compare/v0.1.0...v0.1.1) (2026-09-30)
