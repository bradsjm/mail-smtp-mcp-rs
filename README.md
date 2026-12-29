<div align="center">

# mail-smtp-mcp-rs

**Send email from your MCP client through your own SMTP accounts.**

[![npm version](https://img.shields.io/npm/v/@bradsjm/mail-smtp-mcp-rs?color=116466&style=flat)](https://www.npmjs.com/package/@bradsjm/mail-smtp-mcp-rs)
[![Latest release](https://img.shields.io/github/v/release/bradsjm/mail-smtp-mcp-rs?color=116466&style=flat)](https://github.com/bradsjm/mail-smtp-mcp-rs/releases/latest)
[![License](https://img.shields.io/github/license/bradsjm/mail-smtp-mcp-rs?color=116466&style=flat)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/bradsjm/mail-smtp-mcp-rs?color=116466&style=flat)](https://github.com/bradsjm/mail-smtp-mcp-rs/stargazers)

[Install](#install) · [Quick Start](#quick-start) · [Tools](#tools) · [Configuration](#configuration) · [Troubleshooting](#troubleshooting)

<img src="docs/mail-preview.svg" width="640" alt="Draft to team@example.com from the default account. Sending is off by default.">

</div>

## Install

With Node.js and npm, use this launch command on a [supported platform](#platforms).
[Configure an account](#quick-start) first. The server needs one at startup.

```bash
npx -y @bradsjm/mail-smtp-mcp-rs@latest
```

Your Model Context Protocol (MCP) client starts the server over standard input and output (stdio).
No HTTP listener is required.

## Quick Start

### 1. Connect Your Client

For clients that use `mcpServers`, add this entry to your local configuration.
Replace the example host, credentials, sender and recipient with your own values.
Use an app password or service credentials if your provider requires them.

```json
{
  "mcpServers": {
    "mail-smtp": {
      "command": "npx",
      "args": ["-y", "@bradsjm/mail-smtp-mcp-rs@latest"],
      "env": {
        "MAIL_SMTP_DEFAULT_HOST": "smtp.example.com",
        "MAIL_SMTP_DEFAULT_SECURE": "true",
        "MAIL_SMTP_DEFAULT_USER": "your-user",
        "MAIL_SMTP_DEFAULT_PASS": "your-app-password",
        "MAIL_SMTP_DEFAULT_FROM": "noreply@example.com",
        "MAIL_SMTP_ALLOWLIST_ADDRESSES": "team@example.com",
        "MAIL_SMTP_SEND_ENABLED": "false"
      }
    }
  }
}
```

> [!WARNING]
> This example uses implicit TLS on port 465. The default, `MAIL_SMTP_DEFAULT_SECURE=false`, uses plaintext SMTP
> on port 587 without STARTTLS. Do not use plaintext for credentials on an untrusted network.

### 2. Check the Account

Restart the server from your client. Call `smtp_list_accounts` with `{}`.
Look for `default` in `data.accounts` and check the host, port and sender.
This checks local configuration, not SMTP authentication.

### 3. Enable Sending

Check the recipient allowlist first. **If both allowlists are empty, any recipient is eligible.**
To allow live mail, set `MAIL_SMTP_SEND_ENABLED=true` (`"true"` in JSON) and restart the server.

Call `smtp_send_message` with an address on your allowlist. This sends a real email.

```json
{
  "to": "team@example.com",
  "subject": "Weekly update",
  "text_body": "The report is ready for review."
}
```

## Tools

| Tool | Use |
| --- | --- |
| `smtp_list_accounts` | List account IDs, hosts, ports, TLS settings and default senders. Filter by `account_id` if needed. |
| `smtp_send_message` | Send one message with optional `cc`, `bcc`, `reply_to`, `html_body` and attachments. |

- 📬 **Account selection:** Set `account_id` to choose a sender. It defaults to `default`.
- 🛡️ **Recipient policy:** Restrict delivery to exact addresses or domains across To, Cc and Bcc.
- ✉️ **Message validation:** The server checks email addresses and rejects line breaks in addresses and subjects.
- 📎 **Attachments:** The server checks filenames, strict Base64 encoding and supplied MIME types.
- 🔑 **Credentials:** Tool results omit passwords, and help diagnostics redact them.

See the [tool contract](docs/tool-contract.md) for input fields, validation rules and error codes.

<details>
<summary>Success Response Format</summary>

```json
{
  "summary": "Human-readable outcome",
  "data": {},
  "meta": {
    "now_utc": "2026-03-01T12:34:56Z",
    "duration_ms": 42
  }
}
```

</details>

## Configuration

### Multiple Accounts

Use a separate `MAIL_SMTP_<ACCOUNT>_` prefix for each account.
Each needs `HOST`, `USER` and `PASS`. Account IDs are case-insensitive and appear in lowercase.
Set `FROM` for a default sender or pass `from` with the message.

<details>
<summary>Example: Default and Work Accounts</summary>

```bash
# Default account
MAIL_SMTP_DEFAULT_HOST=smtp.gmail.com
MAIL_SMTP_DEFAULT_USER=user@gmail.com
MAIL_SMTP_DEFAULT_PASS=app-password
MAIL_SMTP_DEFAULT_SECURE=true

# Work account
MAIL_SMTP_WORK_HOST=smtp.example.com
MAIL_SMTP_WORK_USER=user@company.com
MAIL_SMTP_WORK_PASS=work-password
MAIL_SMTP_WORK_SECURE=true
MAIL_SMTP_WORK_PORT=465
```

</details>

### Recipient and Message Limits

Use comma-separated values for `MAIL_SMTP_ALLOWLIST_DOMAINS` and `MAIL_SMTP_ALLOWLIST_ADDRESSES`.
When either list has entries, each recipient must match an address or a domain.

<details>
<summary>Policy Defaults and Hard Limits</summary>

See [`.env.example`](.env.example) for the full environment file.
Set lower limits to restrict messages further. Higher settings cannot override the hard limits.

| Setting | Default | Hard limit |
| --- | ---: | ---: |
| `MAIL_SMTP_MAX_RECIPIENTS` | 10 | 50 |
| `MAIL_SMTP_MAX_ATTACHMENTS` | 5 | 10 |
| `MAIL_SMTP_MAX_ATTACHMENT_BYTES` (each) | 2,000,000 | 5,000,000 |
| `MAIL_SMTP_MAX_TEXT_CHARS` | 20,000 | 100,000 |
| `MAIL_SMTP_MAX_HTML_CHARS` | 50,000 | 200,000 |
| `MAIL_SMTP_MAX_MESSAGE_BYTES` | 2,500,000 | Policy only |

Subjects must contain 1 to 256 characters. The message size estimate includes MIME overhead and Base64 expansion.

```bash
MAIL_SMTP_SEND_ENABLED=false
MAIL_SMTP_ALLOWLIST_DOMAINS=
MAIL_SMTP_ALLOWLIST_ADDRESSES=
MAIL_SMTP_CONNECT_TIMEOUT_MS=10000
MAIL_SMTP_SOCKET_TIMEOUT_MS=20000
```

</details>

## Platforms

<details>
<summary>npm and Native Release Targets</summary>

- macOS: `aarch64-apple-darwin`, `x86_64-apple-darwin`
- Linux: `aarch64-unknown-linux-gnu`, `x86_64-unknown-linux-gnu`, `x86_64-unknown-linux-musl`
- Windows: `x86_64-pc-windows-msvc`

Linux ARM64 requires glibc. Linux x86_64 supports glibc and musl (including Alpine).
For Windows ARM64, build from source.

</details>

<details>
<summary>Global npm Install</summary>

```bash
npm install -g @bradsjm/mail-smtp-mcp-rs
mail-smtp-mcp-rs
```

</details>

<details>
<summary>Shell Installer for Linux and macOS</summary>

Download the latest release installer and inspect it before running it:

```bash
url=https://github.com/bradsjm/mail-smtp-mcp-rs/releases/latest/download/mail-smtp-mcp-rs-installer.sh
curl --proto '=https' --tlsv1.2 -LsSf -o mail-smtp-mcp-rs-installer.sh "$url"
```

After review, run `sh mail-smtp-mcp-rs-installer.sh`.

Alternatively, run the installer directly without inspection:

```bash
curl --proto '=https' --tlsv1.2 -LsSf \
  https://github.com/bradsjm/mail-smtp-mcp-rs/releases/latest/download/mail-smtp-mcp-rs-installer.sh | sh
```

</details>

<details>
<summary>Docker</summary>

Prepare a local `.env` file with the account and policy settings from the quick start.

Pull and run from GHCR:

```bash
docker pull ghcr.io/bradsjm/mail-smtp-mcp-rs:latest
docker run --rm -i --env-file .env ghcr.io/bradsjm/mail-smtp-mcp-rs:latest
```

Build locally:

```bash
docker build -t mail-smtp-mcp-rs .
docker run --rm -i --env-file .env mail-smtp-mcp-rs
```

</details>

<details>
<summary>Build from Source</summary>

With Rust and Cargo installed, run this from the repository root:

```bash
cargo install --path .
```

Default Unix binary path: `~/.cargo/bin/mail-smtp-mcp-rs`.

</details>

## Troubleshooting

| Symptom | What to Check |
| --- | --- |
| Startup fails | Confirm the server receives `HOST`, `USER` and `PASS` under the same account prefix. |
| Unknown account | Use an ID from `smtp_list_accounts`. If you omit the ID, configure a `default` account. |
| `SEND_DISABLED` | [Enable sending](#3-enable-sending) only when ready for live mail. |
| SMTP connection or send failure | Check host, port, TLS mode, credentials and network access. For timeouts, check `MAIL_SMTP_CONNECT_TIMEOUT_MS` and `MAIL_SMTP_SOCKET_TIMEOUT_MS`. |
| npm or npx cannot install the binary | Check the [release targets and alternatives](#platforms). |

## Development

The Rust server uses Tokio and `rmcp`. See [AGENTS.md](AGENTS.md) for contributor guidance.
Pull requests and manual CI runs check Rust, Docker images for `linux/amd64` and `linux/arm64`,
and both GreenMail integration scripts. Pull requests build the four Linux and Windows native
targets. Manual CI runs and releases build all six native targets, including both macOS targets.

```bash
cargo fmt -- --check
cargo clippy --all-targets -- -D warnings
cargo test
```

Run the GreenMail integration smoke scripts:

```bash
scripts/test-greenmail.sh
scripts/test-greenmail-mcp-inspector.sh
```

Run GreenMail integration tests directly (requires a running GreenMail endpoint):

```bash
cargo test --test smtp_greenmail -- --ignored --nocapture
```

### Releases

Use a Conventional Commit title for pull requests because squash merges use that title.
With release automation enabled, `fix:` and `fix(deps):` request a patch release,
`feat:` requests a minor release, and `feat!:` requests a major release.
Documentation and maintenance changes alone do not trigger a release.
Release Please updates `CHANGELOG.md` and the crate version in a release pull request,
which merges automatically after required checks pass.
The published GitHub release then triggers native downloads, the npm package, and Docker images.

## License

[MIT License](LICENSE)

[↑ Back to top](#mail-smtp-mcp-rs)
