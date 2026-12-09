## 9.0.8 (2026-12-09)

### Code Refactoring

* bump `Microsoft Entra Id` package template version to 3.3.23 bf77152
* bump `Okta` package template version to 3.2.3 b5af82a
* bump `Threat Intelligence` package template version to 3.2.3 8a30ac4

### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.13.11 9950069

## 9.0.7 (2026-12-03)

### Code Refactoring

* bump `Microsoft Entra Id` package template version to 3.3.21 d37298e

### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.13.10 3493923
* **deps:** update dependency terraform-docs to v0.25.1 853425b

## 9.0.6 (2026-11-18)

### Code Refactoring

* bump `SentinelOne` package template version to 3.2.3 e8d7021

### Miscellaneous Chores

* **deps:** update dependency tflint to v0.66.0 616432b

## 9.0.5 (2026-11-13)

### Bug Fixes

* align bool parameter type casing with Azure to avoid drift 0a703d9

### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.13.9 c5f50d7

## 9.0.4 (2026-11-12)

### Code Refactoring

* bump `Azure Activity` package template version to 3.2.2 e9dcc14
* bump `Azure Key Vault` package template version to 3.2.2 95cd1cd
* bump `CEF` package template version to 3.2.2 73af528
* bump `Fortigate` package template version to 3.2.2 0796b5f
* bump `Google Workspace` package template version to 3.2.2 6cdedae
* bump `Microsoft 365` package template version to 3.2.2 7c5105b
* bump `Microsoft Entra Id` package template version to 3.3.20 7072450
* bump `Microsoft XDR` package template version to 3.2.2 3979643
* bump `Okta` package template version to 3.2.2 2554a0a
* bump `SentinelOne` package template version to 3.2.2 52c7d5e
* bump `Sophos Endpoint` package template version to 3.2.2 ed94c47
* bump `Syslog` package template version to 3.2.3 d92535d
* bump `Threat Intelligence` package template version to 3.2.2 3d67529
* bump `Windows Security` package template version to 3.2.1 c0853dd

### Continuous Integration

* **release:** drop semantic-release-slack-bot, the receiver posts releases eef53d1

### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.13.0 3293044
* **deps:** update dependency opentofu to v1.13.1 7594c8f
* **deps:** update dependency opentofu to v1.13.2 091fe05
* **deps:** update dependency tflint to v0.65.0 e8f9226
* **deps:** update pre-commit hook crate-ci/committed to v1.1.12 7dd92cd

## 9.0.3 (2026-09-16)

### Code Refactoring

* bump `Google Workspace` package template version to 3.1.0 d7f0644
* bump `Microsoft Entra Id` package template version to 3.3.17 704fafb
* bump `Microsoft XDR` package template version to 3.0.18 1964653
* bump `Okta` package template version to 3.1.10 293f17b
* bump `SentinelOne` package template version to 3.1.3 077da1b

## 9.0.2 (2026-09-03)

### Code Refactoring

* bump `Cloudflare` package template version to 3.0.4 67fcf89
* bump `Google Workspace` package template version to 3.0.6 527a3ac
* bump `Microsoft XDR` package template version to 3.0.17 0a86e81
* bump `SentinelOne` package template version to 3.1.2 c970307

## 9.0.1 (2026-08-31)

### Code Refactoring

* bump `Microsoft Entra Id` package template version to 3.3.16 7ddd5e4
* bump `Microsoft XDR` package template version to 3.0.16 2ae56dc
* bump `SentinelOne` package template version to 3.1.1 cfebeb1
* bump `Windows Security` package template version to 3.0.13 3efc47e

### Miscellaneous Chores

* **deps:** ⬆️ update tools 🔗 7f69980

## 9.0.0 (2026-08-24)

### ⚠ BREAKING CHANGES

* **SREAA-368:** the minimum OpenTofu version is raised to `1.12` and the AzureRM provider is
constrained to `~> 5.0`, so consumers must upgrade both before using this release. Two
provider-level behaviour changes shipped with AzureRM 5.0 also apply:
`resource_provider_registrations` now defaults to `none` instead of `legacy`, so no resource
provider is registered automatically anymore, and the `enhanced_validation` block moved inside
`features` with location and resource provider validation now disabled by default, which defers
those errors from plan time to apply time.

### Features

* **SREAA-368:** upgrade module to v9 (OpenTofu >= 1.12, AzureRM ~> 5.0) 8f0800c

### Miscellaneous Chores

* **SREAA-368:** synchronize committed.toml and AGENTS.md from the ci template d0d8b2b
* **v9:** 🐛 synchronize common files and docs b4cf3aa

## 8.6.13 (2026-08-05)

### Code Refactoring

* bump `Okta` package template version to 3.1.9 ad47fc7
* bump `Threat Intelligence` package template version to 3.0.21 f7c3791

## 8.6.12 (2026-07-29)

### Code Refactoring

* bump `Threat Intelligence Okta` package template version to 3.0.20 7b61f28

### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.12.5 8b982ff
* **deps:** update dependency tflint to v0.64.0 13a5cc5
* **ti:** remove metadata key 3455b88

## 8.6.11 (2026-07-22)

### Code Refactoring

* bump `Microsoft Entra ID` package template version to 3.3.15 90ffa70
* bump `Okta` package template version to 3.1.8 a5e2172

### Miscellaneous Chores

* **ti:** fix parameter typo a2c16f2

## 8.6.10 (2026-07-20)

### Bug Fixes

* **tflint:** 🐛 bump Azure rules version, fix signature bug 16959aa

### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.12.4 8e061f4

## 8.6.9 (2026-07-17)

### Code Refactoring

* bump `SentinelOne` package template version to 3.1.0 2ff3a7c
* update `Threat Intelligence` package to use the new one d4cc9d4

## 8.6.8 (2026-07-09)

### Code Refactoring

* bump `Darktrace` package template version to 3.0.1 68a73d3
* bump `Google Workspace` package template version to 3.0.5 446b1c2
* bump `Microsoft Entra ID` package template version to 3.3.14 ef462c8

## 8.6.7 (2026-07-02)

### Code Refactoring

* bump `AWS` package template version to 3.0.10 e46d305
* bump `Azure Key Vault` package template version to 3.0.3 b3b207a
* bump `Cisco Meraki` package template version to 3.0.6 8d77474
* bump `Cloudflare` package template version to 3.0.3 71ed60f
* bump `Darktrace` package template version to 3.0.0 47e0ae1
* bump `Fortigate` package template version to 3.0.9 404d162
* bump `Microsoft Entra ID` package template version to 3.3.13 9b23016
* bump `Microsoft XDR` package template version to 3.0.15 8dc1798

### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.12.1 65921bd
* **deps:** update dependency opentofu to v1.12.2 17029ab
* **deps:** update dependency opentofu to v1.12.3 1b0d7bc
* **deps:** update dependency tflint to v0.63.1 37f951b
* **deps:** update pre-commit hook tofuutils/pre-commit-opentofu to v2.4.0 205841f
* **deps:** update pre-commit hook tofuutils/pre-commit-opentofu to v2.4.1 9782287
* **deps:** update pre-commit hook tofuutils/pre-commit-opentofu to v2.4.2 36879a4

## 8.6.6 (2026-05-27)

### Code Refactoring

* bump `AWS` package template version to 3.0.9 751a939
* bump `Azure Firewall` package template version to 3.0.6 935ed5b

### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.11.7 e6395f0
* **deps:** update dependency opentofu to v1.12.0 86e00f9
* **deps:** update dependency terraform-docs to v0.24.0 2792adf
* **deps:** update dependency tflint to v0.62.1 ca695f7

## 8.6.5 (2026-05-15)

### Code Refactoring

* replace old Cloudflare package with the new one (Cloudflare CCF) 4ccbb9d

## 8.6.4 (2026-05-15)

### Code Refactoring

* bump `Azure Activity` package template version to 3.0.4 dcb519c
* bump `Entra ID` package template version to 3.3.12 8ef13e3
* bump `Google Workspace` package template version to 3.0.4 23eeafe
* bump `Okta` package template version to 3.1.7 7064b79
* bump `SentinelOne` package template version to 3.0.9 0089c24
* bump `Sophos Endpoint` package template version to 3.0.8 99b3650
* bump `Windows Security` package template version to 3.0.12 ff159fb

### Miscellaneous Chores

* **deps:** 🔗 update mise conf for OpenTofu 1222e65
* **deps:** update dependency terraform-docs to v0.23.0 468611d
* **deps:** update pre-commit hook tofuutils/pre-commit-opentofu to v2.3.0 ec2afff
* **pre-commit:** 🔧 move to prek 2afdbd2
* **tfdocs:** bump tfdocs to v0.22 🔧 0375c33
* update mise.lock file fe25397

## 8.6.3 (2026-03-27)

### Bug Fixes

* **trivy:** 🐛 drop unsafe trivy pre-commit 🔒️ 2f0728f

### Code Refactoring

* update module structure and Github actions 👷 08f6e4f

### Miscellaneous Chores

* **AI:** 🤖 add AI Agents instructions for Contributing 81d8b30
* **deps:** update dependency trivy to v0.69.2 ea0f0e1
* **deps:** update dependency trivy to v0.69.3 2b80235

## 8.6.2 (2026-02-27)

### Code Refactoring

* bump `Azure Firewall` package template version to 3.0.5 826a5c9
* bump `Entra ID` package template version to 3.3.8 5d202e5
* bump `Google Workspace` package template version to 3.0.3 898f128

### Miscellaneous Chores

* **deps:** 🔗 bump tflint rules version 1f559ae
* **deps:** update dependency opentofu to v1.11.5 fd9adf4
* **deps:** update pre-commit hook crate-ci/committed to v1.1.11 74a2d20

## 8.6.1 (2026-02-12)

### Code Refactoring

* bump `Threat Intelligence` package template version to 3.1.3 e8c76ec
* bump `Windows Security` package template version to 3.0.11 878193d
* **gitlab MR template:** ♻️ update default reviewers group with Azure Factory 🔧 5f1f54b

### Miscellaneous Chores

* **deps:** update dependency tflint to v0.61.0 76239e3
* **deps:** update dependency trivy to v0.69.0 6181922
* **deps:** update dependency trivy to v0.69.1 8598a7a

## 8.6.0 (2026-01-30)

### Features

* bump `Microsoft XDR` package template version to 3.0.13 bc1e4f6

### Code Refactoring

* bump `AWS` package template version to 3.0.8 2fbf838
* bump `Cisco Meraki` package template version to 3.0.5 11d75b0
* bump `Entra ID` package template version to 3.3.7 43a1a25
* bump `Okta` package template version to 3.1.4 75702d2
* bump `SentinelOne` package template version to 3.0.7 4d4790d
* bump `Windows Security` package template version to 3.0.10 286e8eb
* bump `Zscaler Private Access` package template version to 3.0.4 f1f8872

### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.11.2 73ee429
* **deps:** update dependency opentofu to v1.11.3 0a46a4e
* **deps:** update dependency opentofu to v1.11.4 cc282b7
* **deps:** update dependency pre-commit to v4.4.0 38c8204
* **deps:** update dependency pre-commit to v4.5.0 9064b77
* **deps:** update dependency pre-commit to v4.5.1 b4a9cf0
* **deps:** update dependency tflint to v0.60.0 64445fe
* **deps:** update dependency trivy to v0.68.1 b528805
* **deps:** update dependency trivy to v0.68.2 48a3d24
* **deps:** update pre-commit hook crate-ci/committed to v1.1.10 bbe97de
* **deps:** update pre-commit hook crate-ci/committed to v1.1.8 884269f
* **deps:** update pre-commit hook crate-ci/committed to v1.1.9 ce5e146
* **deps:** update tools 612d672

## 8.5.4 (2025-11-07)

### Code Refactoring

* bump `Azure WAF` package template version to 3.0.2 435777c

### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.10.7 908b535

## 8.5.3 (2025-10-31)

### Code Refactoring

* bump `AWS` package template version to 3.0.7 619a771
* bump `Sophos Endpoint` package template version to 3.0.6 3d6f86a

### Miscellaneous Chores

* **deps:** update dependency trivy to v0.67.2 b393b11
* **deps:** update pre-commit hook tofuutils/pre-commit-opentofu to v2.2.2 a5379a3

## 8.5.2 (2025-10-10)

### Code Refactoring

* bump `Entra ID` package template version to 3.3.6 2ef0830

### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.10.6 3635d6e
* **deps:** update dependency trivy to v0.67.0 742015b
* **deps:** update dependency trivy to v0.67.1 716cdea

## 8.5.1 (2025-09-05)

### Code Refactoring

* bump `Google Workspace` package template version to 3.0.2 e31d08f
* bump `Zscaler Private Access` package template version to 3.0.3 c057816

### Miscellaneous Chores

* **deps:** update dependency tflint to v0.59.1 4e85a80
* **deps:** update dependency trivy to v0.66.0 08a6b89

## 8.5.0 (2025-08-29)

### Features

* **AZ-1611:** remove rule submodule 4940363

### Code Refactoring

* bump `CEF` package template version to 3.0.6 84db5f6

### Miscellaneous Chores

* **deps:** 🔗 bump AzureRM provider version to v4.31+ e01ee5f

## 8.4.1 (2025-08-19)

### Code Refactoring

* bump `Proofpoint POD` package template version to 3.0.5 483cb6f
* bump `Proofpoint TAP` package template version to 3.0.10 b783482
* fix `lookbackDuration` field on new Conditional Access Entra builtin rules 655f13e

### Miscellaneous Chores

* **deps:** update pre-commit hook pre-commit/pre-commit-hooks to v6 598e8be
* **deps:** update tools c0db22e

## 8.4.0 (2025-08-01)

### Features

* bump  package template version to 3.0.6 + update embedded rule a12d1d2

### Bug Fixes

* lowercase string type for Data Collection Rules bf5ac97

### Code Refactoring

* bump `Cisco Meraki` package template version to 3.0.4 64ec10f
* bump `Entra ID` package template version to 3.3.5 + update embedded rules db82cf2
* bump `Google Workspace` package template version to 3.0.1 92ad074

### Miscellaneous Chores

* **deps:** update tools bdc0c49

## 8.3.0 (2025-07-18)

### Features

* add `Proofpoint POD` and `Proofpoint TAP` packages f1e250c

### Code Refactoring

* bump `CEF` package template version to 3.0.5 e0ceebc
* bump `Threat Intelligence` package template version to 3.1.2 + update embedded rule 2ea170c
* bump `Zscaler Private Access` package template version to 3.0.2 d7044c7

### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.10.3 97f171b
* **deps:** update dependency tflint to v0.58.1 ae1f7c3

## 8.2.2 (2025-07-04)

### Code Refactoring

* bump `CEF` package template version to 3.0.4 3ed143b
* bump `Entra ID` package template version to 3.3.3 + update embedded rule 5a0c34c

### Miscellaneous Chores

* **⚙️:** ✏️ update template identifier for MR review 639b7f9
* 🗑️ remove old commitlint configuration files ff2f4c1
* **deps:** update dependency opentofu to v1.10.0 2012894
* **deps:** update dependency opentofu to v1.10.1 eca4c1b
* **deps:** update dependency opentofu to v1.9.1 4bb7390
* **deps:** update dependency tflint to v0.57.0 846d89a
* **deps:** update dependency tflint to v0.58.0 90182a3
* **deps:** update dependency trivy to v0.62.0 c8230d3
* **deps:** update dependency trivy to v0.62.1 4e2a4a2
* **deps:** update dependency trivy to v0.63.0 f692b0d
* **deps:** update pre-commit hook tofuutils/pre-commit-opentofu to v2.2.1 be87494
* **deps:** update tools 4574c71

## 8.2.1 (2025-04-25)

### Code Refactoring

* bump `Entra ID` package template version to 3.3.1 + update embedded rules 585ab7d

### Miscellaneous Chores

* **deps:** update dependency trivy to v0.61.1 47bd3da

## 8.2.0 (2025-04-16)

### Features

* bump `Microsoft XDR` package template version to 3.0.12 + update embedded rules 616d631

### Miscellaneous Chores

* **deps:** update dependency terraform-docs to v0.20.0 101cd71

## 8.1.0 (2025-04-01)

### Features

* bump `AWS` package template version to 3.0.5 07ca2a9
* bump `Azure Activity` package template version to 3.0.3 + update embedded rule 89159fa
* bump `Fortigate` package template version to 3.0.8 61f8af0

### Miscellaneous Chores

* **deps:** update dependency pre-commit to v4.2.0 872c5e0
* **deps:** update pre-commit hook tofuutils/pre-commit-opentofu to v2.2.0 892a99c
* **deps:** update tools f30f9c2

## 8.0.0 (2025-03-13)

### ⚠ BREAKING CHANGES

* **AZ-1088:** module v8 structure and updates

### Features

* **AZ-1088:** module v8 structure and updates 383a95d

### Miscellaneous Chores

* **deps:** update dependency trivy to v0.60.0 3d42e8c
* **deps:** update pre-commit hook alessandrojcm/commitlint-pre-commit-hook to v9.21.0 0d2397f
* **deps:** update pre-commit hook alessandrojcm/commitlint-pre-commit-hook to v9.22.0 d9a15e9

## 7.17.0 (2025-02-14)

### Features

* bump `Entra ID` package template version to 3.3.0 + update embedded rules 4f812a2
* bump `Microsoft 365` package template version to 3.0.5 + update embedded rules 4fb8fea
* bump `Okta` package template version to 3.1.3 + update embedded rules 55fcb30
* bump `SentinelOne` package template version to 3.0.6 + update embedded rules 5223e04
* bump `Syslog` package template version to 3.0.7 d71983f
* bump `Threat Intelligence` package template version to 3.1.1 + update embedded rules ca926cb
* bump `Zscaler Internet Access` package template version to 3.0.3 + update embedded rules 9d9f154

### Miscellaneous Chores

* **deps:** update dependency pre-commit to v4.1.0 7f64c5f
* **deps:** update dependency trivy to v0.59.1 76e870f
* **deps:** update tools 18c839a
* update Github templates 27e6c19

## 7.16.0 (2025-01-17)

### Features

* add `Sonicwall FW` package, version 3.1.1 f3bce66
* bump  package template version to 3.0.1 + update embedded rules cbac931
* bump  package template version to 3.0.3 0908383
* bump  package template version to 3.0.3 a53b71f
* bump  package template version to 3.0.9 + update embedded rules d92914e
* bump `AWS` package template version to 3.0.3 + update embedded rules 7175582
* bump `AWS` package template version to 3.0.4 + update embedded rules a7f49af
* bump `Entra ID` package template version to 3.2.10 + update embedded rules 59455e7
* bump `Okta` package template version to 3.1.0 + update embedded rules 65b38f2
* bump `Okta` package template version to 3.1.1 f19dd21
* bump `SentinelOne` package template version to 3.0.3 72b09ea
* bump `Sonicwall FW` package template version to 3.1.2 + update embedded rules e1dbbd7
* bump `Threat Intelligence` package template version to 3.0.8 b583915

### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.8.8 034f42f
* **deps:** update dependency opentofu to v1.9.0 fee3490
* **deps:** update dependency tflint to v0.55.0 53bd9f7
* **deps:** update dependency trivy to v0.58.1 fc5735b
* **deps:** update dependency trivy to v0.58.2 40bf80e
* **deps:** update pre-commit hook alessandrojcm/commitlint-pre-commit-hook to v9.20.0 1fb1fac
* **deps:** update tools 7cbe176
* update tflint config for v0.55.0 939add7

## 7.15.0 (2024-11-29)

### Features

* add `Cloudflare` package. Version 3.0.1 61b51d5
* add `Sophos Endpoint` package. Version : 3.0.5 7cb5043
* bump `Fortigate` package template version to 3.0.7 8a51888
* bump `Microsoft XDR` package template version to 3.0.10 d7de871
* bump `Okta` package template version to 3.0.10 e1697b8
* bump `Threat Intelligence` package template version to 3.0.7 + update embedded rules 913b73c

### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.8.6 99e7f43
* **deps:** update dependency tflint to v0.54.0 383b037
* **deps:** update dependency trivy to v0.57.1 02fdf23
* **deps:** update pre-commit hook alessandrojcm/commitlint-pre-commit-hook to v9.19.0 4124ae5
* **deps:** update tools 4acfc46

## 7.14.0 (2024-10-24)

### Features

* bump `Google Workspace` package template version to 3.0.0 + update embedded rule 15d5871
* bump `Okta` package template version to 3.0.9 aa9f128
* bump `Windows Security` package template version to 3.0.9 61282ae

### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.8.4 f358bf1
* **deps:** update dependency pre-commit to v4.0.1 a18555d
* **deps:** update dependency trivy to v0.56.2 946d03a
* **deps:** update pre-commit hook tofuutils/pre-commit-opentofu to v2.1.0 ab51515
* remove deprecated rule `TI Map URL Entity to OfficeActivity Data` b83a6c8
* update examples structure 9a2b948

## 7.13.1 (2024-10-08)

### Documentation

* update submodule READMEs with terraform-docs abf7aae

### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.8.3 757793b
* **deps:** update dependency pre-commit to v4 f74756a
* **deps:** update dependency trivy to v0.56.1 765df25
* **deps:** update pre-commit hook pre-commit/pre-commit-hooks to v5 d501092
* prepare for new examples structure 80dd516

## 7.13.0 (2024-10-04)

### Features

* add `Azure Activity` package. Version 3.0.2 0deec06
* add `Azure Key Vault` package. Version 3.0.2 3ae0f95
* add `Azure Network Security Groups` package. Version 2.0.2 6141676
* add `CyberArk PAM` package. Version 3.0.2 43dbcb8
* add `Darktrace` package. Version 2.0.1 df38dc5
* bump `Microsoft XDR` package template version to 3.0.9 63db4a8
* bump `Threat Intelligence` package template version to 3.0.6 + update embedded rules ba84cd1

## 7.12.0 (2024-10-03)

### Features

* bump `Microsoft 365` package template version to 3.0.4 + update embedded rules 090edd3
* bump `SentinelOne` package template version to 3.0.2 + update embedded rules 10dc65c
* bump `Syslog` package template version to 3.0.6 + update embedded rules dda103d
* bump `Threat Intelligence` package template version to 3.0.5 3e9fa2a
* use Claranet "azurecaf" provider eb71b6b

### Documentation

* update README badge to use OpenTofu registry b6c4c50

### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.8.2 146f426
* **deps:** update dependency terraform-docs to v0.19.0 7159978
* **deps:** update dependency trivy to v0.55.0 61750a5
* **deps:** update dependency trivy to v0.55.1 bf6f91a
* **deps:** update dependency trivy to v0.55.2 f228f5b
* **deps:** update pre-commit hook alessandrojcm/commitlint-pre-commit-hook to v9.18.0 34775f2
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.94.1 f556d6a
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.94.2 3c8d2c4
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.94.3 b46eca9
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.95.0 d611135
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.96.0 8bd13a6
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.96.1 5c28e54

## 7.11.0 (2024-08-30)

### Features

* bump `Cisco Meraki` package template version to 3.0.2 dd2e59b
* bump `Fortinet Fortigate` package template version to 3.0.6 e487159
* bump `Microsoft Entra ID` package template version to 3.2.9 + update embedded rules bba0ca4
* bump `Okta` package template version to 3.0.8 ca5d4ba
* bump `Zscaler Private Access` package template version to 3.0.0 + update embedded rules a40fc3d

### Miscellaneous Chores

* **deps:** update pre-commit hook alessandrojcm/commitlint-pre-commit-hook to v9.17.0 8cc2704
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.92.3 20c8d0d
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.93.0 03fd14c
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.94.0 c984e94

## 7.10.0 (2024-08-23)

### Features

* bump `Threat Intelligence` package template version to 3.0.4 + update embedded rules 81ff4ba
* bump `Zscaler Internet Access` package template version to 3.0.2 + update embedded rules 5aef988

### Miscellaneous Chores

* **deps:** update dependency tflint to v0.53.0 535588f
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.92.2 86935b5

## 7.9.0 (2024-08-09)


### Features

* bump `Microsoft Entra ID` package template version to 3.2.8 + update embedded rules 82884f0
* bump `Syslog` package template version to 3.0.5 45d88b6
* bump `Windows Security` package template version to 3.0.8 739d088
* bump `Zscaler Internet Access` package template version to 3.0.1 + update embedded rules fc0eacc


### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.8.0 69d26c7
* **deps:** update dependency opentofu to v1.8.1 c85bff5
* **deps:** update dependency pre-commit to v3.8.0 6f4a906
* **deps:** update dependency trivy to v0.54.1 0d22701
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.92.1 91f6afe

## 7.8.0 (2024-07-12)


### Features

* bump `Azure WAF` package template version to 3.0.1 + update embedded rules 2cc051d
* bump `Common Event Format` package template version to 3.0.1 2a9b3b5
* bump `Microsoft 365` package template version to 3.0.3 + update embedded rules e43c20e
* bump `Microsoft Entra ID` package template version to 3.2.7 + update embedded rules 952d148
* bump `Microsoft XDR` package template version to 3.0.8 + update embedded rules 1f42c19
* bump `Syslog` package template version to 3.0.4 + update embedded rules bc263d8
* bump `Windows Security` package template version to 3.0.7 + update embedded rules bded994


### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.7.3 fb63ed5
* **deps:** update dependency tflint to v0.51.2 3d59089
* **deps:** update dependency tflint to v0.52.0 36530ed
* **deps:** update dependency trivy to v0.52.1 eb5088b
* **deps:** update dependency trivy to v0.52.2 4e10ecc
* **deps:** update dependency trivy to v0.53.0 95b6470
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.92.0 084770f

## 7.7.0 (2024-06-07)


### Features

* bump `Common Event Format` package template version to 3.0.0 d04d177
* bump `Microsoft Entra ID` package template version to 3.2.5 + update embedded rules c5d25a1
* bump `Microsoft XDR` package template version to 3.0.7 + update embedded rules 4961083


### Bug Fixes

* correct entity for rule `External user added and removed in short timeframe` efca180


### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.7.2 b7fe26e
* **deps:** update dependency trivy to v0.52.0 4ffbdf9

## 7.6.0 (2024-05-31)


### Features

* bump `Windows Security` package template version to 3.0.6 + update embedded rules 0b5a022


### Bug Fixes

* correct entity for rule `External user added and removed in short timeframe` 61c8b82


### Miscellaneous Chores

* **deps:** update dependency terraform-docs to v0.18.0 fa9ebd8
* **deps:** update dependency trivy to v0.51.4 1f803aa

## 7.5.0 (2024-05-24)


### Features

* **AZ-1411:** add `Azure Web Application Firewall` package f521366
* bump `Microsoft 365` package template version to 3.0.2 + update embedded rules 0bce161
* bump `Microsoft XDR` package template version to 3.0.6 + update embedded rules cf38130


### Miscellaneous Chores

* **deps:** update dependency trivy to v0.51.2 fc7cca0

## 7.4.0 (2024-05-17)


### Features

* bump `Microsoft XDR` package template version to 3.0.5 + update embedded rules 7d3b911
* bump `SentinelOne` package template version to 3.0.1 727ccfa


### Bug Fixes

* correct entities for rule `Possible Phishing with CSL and Network Sessions` 08a77e2


### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.7.1 3c72b13
* **deps:** update dependency pre-commit to v3.7.1 9af19df
* **deps:** update dependency tflint to v0.51.1 b37351d
* **deps:** update dependency trivy to v0.51.0 bdb8b0a
* **deps:** update dependency trivy to v0.51.1 d20e8ba

## 7.3.0 (2024-05-03)


### Features

* bump `Azure Firewall` package template version to 3.0.4 + update embedded rules c27111b
* bump `Microsoft XDR` package template version to 3.0.4 + update embedded rules ed2e42d
* bump `Okta` package template version to 3.0.7 97743f5
* bump `Syslog` package template version to 3.0.3 + update embedded rules 812f234
* bump `Threat Intelligence` package template version to 3.0.3 + update embedded rules 54c5260
* bump `Windows Security` package template version to 3.0.5 + update embedded rules ffeef41


### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.7.0 8764e9f
* **deps:** update dependency tflint to v0.51.0 850b5e8

## 7.2.1 (2024-04-26)


### Bug Fixes

* **AzAPI:** provider pinned `< v1.13` to avoid breaking changes 3e7b40a


### Miscellaneous Chores

* **deps:** update dependency trivy to v0.50.2 dfc9c23
* **deps:** update dependency trivy to v0.50.4 19a428a
* **deps:** update renovate config for azure one + automerge 7d44cdf
* **pre-commit:** update commitlint hook acba527
* **release:** remove legacy `VERSION` file 1defa8b

## 7.2.0 (2024-04-19)


### Features

* **AZ-1389:** remove duplicate MITRE Technique value on these 2 rules: `AWS Config Service Resource Deletion Attempts` and `Suspicious AWS CLI Command Execution` 3dab5f2
* **AZ-1389:** update AWS package template to 3.0.2 version 65beebc


### Continuous Integration

* **AZ-1391:** enable semantic-release [skip ci] 4b3f1de
* **AZ-1391:** update semantic-release config [skip ci] 6c928b7

# v7.1.0 - 2024-04-12

Changed
  * AZ-1389: Add `incidentConfiguration` block + `CloudApplication` entity for these 2 rules: `NRT New access credential added to Application or Service Principal` and `NRT First access credential added to Application or Service Principal where no credential was present`

Fixed
  * AZ-1387: README typos

# v7.0.0 - 2024-03-29

Added
  * AZ-1365: Microsoft Sentinel Content module first release
