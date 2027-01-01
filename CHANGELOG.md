---
title: Changelog
description: The changelog for the Liara engine, with links to the GitHub compare view for each version.
sidebar:
    order: 1
---

# Changelog

## [0.3.0](https://github.com/liara-engine/liara-core/compare/v0.2.4...v0.3.0) (2027-01-01)


### ⚠ BREAKING CHANGES

* the core produces render packets of version 2, and gains liara_core_draw_mesh.
* liara_core_destroy returns void instead of liara_result_t and takes a non-const liara_core_handle_t*. A caller that checked the return value no longer compiles.
* **loop:** liara_core_set_run_mode, liara_core_run, liara_core_stop and liara_core_set_late_update_callback are no longer exported. Ticking the core is liara_core_update, once per frame, from the host's own loop.

### Features

* dark blue background in the render packet ([#25](https://github.com/liara-engine/liara-core/issues/25)) ([18d5b97](https://github.com/liara-engine/liara-core/commit/18d5b9768dfbd6fc46bf4f22f72da7ed990dcfb1))
* **loop:** drop the run-mode and callback primitives ([#21](https://github.com/liara-engine/liara-core/issues/21)) ([b3115c2](https://github.com/liara-engine/liara-core/commit/b3115c26309aa444115e7c6400a5808412f87f8b))
* produce the triangle's view and drawable, and drop the orbit demo ([#26](https://github.com/liara-engine/liara-core/issues/26)) ([4a31359](https://github.com/liara-engine/liara-core/commit/4a31359d505486cfb56aea8fcf9340a4e18e6fb2))
* report the ABI alpha the module is built against ([#27](https://github.com/liara-engine/liara-core/issues/27)) ([70f69d5](https://github.com/liara-engine/liara-core/commit/70f69d5a196f1db8e52360e62ae394d4be59ecf5))


### Code Refactoring

* destroy returns void ([#23](https://github.com/liara-engine/liara-core/issues/23)) ([67468a6](https://github.com/liara-engine/liara-core/commit/67468a6ac1d1eb943a3b60b30cfffcbeffc44478))

## [0.2.4](https://github.com/liara-engine/liara-core/compare/v0.2.3...v0.2.4) (2026-09-20)


### Bug Fixes

* **ci:** remove main branch trigger since push to main is now refused ([65e0243](https://github.com/liara-engine/liara-core/commit/65e02431465549818eecc169fe791c5d6f99027e))
* **clang-tidy:** adjust header filter regex and update checks ([42cd9bd](https://github.com/liara-engine/liara-core/commit/42cd9bdb8b541df287b8531e248cd2aa0ff5553b))
* **docs:** update source repository reference to liara-core ([9eb05f7](https://github.com/liara-engine/liara-core/commit/9eb05f770c32d13bb03892edb0339d2bfbb9c0ef))

## [0.2.3](https://github.com/liara-engine/liara-core/compare/v0.2.2...v0.2.3) (2026-08-07)


### Bug Fixes

* enhance CI workflows and improve core module configuration ([#16](https://github.com/liara-engine/liara-core/issues/16)) ([5ab45bd](https://github.com/liara-engine/liara-core/commit/5ab45bdbda014972f5deb2dd37ad8736ccfe02fa))

## [0.2.2](https://github.com/liara-engine/liara-core/compare/v0.2.1...v0.2.2) (2026-08-06)


### Features

* **manifest:** add new version entry for 0.2.2 with ABI compatibility ([3f71bf0](https://github.com/liara-engine/liara-core/commit/3f71bf04b842a9dfdc9cf1ab0d97e187dd1c47e1))


### Bug Fixes

* **release:** update version output in release-please configuration ([0d29fe2](https://github.com/liara-engine/liara-core/commit/0d29fe2a5be1d1f2aca3f3babd1da9b64224b8f7))

## [0.2.1](https://github.com/liara-engine/liara-core/compare/v0.2.0...v0.2.1) (2026-08-05)


### Features

* **manifest:** add new version entry for 0.2.1 with ABI compatibility ([1222d9d](https://github.com/liara-engine/liara-core/commit/1222d9d5f6d13b92b895442f5a36816fb298b670))


### Bug Fixes

* **ci:** remove tag trigger from main branch push events ([16b70b8](https://github.com/liara-engine/liara-core/commit/16b70b82d12666b0bd51ada8a27a70cda3d4b1c8))
* **release:** update version output to use tag name in release workflow ([d98e838](https://github.com/liara-engine/liara-core/commit/d98e838e5f06aae5976222fc6b97e34ccbe13e06))

## [0.2.0](https://github.com/liara-engine/liara-core/compare/v0.1.0...v0.2.0) (2026-08-05)


### ⚠ BREAKING CHANGES

* **core:** drop support of ABI v0.1.x

### Features

* **cmake:** enhance installation process and package configuration for LiaraCore ([2274ce0](https://github.com/liara-engine/liara-core/commit/2274ce09c9a82d946f0062da0182d04c012badb9))
* **config:** add initial LiaraCoreConfig.cmake.in for core configuration ([f6b92c7](https://github.com/liara-engine/liara-core/commit/f6b92c760a6fe41b01d21bb4de7bce5e4210de17))
* enhance workflows and tests with new CI configurations and fixes ([#12](https://github.com/liara-engine/liara-core/issues/12)) ([9464f84](https://github.com/liara-engine/liara-core/commit/9464f8447cef366fdfba9b386a43df2dc7dc4a75))
* **manifest:** add new version entry for 0.2.0 with ABI compatibility ([49441e3](https://github.com/liara-engine/liara-core/commit/49441e3633c2498eb36fcdaf51ec63dba6cf7f97))


### Bug Fixes

* code scanning alert no. 1 and 2 - Workflow does not contain permissions ([#9](https://github.com/liara-engine/liara-core/issues/9)) ([9381100](https://github.com/liara-engine/liara-core/commit/9381100cae1204ce08f6cc757d343136049c0022))
* **release:** correct indentation in release-please.yml ([834c5ad](https://github.com/liara-engine/liara-core/commit/834c5ad09b47143826bf9d0b408baffd0311c0d9))
* **release:** update permissions to allow write access for release artifacts ([72c62b7](https://github.com/liara-engine/liara-core/commit/72c62b7bb94df17b71e84ded6aa2dc14c032649f))


### Code Refactoring

* **core:** drop support of ABI v0.1.x ([5bc478e](https://github.com/liara-engine/liara-core/commit/5bc478ef878e05ca2eaf6d3c8176de686abcca41))

## [0.1.0](https://github.com/liara-engine/liara-core/compare/v0.0.1...v0.1.0) (2026-07-29)


### ⚠ BREAKING CHANGES

* add support for abi v0.1.1 ([#3](https://github.com/liara-engine/liara-core/issues/3))

### Features

* add support for abi v0.1.1 ([#3](https://github.com/liara-engine/liara-core/issues/3)) ([1969862](https://github.com/liara-engine/liara-core/commit/1969862b319f0fab2c554021e3c4eea2f75907a8))


### Bug Fixes

* **cmake:** update error message for missing Liara::Interfaces to include documentation link ([9fb181d](https://github.com/liara-engine/liara-core/commit/9fb181d439b3c34cc3267de3c8625380dc4857f3))
* update API reference link in README.md ([1ff7e32](https://github.com/liara-engine/liara-core/commit/1ff7e327452b13f780b6e8ba88f103e5276d7aaa))

## [0.0.1](https://github.com/liara-engine/liara-core/compare/v0.0.1...v0.0.1) (2026-07-19)


### Features

* **ci:** add workflows for commitlint, documentation generation, and release-please ([bc6a6d9](https://github.com/liara-engine/liara-core/commit/bc6a6d9d9e824bdb1698e6ac33d1bc86fb6b9d7b))
* **core:** implement a very basic core for architectural tests with other components ([033bae3](https://github.com/liara-engine/liara-core/commit/033bae308053c26586fbb24e9b137c427da53a93))
* **docs:** add initial documentation files and configuration ([6d2ce58](https://github.com/liara-engine/liara-core/commit/6d2ce58d6ff987375cbce076cdb89f0bb31ffc1c))
