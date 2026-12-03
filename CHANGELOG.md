# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.0] - 03 December 2026
### Added
- On the Hyvä checkout page, selecting the minicart now opens the cart page instead of the minicart drawer. This behavior was moved from LokiCheckout_Core.

## [1.0.12] - 08 November 2026
### Fixed
- Add NPM files

## [1.0.11] - 29 October 2026
### Fixed
- Register all Loki_ modules for Hyvä theme autoregistration
- Disable `default_hyva.xml` to preserve Hyvä child blocks

## [1.0.10] - 21 May 2026
### Fixed
- Add Hyva scripts that might unreachable

## [1.0.9] - 12 February 2026
### Fixed
- Add `Loki_Debugger` module to Hyva theme autoregistration list

## [1.0.8] - 12 January 2026
### Fixed
- Add support for additional composer steps everywhere
- Include additional composer procedure for Hyva packages
- Copy generic CI/CD files
- Loosen restriction with Hyva
- Copy generic CI/CD files
- Add plan-trial keyword to composer file
- Update composer keywords
- Update composer keywords
- Update composer keywords

## [1.0.7] - 22 October 2025
### Fixed
- Update MODULE.json with PHPCS severity 1
- Update MODULE.json

## [1.0.6] - 10 October 2025
### Fixed
- Skip LokiCheckout_Luma in Hyva theme autoregistration
- Move dependency with Yireo_HyvaThemeAutoRegistration from core to Hyva-module
- Move HyvaThemeAutoRegistration from LokiCheckout_Core to LokiCheckout_Hyva
- Update README

## [1.0.5] - 02 September 2025
### Fixed
- Add CI files
- Replace yireo/opensearch with yireo/opensearch-dummy in Gitlab CI

## [1.0.4] - 26 August 2025
### Fixed
- 232c7fd Add GitLab CI files

## [1.0.3] - 18 August 2025
### Fixed
- Lower requirements to PHP 8.1

## [1.0.2] - 06 August 2025
### Fixed
- Lower PHP requirement to PHP 8.2+

## [1.0.1] - 01 August 2025
### Fixed
- Add dep with hyva-themes/magento2-theme-module 1.2 or higher
- Add dep with hyva-themes/magento2-theme-module or higher

## [1.0.0] - 22 July 2025
### Fixed
- Rename PHP namespace from `Yireo_Loki*` to `Loki*`
- Rename composer package from `yireo/magento2-loki*` to `loki/magento2*`
- Bump `LokiCheckout_Core` to 2.0.0
- Generate new MODULE.json with simple test count
- Recommend skinny package
- Allow PHP 8.4 in CI

## [0.0.3] - 25 April 2025
### Fixed
- Allow upgrading to LokiFieldComponents and LokiCheckout 1.0
- Remove x-model because of CSP compliance

## [0.0.2] - 10 April 2025
### Fixed
- Move dep with "yireo/magento2-hyva-theme-auto-registration" to Hyva module

## [0.0.1] - 10 March 2025
- Initial release
