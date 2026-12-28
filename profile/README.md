<!-- SPDX-License-Identifier: LicenseRef-PolyForm-Internal-Use-1.0.0 -->
<!-- Copyright (C) 2006-2026 DIY Accounting Limited -->

# DIY Accounting

Bookkeeping spreadsheets and filing software for small UK businesses, from [DIY Accounting Limited](https://diyaccounting.co.uk).

| Product | What it does |
|---|---|
| [Spreadsheets](https://spreadsheets.diyaccounting.co.uk) | Excel bookkeeping for sole traders, the self-employed, taxi drivers and small companies. Free to use |
| [Submit](https://submit.diyaccounting.co.uk) | Files VAT returns and Company Tax Returns with HMRC, and accounts with Companies House, from your own records |
| [DIYA-GL](https://diya-gl.co.uk) | An open file format for a year of bookkeeping, with an engine that reads and writes it |

## The public repositories

| Repository | What is in it |
|---|---|
| [diya-submit](https://github.com/diy-accounting-uk/diya-submit) | The Submit web app: JavaScript on AWS Lambda, its pages, its MCP server and its AWS CDK stacks in Java |
| [diya-spreadsheets](https://github.com/diy-accounting-uk/diya-spreadsheets) | The spreadsheets, the site that serves them, and the DIYA-GL format, engine and site |
| [diya-www](https://github.com/diy-accounting-uk/diya-www) | The gateway site, www.diyaccounting.co.uk |
| [diya-root](https://github.com/diy-accounting-uk/diya-root) | The DNS of diyaccounting.co.uk and the holding page |
| [diya-ledger](https://github.com/diy-accounting-uk/diya-ledger) | The place for the DIYA Ledger site. It holds no site code yet |
| [diya-archive](https://github.com/diy-accounting-uk/diya-archive) | Earlier editions of the spreadsheets, kept as history |
| [diya-submit-plugin](https://github.com/diy-accounting-uk/diya-submit-plugin) | The Submit plugin for Claude. It is a copy: changes go to `diya-submit` |
| [homebrew-diya-gl](https://github.com/diy-accounting-uk/homebrew-diya-gl) | The Homebrew tap for the `diya-gl` command |
| [macports-ports](https://github.com/diy-accounting-uk/macports-ports) | A fork of the MacPorts tree, for our port of `diya-gl` |

## The licence

The source is there to read. Most of it is under the PolyForm Internal Use License 1.0.0, which lets you use it for your own business and does not let you pass it on. The DIYA-GL engine is under Apache 2.0. Each repository has its `LICENSE`, and [LICENSING.md](https://github.com/diy-accounting-uk/diya-spreadsheets/blob/main/LICENSING.md) says which licence covers which file.

## Read the code

Clone any of these repositories and start with its `README.md`.

## Questions

Email [support@diyaccounting.co.uk](mailto:support@diyaccounting.co.uk), or raise an issue in the repository that it is about. Anyone can read an issue, so put no personal or business figures in one. For a security fault, follow [SECURITY.md](https://github.com/diy-accounting-uk/diya-submit/blob/main/SECURITY.md): tell us privately first.
