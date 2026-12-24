# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
### Added
- Add self-hosted Renovate (upgrade-deps-workflow.yaml, renovate.json), run as the organisation's GitHub App for Renovate. It runs once a day on weekdays and opens dependency update PRs before 10am on Fridays (Melbourne time) for the Gemfile, the GitHub Actions, the AEM Platform BuildEnv image, the bundler version and Renovate itself. Its commits are created through the GitHub API, so GitHub signs them and shows them as verified. Security updates stay with Dependabot. PRs aren't merged automatically

### Fixed
- Fix CI for Dependabot pull requests, which get no Actions secrets: check out with the workflow's read-only GITHUB_TOKEN instead of a secret token
- Fix the InSpec targets using bundle exec on AEM instances once Gemfile.lock is committed: use Bundler only when make deps has installed the bundle into vendor/bundle

### Changed
- Commit Gemfile.lock and stop `make clean` deleting it, so `make deps` installs the committed gem versions, including Dependabot's lock file fixes
- Upgrade AEM Platform BuildEnv to 6.7.0

## [4.3.1] - 2026-11-18
### Changed
- Upgrade AEM Platform BuildEnv to 6.6.0
- Upgrade ruby_aem_aws to 4.0.3

## [4.3.0] - 2026-11-12
### Changed
- `test-readiness`, `test-provisioning`, `test-provisioning-readiness` and `test-recovery` (and their `-with-enabled-preview-architecture` variants) no longer check Chaos Monkey #AOC-I231
- Environments that still have a Chaos Monkey stack are no longer checked for it #AOC-I231

### Removed
- Remove the Chaos Monkey checks, which AEM OpenCloud replaced with the AEM Chaos Engine: the `test-readiness-chaosmonkey`, `test-successful-provisioning-chaosmonkey` and `test-recovery-chaosmonkey` targets and their controls #AOC-I231
- Remove the `-with-disabled-chaosmonkey` targets (`test-readiness-`, `test-provisioning-`, `test-provisioning-readiness-` and `test-recovery-with-disabled-chaosmonkey`, and their `-with-enabled-preview-architecture` variants). Use the targets without `-with-disabled-chaosmonkey` instead, which no longer check Chaos Monkey #AOC-I231

## [4.2.2] - 2026-11-05
### Changed
- Re-enable the author-standby-cloudwatch-collectd-sync-metric-exist check, now against the collectd_GenericJMX_value metric that the CloudWatch agent publishes on Amazon Linux 2023
- The author-standby-cloudwatch-collectd-sync-metric-exist check now also requires the type=delay and type_instance=seconds_since_last_success dimensions, so it verifies the standby sync metric itself rather than any GenericJMX value

## [4.2.1] - 2026-11-01
### Fixed
- Fix the publish-contenthealthcheck-alarm-ok and publish-wait-until-contenthealthcheck-alarm-ok checks failing with NoMethodError

## [4.2.0] - 2026-10-27
### Changed
- Remove checking for loggroup/logstream /var/log/maillog, which stays empty on Amazon Linux 2023 without a mail server, so the CloudWatch agent never creates them
- Temporarily disable the author-standby-cloudwatch-collectd-sync-metric-exist check, as Amazon Linux 2023 has no collectd to publish the GenericJMX.delay.seconds_since_last_success metric

## [4.1.0] - 2026-10-26
### Fixed
- Run inspec via bundle exec so the bundled gems are used, fixing Gem::ConflictError on ruby_aem_aws aws-sdk dependencies
- Run inspec without Bundler when the bundle isn't installed (no Gemfile.lock), as on the AEM instances where aem-aws-stack-provisioner runs the Makefile targets and Bundler failed with Bundler::GemNotFound; set INSPEC to override the command
- Fix the publish, preview-publish, author-dispatcher, publish-dispatcher and preview-publish-dispatcher provisioning readiness checks failing with "wrong number of arguments (given 3, expected 2)"

## [4.0.0] - 2026-10-12
### Added
- Add yamllint and jsonlint to lint target

### Changed
- Increase min Ruby support to 4.0
- Simplify GitHub Actions release workflows to not use custom action
- Update RuboCop configuration for Gemfile linting
- Upgrade various Gems to newer versions
- Replace inspec Gem with Cinc version
- Upgrade ruby_aem_aws to 4.0.2

### Fixed
- Fix release workflows to use SHINEOPENSOURCE_GITHUB_TOKEN instead of SHINEWORKS_GITHUB_TOKEN, matching this repo's original token
- Fix Ruby code to align with RuboCop recommendations

## [3.0.1] - 2025-02-10
### Changed
- Removed Chaos Monkey alarm check for FullSet acceptance tests ('test-acceptance-full-set')

## [3.0.0] - 2023-07-27
### Added
- Added Preview Publish components tests #RS-160

### Changed
- Upgrade ruby_aem_aws to 3.0.0

## [2.6.0] - 2023-05-29
### Changed
- Upgrade ruby_aem_aws to 2.4.0

## [2.5.0] - 2022-09-12
### Changed
- Upgrade ruby_aem_aws to 2.3.1

## [2.4.0] - 2022-02-03
### Changed
- Remove checking for loggroup/logstream /var/log/yum.log

## [2.3.0] - 2021-12-02
### Changed
- Upgrade ruby_aem_aws to 2.2.1

## [2.2.0] - 2021-11-22
### Added
- Add aws_session_token configuration property handling

### Changed
- Upgrade ruby_aem_aws to 2.2.0

## [2.1.0] - 2021-11-19
### Changed
- Upgrade ruby_aem_aws to 2.1.0

## [2.0.2] - 2021-10-06
### Changed
- Upgrade ruby_aem_aws to 2.0.1

## [2.0.1] - 2021-10-05
### Added
- Add release-* GH Actions

## [2.0.0] - 2020-11-24
### Changed
- Upgrade ruby_aem_aws to 2.0.0

## [1.10.0] - 2020-03-01
### Added
- Add new configuration parameter `aws.region`[#42]

### Changed
- Increase readiness test retry to 6h
- Increase recovery test retry to 6h
- Upgrade ruby_aem_aws to 1.5.0
- Update README

### Fixed
- Fix typo in elb readiness check

## [1.9.0] - 2020-02-17
### Changed
- Makefile clean target also removes Gemfile.lock file

### Fixed
- Fixed outdated Gemfile.lock file

## [1.8.0] - 2020-01-14
### Changed
- Update CPU and Disk alarm names to be explicit about high load

## [1.7.0] - 2020-01-14
### Changed
- Rename alarms list to use <severity>-<component>-<alarm> format

## [1.6.0] - 2020-01-13
### Added
- Add disk space, cpu, and memory to AEM Full-Set alarms list

### Changed
- Add Critical and Warning prefix to AEM Full-Set alarms list

## [1.5.0] - 2019-11-26
### Fixed
- Fixed inspec control `cloudwatch-component-log-streams-exist` [#38]

## [1.4.0] - 2019-09-07
### Removed
- Remove DiskReadBytes, DiskReadOps, DiskWriteBytes, DiskWriteOps due to restrictive instance type requirement [#37]

## [1.3.0] - 2019-08-14
### Changed
- Upgrade ruby_aem_aws to 1.4.0

## [1.2.0] - 2019-08-14
### Fixed
- Fixed syntax error in method successful_provisioned_component [#33]

## [1.1.0] - 2019-06-08
### Added
- Add new make target to check FS stacks with disabled chaos monkey shinesolutions/aem-aws-stack-builder#290
- Add new make target to support recovery test for FS stacks with disabled chaos monkey [#32]
- Add skip_component_failed_state for provisioning check [#34]

### Removed
- Remove ruby_aem dependency, no longer needed

## [1.0.0] - 2019-05-23

## [0.16.0] - 2019-05-23
### Added
- Add make target to check provisioning state
- Add make target to check provisioning state & readiness

### Changed
- Changed recovery make target to test orchestrator first
- Undo changes to the readiness make target

## [0.15.0] - 2019-05-23
### Added
- New Checks for checking EC2 Tag ComponentInitStatus

### Changed
- Extend existing readiness check to check for the ec2 tag ComponentInitStatus
- Add new Make targets to check provisioning state
- Restructured Make targets for readiness check
- Upgrade ruby_aem_aws to 1.3.0

## [0.14.1] - 2019-05-18
### Fixed
- Fix frozen string literal Rubocop violations

## [0.14.0] - 2019-04-23
### Changed
- Upgrade ruby_aem_aws to 1.2.1

### Removed
- Removed acceptance test for AEM logfiles access.log & request.log [#25]

### Fixed
- Fixed make targets for recovery test [#20] [#21]
- Fixed failing recovery test for Chaosmonkey & Orchestrator [#22]

## [0.13.0] - 2019-04-03
### Changed
- Modify test make targets to execute inspec binary from the PATH instead of via bundler
- Upgrade ruby_aem to 2.5.1, change deps versions to be exact

## [0.12.0] - 2019-04-01
### Added
- Add feature to terminate author-primary instance
- Add readiness check for AEM OpenCloud components Chaos Monkey & Orchestrator
- Add recovery testing for AEM OpenCloud components Chaos Monkey & Orchestrator

## [0.11.6] - 2018-11-05
### Added
- Add new checks for un/scheduling live-snapshots shinesolutions/aem-aws-stack-builder#212

## [0.11.5] - 2018-10-10
### Removed
- Remove test stack prefix in default config

## [0.11.4] - 2018-10-10
### Added
- Introduce dependencies bundle vendoring

## [0.11.3] - 2018-06-14
### Removed
- Remove default profile, move inspec check out of lint to avoid IO during CI run

## [0.11.2] - 2018-06-13
### Changed
- Content health check should fail when there is no instance

## [0.11.1] - 2018-06-01
### Added
- Add check for alarm states
- Add Checks for alarm state of contentHealthCheck

## [0.11.0] - 2018-05-31
### Added
- Add acceptance test support

## [0.10.0] - 2018-05-31
### Changed
- Set InSpec version to ~> 1.51.6 in order to use aws-sdk 3
- Drop support for Ruby 2.2

## [0.9.0] - 2018-05-20
### Added
- Initial version

[#20]: https://github.com/shinesolutions/inspec-aem-aws/issues/20
[#21]: https://github.com/shinesolutions/inspec-aem-aws/issues/21
[#22]: https://github.com/shinesolutions/inspec-aem-aws/issues/22
[#25]: https://github.com/shinesolutions/inspec-aem-aws/issues/25
[#32]: https://github.com/shinesolutions/inspec-aem-aws/issues/32
[#33]: https://github.com/shinesolutions/inspec-aem-aws/issues/33
[#34]: https://github.com/shinesolutions/inspec-aem-aws/issues/34
[#37]: https://github.com/shinesolutions/inspec-aem-aws/issues/37
[#38]: https://github.com/shinesolutions/inspec-aem-aws/issues/38
[#42]: https://github.com/shinesolutions/inspec-aem-aws/issues/42

[Unreleased]: https://github.com/shinesolutions/inspec-aem-aws/compare/4.3.1...HEAD
[4.3.1]: https://github.com/shinesolutions/inspec-aem-aws/compare/4.3.0...4.3.1
[4.3.0]: https://github.com/shinesolutions/inspec-aem-aws/compare/4.2.2...4.3.0
[4.2.2]: https://github.com/shinesolutions/inspec-aem-aws/compare/4.2.1...4.2.2
[4.2.1]: https://github.com/shinesolutions/inspec-aem-aws/compare/4.2.0...4.2.1
[4.2.0]: https://github.com/shinesolutions/inspec-aem-aws/compare/4.1.0...4.2.0
[4.1.0]: https://github.com/shinesolutions/inspec-aem-aws/compare/4.0.0...4.1.0
[4.0.0]: https://github.com/shinesolutions/inspec-aem-aws/compare/3.0.1...4.0.0
[3.0.1]: https://github.com/shinesolutions/inspec-aem-aws/compare/3.0.0...3.0.1
[3.0.0]: https://github.com/shinesolutions/inspec-aem-aws/compare/2.6.0...3.0.0
[2.6.0]: https://github.com/shinesolutions/inspec-aem-aws/compare/2.5.0...2.6.0
[2.5.0]: https://github.com/shinesolutions/inspec-aem-aws/compare/2.4.0...2.5.0
[2.4.0]: https://github.com/shinesolutions/inspec-aem-aws/compare/2.3.0...2.4.0
[2.3.0]: https://github.com/shinesolutions/inspec-aem-aws/compare/2.2.0...2.3.0
[2.2.0]: https://github.com/shinesolutions/inspec-aem-aws/compare/2.1.0...2.2.0
[2.1.0]: https://github.com/shinesolutions/inspec-aem-aws/compare/2.0.2...2.1.0
[2.0.2]: https://github.com/shinesolutions/inspec-aem-aws/compare/2.0.1...2.0.2
[2.0.1]: https://github.com/shinesolutions/inspec-aem-aws/compare/2.0.0...2.0.1
[2.0.0]: https://github.com/shinesolutions/inspec-aem-aws/compare/1.10.0...2.0.0
[1.10.0]: https://github.com/shinesolutions/inspec-aem-aws/compare/1.9.0...1.10.0
[1.9.0]: https://github.com/shinesolutions/inspec-aem-aws/compare/1.8.0...1.9.0
[1.8.0]: https://github.com/shinesolutions/inspec-aem-aws/compare/1.7.0...1.8.0
[1.7.0]: https://github.com/shinesolutions/inspec-aem-aws/compare/1.6.0...1.7.0
[1.6.0]: https://github.com/shinesolutions/inspec-aem-aws/compare/1.5.0...1.6.0
[1.5.0]: https://github.com/shinesolutions/inspec-aem-aws/compare/1.4.0...1.5.0
[1.4.0]: https://github.com/shinesolutions/inspec-aem-aws/compare/1.3.0...1.4.0
[1.3.0]: https://github.com/shinesolutions/inspec-aem-aws/compare/1.2.0...1.3.0
[1.2.0]: https://github.com/shinesolutions/inspec-aem-aws/compare/1.1.0...1.2.0
[1.1.0]: https://github.com/shinesolutions/inspec-aem-aws/compare/1.0.0...1.1.0
[1.0.0]: https://github.com/shinesolutions/inspec-aem-aws/compare/0.16.0...1.0.0
[0.16.0]: https://github.com/shinesolutions/inspec-aem-aws/compare/0.15.0...0.16.0
[0.15.0]: https://github.com/shinesolutions/inspec-aem-aws/compare/0.14.1...0.15.0
[0.14.1]: https://github.com/shinesolutions/inspec-aem-aws/compare/0.14.0...0.14.1
[0.14.0]: https://github.com/shinesolutions/inspec-aem-aws/compare/0.13.0...0.14.0
[0.13.0]: https://github.com/shinesolutions/inspec-aem-aws/compare/0.12.0...0.13.0
[0.12.0]: https://github.com/shinesolutions/inspec-aem-aws/compare/0.11.6...0.12.0
[0.11.6]: https://github.com/shinesolutions/inspec-aem-aws/compare/0.11.5...0.11.6
[0.11.5]: https://github.com/shinesolutions/inspec-aem-aws/compare/0.11.4...0.11.5
[0.11.4]: https://github.com/shinesolutions/inspec-aem-aws/compare/0.11.3...0.11.4
[0.11.3]: https://github.com/shinesolutions/inspec-aem-aws/compare/0.11.2...0.11.3
[0.11.2]: https://github.com/shinesolutions/inspec-aem-aws/compare/0.11.1...0.11.2
[0.11.1]: https://github.com/shinesolutions/inspec-aem-aws/compare/0.11.0...0.11.1
[0.11.0]: https://github.com/shinesolutions/inspec-aem-aws/compare/0.10.0...0.11.0
[0.10.0]: https://github.com/shinesolutions/inspec-aem-aws/compare/0.9.0...0.10.0
[0.9.0]: https://github.com/shinesolutions/inspec-aem-aws/releases/tag/0.9.0
