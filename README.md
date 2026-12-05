[![Build Status](https://github.com/pqrs-org/cpp-environment_variable/workflows/CI/badge.svg)](https://github.com/pqrs-org/cpp-environment_variable/actions)
[![License](https://img.shields.io/badge/license-Boost%20Software%20License-blue.svg)](https://github.com/pqrs-org/cpp-environment_variable/blob/main/LICENSE.md)

# cpp-environment_variable

A utility for environment variable handling.

## Requirements

cpp-environment_variable depends the following classes.

- [pqrs::string](https://github.com/pqrs-org/cpp-string)

## Install

Copy `include/pqrs` and `vendor/vendor/include` directories into your include directory.

## Refreshing vendored dependencies

Run the following command from the repository root.

```shell
make -C vendor update
```
