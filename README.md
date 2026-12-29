# [<img src="https://s3.internetdata.io/internetdata-public/brand/mark.svg" alt="InternetData" height="28"/>](https://internetdata.io/?utm_source=readme&utm_medium=referral&utm_campaign=hermes-plugin) InternetData Plugin for Hermes Agent

[![version](https://img.shields.io/github/package-json/v/internetdata/hermes-plugin?filename=plugin.json)](CHANGELOG.md)
[![license](https://img.shields.io/github/license/internetdata/hermes-plugin)](LICENSE)

The official [InternetData](https://internetdata.io/?utm_source=readme&utm_medium=referral&utm_campaign=hermes-plugin) plugin for [Hermes Agent](https://hermes-agent.nousresearch.com).

Ask Hermes who is behind an IP address, a domain or an AS, one at a time or a whole list. It can tell you where an address is, whose network it's on, whether it's a VPN, a proxy, Tor or a hosting provider, which DNS records a domain has, and what an AS announces.

## Getting Started

Install the plugin in Hermes 1.0.0 or newer, then sign in:

```console
hermes plugins install internetdata/hermes-plugin --enable
hermes mcp login internetdata
```

`login` prints a link to InternetData, where you sign in and choose which API key Hermes uses. A new account takes a minute there and no card. The key itself stays with us: our MCP server uses it on your behalf, and Hermes never sees it. Start a new session once you're back, and the tools are there.

On a server with no browser, open the link on your own computer. The page that opens once you approve won't load, since it belongs to the server, so copy its address and paste it into the waiting command.

### With a key instead

A container or a scheduled job has nobody to sign in. Give Hermes a [key from the console](https://app.internetdata.io/api/keys?utm_source=readme&utm_medium=referral&utm_campaign=hermes-plugin) there:

```console
hermes config set INTERNETDATA_API_KEY <your key>
hermes config set mcp_servers.internetdata.url https://mcp.internetdata.io/mcp
hermes config set mcp_servers.internetdata.headers.Authorization 'Bearer ${INTERNETDATA_API_KEY}'
```

The single quotes matter, since your shell would otherwise put an empty key there. On Windows, run these in PowerShell.

A free key answers where an address is, its network and reverse DNS name, and whether it's Tor, a privacy relay or anycast. A [paid plan](https://internetdata.io/pricing?utm_source=readme&utm_medium=referral&utm_campaign=hermes-plugin), at the volume you need, answers more. Hermes is told to say what your key left out, so a missing check never passes for a "no".

## Try it

- "Whose address is 8.8.8.8, and where is it?"
- "Sort the addresses in access.log by country and network."
- "Can example.com receive mail, and is it a disposable email domain?"
- "Who runs AS15169, and which prefixes does it announce?"
- "Which InternetData databases do we hold?"

## What's in it

- The InternetData MCP server at `https://mcp.internetdata.io/mcp`, with fourteen tools that only read: `lookup_ip`, `lookup_ips`, `lookup_asn`, `lookup_asns`, `lookup_domain`, `lookup_domains`, `lookup_provider`, `check_file`, `list_rows` and `my_entitlement` for lookups, and `list_databases`, `database_metadata`, `database_checksum` and `list_downloads` for the databases.
- Five skills that say how to use them well:
  - `check-ips` looks up one address or a list.
  - `review-traffic` screens an export or a log for anonymized traffic, keeping each answer next to its record.
  - `investigate-domain-or-as` looks into a domain's DNS, ranges and disposable flag, or an AS's operator and prefixes.
  - `database-files` answers which databases you hold, how big they are, whether your copy is intact and why a download failed.
  - `analyze-database` explains a database's columns and sample rows, and analyzes a downloaded copy.

## What it sends

This package is settings and Markdown. It runs no code of its own, has no telemetry and does nothing in the background. In use:

| Where | What goes there |
|---|---|
| `https://mcp.internetdata.io/mcp` | The addresses, domains, AS numbers, VPN service names and database IDs you ask about, and the user agent beside an address in what you share. Each request is logged against your key, as any API call is. |
| The same server, when Hermes calls `check_file` | The whole file, with whatever else is in it. We delete it once it's read, and the checked copy within two days. |
| `https://internetdata.io` | The sign-in, which Hermes makes, stores and renews. |
| The model you run Hermes on | The answers, and any file you ask Hermes to read. Leave out the columns it doesn't need. |

On your own machine, Hermes reads the files you name. To count things in a whole database, the `analyze-database` skill has it download the file with our `internetdata` command-line tool, where you've installed that and signed in to it. Those are terminal commands, so Hermes asks for your approval as it does for any other.

To take the access away, run `hermes mcp logout internetdata` and disconnect Hermes Agent under [Connected applications](https://app.internetdata.io/settings/account/sessions?utm_source=readme&utm_medium=referral&utm_campaign=hermes-plugin). With a key, run `hermes mcp remove internetdata` and revoke the key in the console. Our privacy policy is at [internetdata.io/privacy](https://internetdata.io/privacy?utm_source=readme&utm_medium=referral&utm_campaign=hermes-plugin), and questions go to support@internetdata.io.

## Other Libraries

There are official InternetData client libraries available for many languages including PHP, Python, Go, Java, and Ruby. See our GitHub at https://github.com/internetdata for more.

## About InternetData

Geolocation, anonymity, ownership, network, service and domain data for any IP address, AS or domain, by API or as databases you download.

[<picture><source media="(prefers-color-scheme: dark)" srcset="https://s3.internetdata.io/internetdata-public/brand/logo-dark.svg"><img src="https://s3.internetdata.io/internetdata-public/brand/logo.svg" alt="InternetData" height="40"/></picture>](https://internetdata.io/?utm_source=readme&utm_medium=referral&utm_campaign=hermes-plugin)

## License

This project is licensed under the [MIT License](LICENSE).
