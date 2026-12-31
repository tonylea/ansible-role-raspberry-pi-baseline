# Changelog

All notable changes to this project will be documented in this file. See [commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) for commit guidelines.

## [3.0.0](https://github.com/tonylea/ansible-role-raspberry-pi-baseline/compare/v2.0.2...v3.0.0) (2026-12-31)

### ⚠ BREAKING CHANGES

* the role no longer runs rpi-eeprom-update, stages an EEPROM
  update or flags a reboot for one. Stage updates with rpi-eeprom-update -a
  outside this role.

### Features

* stop checking for and staging EEPROM updates ([0ef6669](https://github.com/tonylea/ansible-role-raspberry-pi-baseline/commit/0ef66699791ba8afd9afd47a96e918ee60780567))

## [2.0.2](https://github.com/tonylea/ansible-role-raspberry-pi-baseline/compare/v2.0.1...v2.0.2) (2026-12-31)

### Bug Fixes

* stop skipping package tasks in a dry run on a node without python3-apt ([cbed55e](https://github.com/tonylea/ansible-role-raspberry-pi-baseline/commit/cbed55e7c09f209a9f32b02c8533a3c4db9cfedb))

## [2.0.1](https://github.com/tonylea/ansible-role-raspberry-pi-baseline/compare/v2.0.0...v2.0.1) (2026-12-31)

### Bug Fixes

* probe for python3-apt before installing the EEPROM updater in a dry run ([02822ba](https://github.com/tonylea/ansible-role-raspberry-pi-baseline/commit/02822ba674740fd8a10bec72e77fb08a542c80ff))
* refresh the package lists in a dry run so a fresh host can find its packages ([5bc4f0b](https://github.com/tonylea/ansible-role-raspberry-pi-baseline/commit/5bc4f0b80e29261faabfbc1455c486fe5021955c))
* refresh the package lists in real runs too so a fresh Pi can find rpi-eeprom ([dfa0619](https://github.com/tonylea/ansible-role-raspberry-pi-baseline/commit/dfa06194d73a534c762650afbcf3527836cc8054))
* skip EEPROM tasks in a dry run until the updater is really installed ([fa863c2](https://github.com/tonylea/ansible-role-raspberry-pi-baseline/commit/fa863c272338681adc72b46f36a9c3cb2426a92b))
* wrap the EEPROM updater condition to satisfy the line length limit ([fe61553](https://github.com/tonylea/ansible-role-raspberry-pi-baseline/commit/fe6155352588df453dee24a67971d13fb54b9ee1))

### Documentation

* describe the dry run and package list refresh in the testing section ([1d54d7b](https://github.com/tonylea/ansible-role-raspberry-pi-baseline/commit/1d54d7b59295199e64e1214fd5b32f5211204d04))
* say that real and dry runs both refresh the package lists ([7c93098](https://github.com/tonylea/ansible-role-raspberry-pi-baseline/commit/7c930988bfa6377637209437c2e934264e29c3f4))
* say the package list refresh happens on a Pi before the EEPROM updater installs ([16ab643](https://github.com/tonylea/ansible-role-raspberry-pi-baseline/commit/16ab643ef139e0057eb94d33cf685a80c3a3e680))

## [2.0.0](https://github.com/tonylea/ansible-role-raspberry-pi-baseline/compare/v1.0.1...v2.0.0) (2026-11-10)

### ⚠ BREAKING CHANGES

* raspberry_pi_baseline_journal_max_size is removed.

### Features

* stop capping the journal's size ([e5d1ae9](https://github.com/tonylea/ansible-role-raspberry-pi-baseline/commit/e5d1ae908af552e801fd1496aaa4fe42cefbf849))

### Documentation

* add a contributing guide ([4ab81d0](https://github.com/tonylea/ansible-role-raspberry-pi-baseline/commit/4ab81d05d5e134605bed9fce246de0d8bd238b28))
* put each sentence of the README on its own line ([02a6c4b](https://github.com/tonylea/ansible-role-raspberry-pi-baseline/commit/02a6c4bc7b363bd4f060f82bed204095db3dce4c))

## [1.0.1](https://github.com/tonylea/ansible-role-raspberry-pi-baseline/compare/v1.0.0...v1.0.1) (2026-11-08)

### Bug Fixes

* stage an EEPROM update once, not again on every run before reboot ([ce41eb3](https://github.com/tonylea/ansible-role-raspberry-pi-baseline/commit/ce41eb3cb4df7f03c8769d867f0450746f2922e5))

## 1.0.0 (2026-11-08)

### Features

* set up Raspberry Pi OS for wired, swap-free nodes ([dea4d50](https://github.com/tonylea/ansible-role-raspberry-pi-baseline/commit/dea4d50d652c32af717baaf063750e246b469980))

### Bug Fixes

* keep the journal on disk instead of only in RAM ([f26ec08](https://github.com/tonylea/ansible-role-raspberry-pi-baseline/commit/f26ec08722fd6e3884629bf0e788157b6088fd1d))
* move the journal onto disk straight away, not at the next boot ([54d0e2b](https://github.com/tonylea/ansible-role-raspberry-pi-baseline/commit/54d0e2b995110f69693234d8e2978341e6becb4c))

### Documentation

* describe what the role sets up and how it is tested ([05c12e7](https://github.com/tonylea/ansible-role-raspberry-pi-baseline/commit/05c12e780152bf16859e2d8b52592a38101b4f55))
