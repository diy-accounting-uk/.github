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

## The private repositories

| Repository | What is in it |
|---|---|
| [diya-repositoryminus1](https://github.com/diy-accounting-uk/diya-repositoryminus1) | Where the work on all of the repositories is run from: the board of open work, the plans, the rules and the skills |
| [diya-private](https://github.com/diy-accounting-uk/diya-private) | The company's own papers |

GitHub shows "404" for these two to anyone without access.

## The licence

The source of the public repositories is there to read. Most of it is under the PolyForm Internal Use License 1.0.0, which lets you use it for your own business and does not let you pass it on. The DIYA-GL engine is under Apache 2.0. Each repository has its `LICENSE`, and [LICENSING.md](https://github.com/diy-accounting-uk/diya-spreadsheets/blob/main/LICENSING.md) says which licence covers which file.

## Work on your computer

Start from `diya-repositoryminus1`, with the products beside it in one folder. You need access to it: ask at the address below.

```bash
mkdir diy-accounting && cd diy-accounting
for r in diya-repositoryminus1 diya-private diya-submit diya-spreadsheets diya-www diya-root diya-ledger; do
  gh repo clone diy-accounting-uk/$r
done
cd diya-repositoryminus1
./ccode
```

`./ccode` starts [Claude Code](https://code.claude.com/docs) there, with every product beside it. Send the first message below.

With no access to it, you can clone any public repository and read its `README.md`.

## Ask Claude in your browser

You need a Claude plan that includes Claude Code, and a GitHub account.

1. Open [claude.ai/code](https://claude.ai/code) and sign in.
2. Connect GitHub when the page asks for it.
3. Open the repository selector below the input box and choose `diya-repositoryminus1`. With no access to it, choose a public repository: a session can read any of them.
4. Send this as the first message:

   ```
   I am new here. Read README.md, and repositories.toml and CLAUDE.md if they are here. Then tell me what each repository is for, how work goes from a plan to production, and where to start reading. This is a visit: run no skill, start no task, and change nothing.
   ```

[The documentation](https://code.claude.com/docs/en/web-quickstart) has each step in full.

## Questions

Email [support@diyaccounting.co.uk](mailto:support@diyaccounting.co.uk), or raise an issue in the repository that it is about. Anyone can read an issue, so put no personal or business figures in one. For a security fault, follow [SECURITY.md](https://github.com/diy-accounting-uk/diya-submit/blob/main/SECURITY.md): tell us privately first.
