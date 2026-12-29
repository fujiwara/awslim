# Changelog

## [v0.9.3](https://github.com/fujiwara/awslim/compare/v0.9.2...v0.9.3) - 2026-12-29

### ☁️ AWS Service Updates
- Add startups to all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/269
- Add coda, codaaccess to all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/272
- Add kiroadmin; Remove lookoutequipment, proton in all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/273
### Other Changes
- Build added services before creating the all-services PR by @fujiwara in https://github.com/fujiwara/awslim/pull/271

## [v0.9.2](https://github.com/fujiwara/awslim/compare/v0.9.1...v0.9.2) - 2026-12-06

### Other Changes
- Fix the build of the context service by @fujiwara in https://github.com/fujiwara/awslim/pull/267

## [v0.9.1](https://github.com/fujiwara/awslim/compare/v0.9.0...v0.9.1) - 2026-12-06

### ☁️ AWS Service Updates
- Add accountaccessruntime to all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/250
- Add abusesignal, agentdiscovery, apiportal, connectscheduling, opensearchmemory, partnercentralmarketing, payments, sagemakergatewayruntime, sagemakerinferencerouterruntime to all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/254
- Add elbproxy to all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/256
- Add appconfigcloudextension, appmonetization, backupexternal, cloudextensions, credentialbroker, credentialbrokercontrol to all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/257
- Add amplifygen3, assurance, context to all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/264
- Add partnercentralanalytics to all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/265
### 📦 Dependency Updates
- Bump the aws-sdk-go-v2 group with 2 updates by @dependabot[bot] in https://github.com/fujiwara/awslim/pull/249
### Other Changes
- Keep a single PR for all-services.yaml updates by @fujiwara in https://github.com/fujiwara/awslim/pull/253
- Skip all-services build when new modules are not on the Go proxy yet by @fujiwara in https://github.com/fujiwara/awslim/pull/255
- Update dependencies by @fujiwara in https://github.com/fujiwara/awslim/pull/266

## [v0.9.0](https://github.com/fujiwara/awslim/compare/v0.8.0...v0.9.0) - 2026-10-26

### ☁️ AWS Service Updates
- Add endusermessaging, lambdaweb to all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/232
- Add sagemakertrainingsessionruntime to all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/234
- Remove finspace, finspacedata, tnb from all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/235
- Add continuum to all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/236
### Other Changes
- Apply JMESPath query to JSON representation of the response by @fujiwara in https://github.com/fujiwara/awslim/pull/239
- Write API response to stderr when --output-stream is "-" by @fujiwara in https://github.com/fujiwara/awslim/pull/240
- Update dependencies by @fujiwara in https://github.com/fujiwara/awslim/pull/241
- Use Debian trixie for the builder image and enable Dependabot for Docker by @fujiwara in https://github.com/fujiwara/awslim/pull/242
- Update GitHub Actions by @fujiwara in https://github.com/fujiwara/awslim/pull/246

## [v0.8.0](https://github.com/fujiwara/awslim/compare/v0.7.2...v0.8.0) - 2026-10-01

### 🚀 New Features
- Allow pinning service SDK versions with service@version by @fujiwara in https://github.com/fujiwara/awslim/pull/224

## [v0.7.2](https://github.com/fujiwara/awslim/compare/v0.7.1...v0.7.2) - 2026-09-25

### ☁️ AWS Service Updates
- Add cloudwatchomni, networksecuritymanager to all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/222
- Add eventbridgev2 to all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/223
### Other Changes
- Rename CLAUDE.md to AGENTS.md by @fujiwara in https://github.com/fujiwara/awslim/pull/219

## [v0.7.1](https://github.com/fujiwara/awslim/compare/v0.7.0...v0.7.1) - 2026-08-29

### 📦 Dependency Updates
- Update GitHub Actions and deduplicate test runs by @fujiwara in https://github.com/fujiwara/awslim/pull/217
### Other Changes
- Show embedded aws-sdk-go-v2 module versions by @fujiwara in https://github.com/fujiwara/awslim/pull/214
- Document what determines the binary size by @fujiwara in https://github.com/fujiwara/awslim/pull/216
- Parallelize the release workflow per OS/arch by @fujiwara in https://github.com/fujiwara/awslim/pull/218

## [v0.7.0](https://github.com/fujiwara/awslim/compare/v0.6.13...v0.7.0) - 2026-08-28
### 🚀 New Features
- Add client options support and environment variable flags by @fujiwara in https://github.com/fujiwara/awslim/pull/207
### ☁️ AWS Service Updates
- Add interconnect to all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/186
- Add resiliencehubv2 to all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/190
- Add sagemakerjobruntime to all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/192
- Add lambdacore, lambdamicrovms to all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/193
- Add sagemakerjobruntime to all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/191
- Add supportauthz; Remove iotevents, ioteventsdata, panorama, simspaceweaver in all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/195
- Add partnercentralrevenuemeasurement to all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/197
- Add pricingplanmanager to all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/200
- Add partnercentralrevenuemeasurement to all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/196
- Add agentregistry, agentregistrycontrol to all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/201
- Add accountaccess to all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/203
- Add iamtoolbox to all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/206
### 📦 Dependency Updates
- Bump goreleaser/goreleaser-action from 6.4.0 to 7.0.0 by @dependabot[bot] in https://github.com/fujiwara/awslim/pull/169
- Bump actions/upload-artifact from 5.0.0 to 7.0.0 by @dependabot[bot] in https://github.com/fujiwara/awslim/pull/170
- Bump docker/setup-buildx-action from 3.11.1 to 3.12.0 by @dependabot[bot] in https://github.com/fujiwara/awslim/pull/172
- Bump actions/setup-go from 6.0.0 to 6.3.0 by @dependabot[bot] in https://github.com/fujiwara/awslim/pull/173
- Bump docker/login-action from 3.6.0 to 3.7.0 by @dependabot[bot] in https://github.com/fujiwara/awslim/pull/174
- Bump github.com/mattn/go-shellwords from 1.0.12 to 1.0.13 by @dependabot[bot] in https://github.com/fujiwara/awslim/pull/189
- Bump github.com/alecthomas/kong from 1.10.0 to 1.15.0 by @dependabot[bot] in https://github.com/fujiwara/awslim/pull/188
- Bump github.com/google/go-jsonnet from 0.20.0 to 0.22.0 by @dependabot[bot] in https://github.com/fujiwara/awslim/pull/183
- Update aws-sdk-go-v2 to the latest version by @fujiwara in https://github.com/fujiwara/awslim/pull/209
- Update dependencies by @fujiwara in https://github.com/fujiwara/awslim/pull/213
### Other Changes
- Add CLAUDE.md by @fujiwara in https://github.com/fujiwara/awslim/pull/208
- Categorize release notes by labels by @fujiwara in https://github.com/fujiwara/awslim/pull/210
- Use tagpr:major/tagpr:minor labels for version bumps by @fujiwara in https://github.com/fujiwara/awslim/pull/211
- Support Go 1.26 and 1.27 by @fujiwara in https://github.com/fujiwara/awslim/pull/212

## [v0.6.13](https://github.com/fujiwara/awslim/compare/v0.6.12...v0.6.13) - 2026-04-08
- Remove pull_request_target labeled trigger from release workflow by @fujiwara in https://github.com/fujiwara/awslim/pull/175
- Add connecthealth to all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/177
- Add simpledbv2 to all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/178
- Add uxc to all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/179
- Add devopsagent to all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/180
- Add securityagent, sustainability to all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/181
- Add s3files to all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/184
- Add marketplacediscovery to all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/185

## [v0.6.2](https://github.com/fujiwara/awslim/compare/v0.6.1...v0.6.2) - 2026-02-28
- Skip code generation for services with no methods by @fujiwara in https://github.com/fujiwara/awslim/pull/167

## [v0.6.1](https://github.com/fujiwara/awslim/compare/v0.6.0...v0.6.1) - 2026-02-28
- Update Go version to 1.25/1.26 by @fujiwara in https://github.com/fujiwara/awslim/pull/165

## [v0.6.0](https://github.com/fujiwara/awslim/compare/v0.5.0...v0.6.0) - 2026-02-28
- Update all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/144
- Update all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/146
- Update all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/153
- Update all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/154
- Update all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/158
- Update all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/160
- Update all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/161
- Update all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/162
- Generate descriptive PR title/body for SDK update workflow by @fujiwara in https://github.com/fujiwara/awslim/pull/163
- Update Go to 1.24, apply go fix, and update AWS SDK dependencies by @fujiwara in https://github.com/fujiwara/awslim/pull/164
- Bump github.com/goccy/go-yaml from 1.17.1 to 1.19.2 by @dependabot[bot] in https://github.com/fujiwara/awslim/pull/157
- Bump docker/setup-qemu-action from 3.6.0 to 3.7.0 by @dependabot[bot] in https://github.com/fujiwara/awslim/pull/150
- Bump actions/checkout from 5.0.0 to 6.0.0 by @dependabot[bot] in https://github.com/fujiwara/awslim/pull/149
- Bump Songmu/tagpr from 1.8.4 to 1.9.0 by @dependabot[bot] in https://github.com/fujiwara/awslim/pull/133
- Bump docker/login-action from 3.5.0 to 3.6.0 by @dependabot[bot] in https://github.com/fujiwara/awslim/pull/134
- Bump actions/upload-artifact from 4.6.2 to 5.0.0 by @dependabot[bot] in https://github.com/fujiwara/awslim/pull/137

## [v0.5.0](https://github.com/fujiwara/awslim/compare/v0.4.5...v0.5.0) - 2025-11-21
- Update all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/135
- Update all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/138
- Update all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/139
- Update all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/140
- update to github.com/aws/aws-sdk-go-v2 v1.40.0 by @fujiwara in https://github.com/fujiwara/awslim/pull/142
- Update all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/141

## [v0.4.1](https://github.com/fujiwara/awslim/compare/v0.4.0...v0.4.1) - 2025-09-19
- Update all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/107
- Update all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/110
- Update all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/114
- Update all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/115
- Update all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/116
- Update all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/117
- Update all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/118
- Update all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/121
- Update all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/122
- Update all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/123
- Update all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/126
- Update all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/127
- Update all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/128
- Update all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/129
- Update all-services.yaml by @github-actions[bot] in https://github.com/fujiwara/awslim/pull/131
- Immutable release by @fujiwara in https://github.com/fujiwara/awslim/pull/132

## [v0.4.0](https://github.com/fujiwara/awslim/compare/v0.3.11...v0.4.0) - 2025-04-11
- Update all-services.yaml by @github-actions in https://github.com/fujiwara/awslim/pull/100
- Update all-services.yaml by @github-actions in https://github.com/fujiwara/awslim/pull/102
- update aws-sdk-go-v2. by @fujiwara in https://github.com/fujiwara/awslim/pull/105
- Bump the aws-sdk-go-v2 group with 2 updates by @dependabot in https://github.com/fujiwara/awslim/pull/98
- Bump github.com/alecthomas/kong from 0.9.0 to 1.10.0 by @dependabot in https://github.com/fujiwara/awslim/pull/104
- Bump github.com/google/go-cmp from 0.6.0 to 0.7.0 by @dependabot in https://github.com/fujiwara/awslim/pull/99
- Bump github.com/goccy/go-yaml from 1.12.0 to 1.17.1 by @dependabot in https://github.com/fujiwara/awslim/pull/103
- release docker image at released newer versions. by @fujiwara in https://github.com/fujiwara/awslim/pull/106

## [v0.3.11](https://github.com/fujiwara/awslim/compare/v0.3.10...v0.3.11) - 2025-02-26
- Update all-services.yaml by @github-actions in https://github.com/fujiwara/awslim/pull/84
- Update all-services.yaml by @github-actions in https://github.com/fujiwara/awslim/pull/86
- Update all-services.yaml by @github-actions in https://github.com/fujiwara/awslim/pull/90
- Update all-services.yaml by @github-actions in https://github.com/fujiwara/awslim/pull/95
- Bump the aws-sdk-go-v2 group across 1 directory with 2 updates by @dependabot in https://github.com/fujiwara/awslim/pull/93

## [v0.3.10](https://github.com/fujiwara/awslim/compare/v0.3.9...v0.3.10) - 2024-12-04
- set --parallelism 2 by @fujiwara in https://github.com/fujiwara/awslim/pull/80
- Bump the aws-sdk-go-v2 group across 1 directory with 2 updates by @dependabot in https://github.com/fujiwara/awslim/pull/76

## [v0.3.9](https://github.com/fujiwara/awslim/compare/v0.3.8...v0.3.9) - 2024-12-03
- Update all-services.yaml by @github-actions in https://github.com/fujiwara/awslim/pull/78

## [v0.3.8](https://github.com/fujiwara/awslim/compare/v0.3.7...v0.3.8) - 2024-11-28
- Update all-services.yaml by @github-actions in https://github.com/fujiwara/awslim/pull/68
- Update all-services.yaml by @github-actions in https://github.com/fujiwara/awslim/pull/70
- Update all-services.yaml by @github-actions in https://github.com/fujiwara/awslim/pull/71
- Update all-services.yaml by @github-actions in https://github.com/fujiwara/awslim/pull/72
- Update all-services.yaml by @github-actions in https://github.com/fujiwara/awslim/pull/73

## [v0.3.7](https://github.com/fujiwara/awslim/compare/v0.3.6...v0.3.7) - 2024-11-13
- Update all-services.yaml by @github-actions in https://github.com/fujiwara/awslim/pull/59
- Update all-services.yaml by @github-actions in https://github.com/fujiwara/awslim/pull/61
- Update all-services.yaml by @github-actions in https://github.com/fujiwara/awslim/pull/62
- Update all-services.yaml by @github-actions in https://github.com/fujiwara/awslim/pull/67

## [v0.3.6](https://github.com/fujiwara/awslim/compare/v0.3.5...v0.3.6) - 2024-10-03
- Update all-services.yaml by @github-actions in https://github.com/fujiwara/awslim/pull/51
- Update all-services.yaml by @github-actions in https://github.com/fujiwara/awslim/pull/54
- Update all-services.yaml by @github-actions in https://github.com/fujiwara/awslim/pull/53
- Update all-services.yaml by @github-actions in https://github.com/fujiwara/awslim/pull/57

## [v0.3.5](https://github.com/fujiwara/awslim/compare/v0.3.4...v0.3.5) - 2024-09-02
- Bump the aws-sdk-go-v2 group with 2 updates by @dependabot in https://github.com/fujiwara/awslim/pull/49

## [v0.3.4](https://github.com/fujiwara/awslim/compare/v0.3.3...v0.3.4) - 2024-08-29
- Update all-services.yaml by @github-actions in https://github.com/fujiwara/awslim/pull/47

## [v0.3.3](https://github.com/fujiwara/awslim/compare/v0.3.2...v0.3.3) - 2024-08-21
- Update all-services.yaml by @github-actions in https://github.com/fujiwara/awslim/pull/45

## [v0.3.2](https://github.com/fujiwara/awslim/compare/v0.3.1...v0.3.2) - 2024-08-02
- Update all-services.yaml by @github-actions in https://github.com/fujiwara/awslim/pull/40
- Update all-services.yaml by @github-actions in https://github.com/fujiwara/awslim/pull/43
- Bump the aws-sdk-go-v2 group with 2 updates by @dependabot in https://github.com/fujiwara/awslim/pull/41
- Bump github.com/goccy/go-yaml from 1.11.3 to 1.12.0 by @dependabot in https://github.com/fujiwara/awslim/pull/42

## [v0.3.1](https://github.com/fujiwara/awslim/compare/v0.3.0...v0.3.1) - 2024-07-09
- Update all-services.yaml by @github-actions in https://github.com/fujiwara/awslim/pull/38
- make for all services if sdk was updated. by @fujiwara in https://github.com/fujiwara/awslim/pull/39

## [v0.3.0](https://github.com/fujiwara/awslim/compare/v0.2.0...v0.3.0) - 2024-07-04
- Accept dynamic flags! by @fujiwara in https://github.com/fujiwara/awslim/pull/37

## [v0.2.0](https://github.com/fujiwara/awslim/compare/v0.1.3...v0.2.0) - 2024-07-03
- Bump the aws-sdk-go-v2 group with 2 updates by @dependabot in https://github.com/fujiwara/awslim/pull/27
- Bump actions/setup-go from 4 to 5 by @dependabot in https://github.com/fujiwara/awslim/pull/26
- Bump goreleaser/goreleaser-action from 5 to 6 by @dependabot in https://github.com/fujiwara/awslim/pull/25
- Add --camel option. by @fujiwara in https://github.com/fujiwara/awslim/pull/28
- Show the help URL when an "json: unknown field" error occurs. by @fujiwara in https://github.com/fujiwara/awslim/pull/29
- Rutime Configurations. by @fujiwara in https://github.com/fujiwara/awslim/pull/30
- add jsonnet native funcs by @fujiwara in https://github.com/fujiwara/awslim/pull/31
- Bump the aws-sdk-go-v2 group with 2 updates by @dependabot in https://github.com/fujiwara/awslim/pull/32
- Bump github.com/google/go-cmp from 0.5.9 to 0.6.0 by @dependabot in https://github.com/fujiwara/awslim/pull/33
- Add --debug flag by @fujiwara in https://github.com/fujiwara/awslim/pull/34
- Check sdk updates by @fujiwara in https://github.com/fujiwara/awslim/pull/35
- Update all-services.yaml by @github-actions in https://github.com/fujiwara/awslim/pull/36

## [v0.1.3](https://github.com/fujiwara/awslim/compare/v0.1.2...v0.1.3) - 2024-06-11
- fix: README typo by @ToshihitoKon in https://github.com/fujiwara/awslim/pull/22
- update sdk and services by @fujiwara in https://github.com/fujiwara/awslim/pull/23

## [v0.1.2](https://github.com/fujiwara/awslim/compare/v0.1.1...v0.1.2) - 2024-05-27
- feature: Add suport for building with specified OS/Arch by @ToshihitoKon in https://github.com/fujiwara/awslim/pull/20
- merge #20 into main by @fujiwara in https://github.com/fujiwara/awslim/pull/21

## [v0.1.1](https://github.com/fujiwara/awslim/compare/v0.1.0...v0.1.1) - 2024-05-24
- Refactoring by @fujiwara in https://github.com/fujiwara/awslim/pull/18
- update services based on latest sdk by @fujiwara in https://github.com/fujiwara/awslim/pull/19

## [v0.1.0](https://github.com/fujiwara/awslim/compare/v0.0.14...v0.1.0) - 2024-05-24
- Update README.md by @ijin in https://github.com/fujiwara/awslim/pull/17
- rename to awslim! by @fujiwara in https://github.com/fujiwara/awslim/pull/16

## [v0.0.14](https://github.com/fujiwara/awslim/compare/v0.0.13...v0.0.14) - 2024-05-23
- Add --raw-output (-r) option. by @fujiwara in https://github.com/fujiwara/awslim/pull/14
- add --follow-next option. by @fujiwara in https://github.com/fujiwara/awslim/pull/15

## [v0.0.13](https://github.com/fujiwara/awslim/compare/v0.0.12...v0.0.13) - 2024-05-22
- Jsonnet support. by @fujiwara in https://github.com/fujiwara/awslim/pull/11
- add --dry-run (-n) flag. by @fujiwara in https://github.com/fujiwara/awslim/pull/12
- Failure if unknown fields in Input struct. by @fujiwara in https://github.com/fujiwara/awslim/pull/13

## [v0.0.12](https://github.com/fujiwara/awslim/compare/v0.0.11...v0.0.12) - 2024-05-21
- build by env AWS_SDK_CLIENT_GO_GEN by @fujiwara in https://github.com/fujiwara/awslim/pull/9
- Docker builder by @fujiwara in https://github.com/fujiwara/awslim/pull/10

## [v0.0.11](https://github.com/fujiwara/awslim/compare/v0.0.10...v0.0.11) - 2024-05-20
- Add `--input-stream` option. by @fujiwara in https://github.com/fujiwara/awslim/pull/7
- add --output-stream(-o), --no-api-output(-n) option by @fujiwara in https://github.com/fujiwara/awslim/pull/8

## [v0.0.10](https://github.com/fujiwara/awslim/compare/v0.0.9...v0.0.10) - 2024-05-15

## [v0.0.9](https://github.com/fujiwara/awslim/compare/v0.0.8...v0.0.9) - 2024-05-15

## [v0.0.8](https://github.com/fujiwara/awslim/compare/v0.0.7...v0.0.8) - 2024-05-15
- add --version flag by @fujiwara in https://github.com/fujiwara/awslim/pull/5

## [v0.0.7](https://github.com/fujiwara/awslim/compare/v0.0.6...v0.0.7) - 2024-05-15

## [v0.0.6](https://github.com/fujiwara/awslim/compare/v0.0.4...v0.0.6) - 2024-05-15

## [v0.0.5](https://github.com/fujiwara/awslim/compare/v0.0.3...v0.0.5) - 2024-05-15

## [v0.0.4](https://github.com/fujiwara/awslim/compare/v0.0.3...v0.0.4) - 2024-05-15

## [v0.0.3](https://github.com/fujiwara/awslim/compare/v0.0.2...v0.0.3) - 2024-05-14
- add --query flag by @fujiwara in https://github.com/fujiwara/awslim/pull/3
- allows kebab-case method. by @fujiwara in https://github.com/fujiwara/awslim/pull/4

## [v0.0.2](https://github.com/fujiwara/awslim/compare/v0.0.1...v0.0.2) - 2024-05-09
- use alecthomas/kong by @fujiwara in https://github.com/fujiwara/awslim/pull/1
- replace generator code with text/template by @fujiwara in https://github.com/fujiwara/awslim/pull/2

## [v0.0.1](https://github.com/fujiwara/awslim/commits/v0.0.1) - 2024-05-09
