# Changelog

What each release changed for you, newest first. Each line is a commit's summary, linked to its full description and diff.

## 1.0.4 - 2027-01-02

### Fixes

- `database-files`: say that whatever you publish that builds on an Open database's data, such as your own database with it merged in, keeps its license and says what you changed ([`d58a05c`](https://github.com/internetdata/hermes-plugin/commit/d58a05c8fb52c496397a5f6f01b727f15be78f85))

## 1.0.3 - 2026-12-31

### Fixes

- Skills: call a count of privacy relays partial only where flagged addresses were left out of the answer ([`8059a31`](https://github.com/internetdata/hermes-plugin/commit/8059a31bd842bb271d4eb946b9b3eb5d1d370070))
- Skills: count relays from the rows of the first call, since asking again can count against your quota again ([`8059a31`](https://github.com/internetdata/hermes-plugin/commit/8059a31bd842bb271d4eb946b9b3eb5d1d370070))
- Skills: say where to read whether a DNS server looks names up for anybody ([`8059a31`](https://github.com/internetdata/hermes-plugin/commit/8059a31bd842bb271d4eb946b9b3eb5d1d370070))

## 1.0.2 - 2026-12-31

### Fixes

- `database-files`: say what the Open databases' license asks, which is only of people who share the data itself or publish a changed copy of it ([`87107bb`](https://github.com/internetdata/hermes-plugin/commit/87107bbff8cf70bec06eecce23f82a52fd7012c9))
- Skills: call a server that answers DNS a DNS server, and an open one only where it looks names up for anybody ([`87107bb`](https://github.com/internetdata/hermes-plugin/commit/87107bbff8cf70bec06eecce23f82a52fd7012c9))
- Skills: say that a privacy relay can be a company's web gateway, and that a count of relays is partial where the list was cut short ([`87107bb`](https://github.com/internetdata/hermes-plugin/commit/87107bbff8cf70bec06eecce23f82a52fd7012c9))
- Skills: ask for every row on the first call, since asking again can count against your quota again ([`87107bb`](https://github.com/internetdata/hermes-plugin/commit/87107bbff8cf70bec06eecce23f82a52fd7012c9))

## 1.0.1 - 2026-12-30

### Fixes

- Skills: say how many addresses of a hosting or proxy count are privacy relays, whose people only have a privacy setting on ([`a1a4fb8`](https://github.com/internetdata/hermes-plugin/commit/a1a4fb86c09ea49287a283533c87f64188be9fe7))
- Skills: say that lookups past the quota are billed without end where your organization has no hard limit ([`a1a4fb8`](https://github.com/internetdata/hermes-plugin/commit/a1a4fb86c09ea49287a283533c87f64188be9fe7))
- `database-files`: say how to have each new build of a database sent to your own storage or a webhook ([`a1a4fb8`](https://github.com/internetdata/hermes-plugin/commit/a1a4fb86c09ea49287a283533c87f64188be9fe7))

## 1.0.0 - 2026-12-29

The first release: InternetData's hosted MCP server and five skills, for Hermes Agent 1.0.0 and newer.
