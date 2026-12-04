# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- High-throughput FIFO topics through `fifo_throughput_scope`.
- FIFO message archiving and subscription replay policies.
- Payload-based subscription filtering with `filter_policy_scope`.
- Amazon Data Firehose delivery-status logging attributes.
- APNS token-based authentication fields and direct credential inputs.
- Subscriptions to existing SNS topics and subscription status outputs.

### Changed

- Subscription fields other than `protocol` and `endpoint` are optional.
- Disabled topic outputs now return `null` when no topic is created; consumers that checked for an empty string should check for `null`.

### Breaking

- A supplied `policy` is rejected when `create_topic_policy` is `true`. Set `create_topic_policy = false` to manage the topic policy with `policy`.
- FIFO topic names now always end in `.fifo`, including when an environment suffix is configured. Because `.fifo` is stripped before label generation, existing FIFO topics may see an in-place `Name` tag update.
- The minimum AWS provider version is now 6.67.0, a major-version upgrade from 5.x.

### Fixed

- Disabled topics no longer create dangling subscriptions or data protection policies.
- Inline topic policies no longer conflict with a separately managed topic policy.

## [1.3.0] - 2022-01-26
### :bug: Bug Fixes
- [`7cc6167`](https://github.com/clouddrove/terraform-aws-sns/commit/7cc61671be6219d860fcc83e78c8434f1af12e78) - update github-action.


## [1.0.1] - 2022-05-20
### :bug: Bug Fixes
- [`3f6e83b`](https://github.com/clouddrove/terraform-aws-sns/commit/3f6e83b879745818c595d03d6bb94ef7df622f3d) - use terraform letast version


## [0.15.2] - 2021-10-22
### :bug: Bug Fixes
- [`809f0e2`](https://github.com/clouddrove/terraform-aws-sns/commit/809f0e2be5f4ee19ab31b601a5e2f3f718d87475) - use terraform letast version

## [0.15.1] - 2021-07-27
### :sparkles: New Features
- [`c6d41ad`](https://github.com/clouddrove/terraform-aws-sns/commit/c6d41adbb2f29d9308beb1fb10a604332815cd3d) - add terraform latest version

## [0.15.0] - 2021-06-28
### :bug: Bug Fixes
- [`95a903d`](https://github.com/clouddrove/terraform-aws-sns/commit/95a903d841e0aab8075b593ec9fccc21ddd8a791) - add a new enable_subscription variable


## [0.14.0] - 2020-01-20
### :bug: Bug Fixes
- [`95a903d`](https://github.com/clouddrove/terraform-aws-sns/commit/95a903d841e0aab8075b593ec9fccc21ddd8a791) - add a new enable_subscription variable

## [0.13.0] - 2020-10-26
### :bug: Bug Fixes
- [`95a903d`](https://github.com/clouddrove/terraform-aws-sns/commit/95a903d841e0aab8075b593ec9fccc21ddd8a791) - add a new enable_subscription variable

## [0.12.2] - 2020-08-08
### :bug: Bug Fixes
- [`95a903d`](https://github.com/clouddrove/terraform-aws-sns/commit/95a903d841e0aab8075b593ec9fccc21ddd8a791) - add a new enable_subscription variable
- [`aa33754`](https://github.com/clouddrove/terraform-aws-sns/commit/aa33754ca6d6be579fff8a373a5c539ec6843567) - upgrade to 0.14
- [`fbc4cf6`](https://github.com/clouddrove/terraform-aws-sns/commit/fbc4cf6b3158f741b11296fb571e38bf96585694) - updated and upgraded


## [0.12.1] - 2019-12-30
### :bug: Bug Fixes
- [`8f75a62`](https://github.com/clouddrove/terraform-aws-sns/commit/8f75a62eadc0a923095e72fc7b6977eae1847b44) - fix labels managedby variables (#9)
- [`5d0beb1`](https://github.com/clouddrove/terraform-aws-sns/commit/5d0beb17f97b2bdbf6cc246e1145da5b5450d9dc) - add some variables in output
- [`95a903d`](https://github.com/clouddrove/terraform-aws-sns/commit/95a903d841e0aab8075b593ec9fccc21ddd8a791) - add a new enable_subscription variable

## [0.12.0] - 2019-09-24
### :bug: Bug Fixes
- [`8f75a62`](https://github.com/clouddrove/terraform-aws-sns/commit/8f75a62eadc0a923095e72fc7b6977eae1847b44) - fix labels managedby variables (#9)
- [`3b049b8`](https://github.com/clouddrove/terraform-aws-sns/commit/3b049b853362d7ffc0aa217b1e40fae484d0beac) - updated and upgraded
- [`95a903d`](https://github.com/clouddrove/terraform-aws-sns/commit/95a903d841e0aab8075b593ec9fccc21ddd8a791) - add a new enable_subscription variable


[0.12.0]: https://github.com/clouddrove/terraform-aws-sns/compare/0.12.0...master
[0.12.1]: https://github.com/clouddrove/terraform-aws-sns/compare/0.12.1...master
[0.12.2]: https://github.com/clouddrove/terraform-aws-sns/compare/0.12.2...master
[0.13.0]: https://github.com/clouddrove/terraform-aws-sns/compare/0.13.0...master
[0.14.0]: https://github.com/clouddrove/terraform-aws-sns/compare/0.14.0...master
[0.15.0]: https://github.com/clouddrove/terraform-aws-sns/compare/0.15.0...master
[0.15.1]: https://github.com/clouddrove/terraform-aws-sns/compare/0.15.1...master
[0.15.2]: https://github.com/clouddrove/terraform-aws-sns/compare/0.15.2...master
[1.0.1]:  https://github.com/clouddrove/terraform-aws-sns/compare/1.0.1...master
[1.3.0]:  https://github.com/clouddrove/terraform-aws-sns/releases/tag/1.3.0
