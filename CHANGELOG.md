# Changelog

## [0.11.2] - 2026-06-21


### Chore

- *(metadata)* Bump dependency versions

- *(ci)* General update


### Other

- Merge pull request #40 from pdemonaco-iac/version_bump

Version bump


## [0.11.1] - 2026-03-24


### Chore

- Add project metadata and version bump


### Feature

- Support array data values in dhcp option entries


### Other

- Merge pull request #39 from pdemonaco/array_options

Array options


## [0.11.0] - 2026-03-20


### Bugfix

- Use TCP auth in schema init unless check


### Chore

- Refererence regen & metadata update


### Feature

- Add valid_lifetime, renew_timer, rebind_timer parameters


### Other

- Merge pull request #37 from pdemonaco/valid-from

valid-lifetime & t1/t2 timers


## [0.10.0] - 2026-03-16


### Chore

- Metadata version update


### Feature

- *(ddns)* Add ddns parameters to dhcpv4 scope

- Lease_cmd hooks included by default


### Other

- Merge pull request #35 from pdemonaco/ddns-scope-parameters

DDNS scope parameters


## [0.9.0] - 2026-03-08


### Documentation

- Reference and metadata bump


### Feature

- *(ddns)* Add TsigKey type alias with secret-file-content support


### Other

- Merge pull request #33 from pdemonaco/ddns-secret-updates

ddns-secret-updates


## [0.8.1] - 2026-03-04


### Bugfix

- *(providers)* Use require_relative for puppet_x base class loading


### Chore

- Release version bump


### Feature

- *(server)* Redact password field in lease/host database log output


### Other

- Merge pull request #30 from pdemonaco/24-ensure-the-lease-database-parameter-is-redacted

feat(server): redact password field in lease/host database log output

- Merge pull request #31 from pdemonaco/29-provider-autoload-failures

fix provider autoload failures


## [0.8.0] - 2026-03-02


### Bugfix

- *(reservation)* Guard json flush when hosts-database is staged in-run

- *(server)* Purge inline reservations when hosts-database is configured


### Documentation

- Readme references and metadata

- *(readme)* Fix parameter names and add hosts-database docs


### Feature

- *(reservation)* Add unix_socket provider and host_database support


### Other

- *(acceptance)* Add host_database and unix_socket provider acceptance tests

- Merge pull request #28 from pdemonaco/postgresql-hosts

postgres hosts-database


## [0.7.0] - 2026-02-28


### Bugfix

- Cwd determinism problem

- *(providers)* Commit scope/reservation changes when server is in catalog

- *(providers)* Clean up all staged temp dirs after commit_all!


### Chore

- Ignore samples

- Update module install instructions

- Metadata & reference bump


### Feature

- *(providers)* Emit debug output when --debug flag is passed

- *(providers)* Surface kea validation errors as puppet errors

- *(providers)* Add kea_dhcp_v4_commit hidden resource for single-commit architecture

- *(ddns)* Introduce kea_ddns_commit hidden resource

- *(dhcp4)* Add interfaces-config support to kea_dhcp_v4_server


### Other

- *(acceptance)* Add kea_dhcp_v4_commit provider spec and update error patterns

- *(acceptance)* Restore ddns config after invalid-config context

- *(acceptance)* Move let block to top of describe group

- Merge pull request #22 from pdemonaco/21-produce-debug-output

Major enhancements:
- Interface configuration
- Restructuring providers so they synchronously commit
- display errors as puppet errors for user visibility


## [0.6.0] - 2026-02-22


### Chore

- Version bump


### Documentation

- Document lease_backend_install_mode parameter


### Feature

- Add lease_backend_install_mode parameter


### Other

- Add instance and database mode acceptance tests

- Merge pull request #20 from pdemonaco/fix-postgresql-home

Fix postgresql home


## [0.5.0] - 2026-02-18


### Chore

- Metadata version bump


### Feature

- Make domain_name a namevar on kea_ddns_domain


### Other

- Merge pull request #17 from pdemonaco/minor-type-tweaks

Minor type tweaks


### Refactor

- Remove name parameter from type alias structs


## [0.4.0] - 2026-02-16


### Chore

- Configure templates

- Regenerated reference.md & metadata bump


### Documentation

- Add param documentation to alias structs


### Feature

- Parameter type constraints

- Types for external use

- Make hostname a namevar for kea_dhcp_v4_reservation

- Enforce mac address format for kea_dhcp_v4_reservation identifier

- Add comprehensive type aliases for external module use


### Other

- Merge pull request #13 from pdemonaco/fix-types

type checking enhancements


## [0.3.0] - 2026-02-09


### Bugfix

- *(install)* Add log4cplus dependency for isc-kea

- *(ddns)* Align DDNS provider commit pattern with DHCPv4

- *(ddns)* Resolve provider cache and commit coordination issues


### Chore

- *(claude)* Update instructions

- Doc generation & metadata


### Documentation

- *(contributing)* Single acceptance test

- Generated reference.md

- Add DDNS functionality documentation


### Feature

- *(ddns)* Add dynamic DNS support for Kea DHCP

- *(dhcp_ddns)* Add dhcp-ddns configuration support to kea_dhcp module


### Other

- Merge pull request #9 from pdemonaco/ddns-support

feat(ddns): add dynamic DNS support for Kea DHCP


## [0.2.0] - 2026-02-02


### Bugfix

- *(reservation)* Resolve resource ordering and acceptance test issues


### Chore

- Metadata bump


### Documentation

- Reference.md update


### Feature

- Host reservation functionality

- Determine scope by ip


### Other

- Merge pull request #7 from pdemonaco/host-reservation-provider

host reservation provider


## [0.1.0] - 2026-02-01


### Bugfix

- Rubocop errors & validate pools

- Config file path location

- Isc-repo install & acceptence epel

- Postgresql installation & database init

- Excessively enforced constraint

- Database initialization test

- Linter and rspec inconsistencies

- Acceptance test and provider bugs

- Acceptance test post-apply cleanup


### Chore

- Claude pr assistant workflow

- Claude code review workflow

- Suppress claude on my PRs

- Puppet litmus dependencies

- Claude AI test code definition

- Claude fix

- Convert to sysbee & fix acceptance

- Ci/cd fixes and commit linter

- More ci/cd shizzle

- Lint our commits iff the pdk tests pass

- Ditch pdk for unit/validation

- Ci/cd credentials for acceptance

- Updates to claudes bounds

- Consolidated attempts to fix acceptance

- Ci/cd for release and linting

- Missing changelog generator

- Pdk sync fixes

- Make pdk update work

- Missing tests for coverage


### Documentation

- Updated test documentation

- Update ci/cd path name

- Readme and reference


### Feature

- Initial workflow for pdk testing on push

- Dhcp4 scope provider initial version

- Dhcp_v4_server provider & tests

- Acceptance testing - stage 1

- Centralized variable name definitions

- Acceptance on 8 and 9

- Pgsql hook in server spec


### Maintenance

- Initial commit

- Arrow alingment for pdk linter


### Other

- Service declaration config

- Install & postgresql backend definition

- Postgre install spec

- Merge pull request #2 from pdemonaco/add-claude-github-actions-1769958671127

Add Claude Code GitHub Workflow

- Merge pull request #3 from pdemonaco/supress-claude-for-my-commits

chore: suppress claude on my PRs

- Merge pull request #1 from pdemonaco/non-slop-acceptance

Working initial version, probably.

- Merge pull request #4 from pdemonaco/changelog-generator

chore: missing changelog generator

- Merge pull request #5 from pdemonaco/sync-fixes

Sync fixes


### Refactor

- Declare the yumrepos as defines



