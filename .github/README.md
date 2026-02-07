# ans_role_config_reboot

Reboot the system, and wait for it to reach a ready state.

[![Release](https://img.shields.io/github/release/digimokan/ans_role_config_reboot.svg?label=release)](https://github.com/digimokan/ans_role_config_reboot/releases/latest "Latest Release Notes")
[![License](https://img.shields.io/badge/license-MIT-blue.svg?label=license)](LICENSE.md "Project License")

## Table Of Contents

* [Purpose](#purpose)
* [Supported Operating Systems](#supported-operating-systems)
* [Quick Start](#quick-start)
    * [Use From Playbook](#use-from-playbook)
* [Role Options](#role-options)
* [Contributing](#contributing)

## Purpose

* Reboot the system.
* Use a input array-of-bools to determine if reboot is needed.

## Supported Operating Systems

* Ubuntu
* Arch Linux
* FreeBSD

## Quick Start

### Use From Playbook

1. Create `requirements.yml` in ansible project root, and add this content:

   ```yaml
   # requirements.yml
   - src: https://github.com/digimokan/ans_role_config_reboot
   ```

2. From the project root directory, install/download the role:

   ```shell
   $ ansible-galaxy install --role-file requirements.yml --roles-path ./roles --force-with-deps
   ```

   * _NOTE:_ `--force-with-deps` _ensures subsequent calls download updates_

3. Include the role like any local role, from the project playbook:

   ```yaml
   # playbook.yml
   - hosts: localhost
     connection: local
     tasks:
       # NOTE: may be adivisable to run all handlers prior to rebooting
       - name: "Run all handlers"
         ansible.builtin.meta: flush_handlers
       - name: "Reboot the system, and wait for it to reach a ready state"
         ansible.builtin.include_role:
           name: ans_role_config_reboot
         vars:
           # if any var in this array of bools is true, reboot is triggered
           cfg_reboot_requests:
             - "{{ some_role_requests_reboot }}"
             - "{{ aznother_role_requests_reboot }}"
   ```

## Role Options

Vars that must be defined when including the role in the playbook:

  * [dependencies](../defaults/main/dependencies/main.yml)

Vars with default values, which can be overridden in the playbook:

  * [overridable](../defaults/main/overridable/main.yml)

## Contributing

* Feel free to report a bug or propose a feature by opening a new
  [Issue](https://github.com/digimokan/ans_role_config_reboot/issues).
* Follow the project's [Contributing](CONTRIBUTING.md) guidelines.
* Respect the project's [Code Of Conduct](CODE_OF_CONDUCT.md).

