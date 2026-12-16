# toolbox

Toolbox gives your coding agent paid tools by the call, over one MCP connection and one balance.
No subscription per vendor. Free tools are tried first, and every answer ends with a receipt.

**Public beta.** Sign up at https://tools.airshelf.ai/start to get a token.

The service is closed source. This repo holds its docs and its issue tracker.

## Connect

For Claude Code, copy the setup command from the [start page](https://tools.airshelf.ai/start).
Run it in your own terminal, then restart Claude Code.
For an existing Toolbox connection, see [setup and token help](https://tools.airshelf.ai/skill.md).

For Codex, open "For Codex and other MCP clients" on the [start page](https://tools.airshelf.ai/start). Copy the block to your personal `~/.codex/config.toml` and restart Codex.

For any other client that takes a remote HTTP MCP server, add the URL and the header:

```json
{
  "mcpServers": {
    "toolbox": {
      "url": "https://door.tools.airshelf.ai/mcp",
      "headers": { "Authorization": "Bearer <token>" }
    }
  }
}
```

Keep the token private. Never paste it into a chat or a file you share.

## Use it from a shell

The `toolbox` command runs the same tools on the same token and balance, one call per command.
Answers go to files and pipes, so an agent can run several at once and search the results.
It is one Python file with no dependencies. On the [start page](https://tools.airshelf.ai/start),
use **Copy shell setup** to install, save your token, and run a free quote check. Look for `found`.

For manual setup, replace `<token>` and run this block.

```sh
(mkdir -p ~/.local/bin && tmp=$(mktemp ~/.local/bin/.toolbox.XXXXXXXX) && trap 'rm -f "$tmp"' EXIT && curl -q -fsSL --proto-redir '=https' --max-time 60 https://tools.airshelf.ai/toolbox -o "$tmp" && python3 -I "$tmp" --install && { test ! -e "$tmp" || { echo "Toolbox download did not install. Try again." >&2; exit 1; }; }) &&
(umask 077 && mkdir -p ~/.config/toolbox && printf '%s\n' '<token>' > ~/.config/toolbox/token) &&
(unset TOOLBOX_TOKEN TOOLBOX_URL && ~/.local/bin/toolbox check https://example.com/ 'Example Domain' --json)
```

`TOOLBOX_TOKEN` in the environment works for subsequent client commands, too.
The install line upgrades an earlier standalone client. If it finds another Toolbox installation,
it leaves it in place.

```sh
toolbox search "27 inch 4k monitor price" > s1.txt 2> s1.receipt &
toolbox search "Dell U2723QE review" > s2.txt 2> s2.receipt &
wait
grep -h "^served_by" s1.receipt s2.receipt
toolbox read https://example.com/manual.pdf --max-chars 50000 > manual.txt
toolbox search "4k monitor" --json | jq -r .receipt.cost_usd
toolbox check https://example.com/ 'Example Domain' --json | jq -r .verdict
toolbox search --help
```

The answer goes to standard output alone. The receipt and notes go to standard error, and a failed
call in text mode prints nothing on standard output. `--json` always includes `answer`, `notes`,
`receipt`, `saved` and `error`. A completed quote check also includes `verdict`, `sha256`, and
the other top-level quote receipt fields shared with the installed CLI.
Exit code 0 means answered, 1 the tool failed, 2 a usage mistake, 3 no token or no door.

## What your agent gets

One connection gives your agent 26 tools.

| For | Tools |
|---|---|
| The web | `search`, `fetch` a page, `screenshot`, `browse` in a private browser session |
| Documents and media | `read` a PDF, scan or office file, `transcript` of a video, `look` at a picture or video |
| Checking | `check` a quote against a page, `ground` an answer against sources, `shield`, `moderate`, `redact` |
| Models | `ask` another model, `translate`, `speak`, `image`, `embed`, `rerank` |
| Places and code | `map` for places, routes and weather, `run` Python in a sandbox |
| Outside vendors | `market_find`, `market_inspect`, `market_call` |
| Your account | `tools` for today's prices, `balance` |

The market tools reach outside vendors' data by the call. Examples from the page today:

- **Finance:** stock quotes, company financials, SEC insider filings, market news.
- **SEO:** Google rankings for a keyword, what a site ranks for, backlink summaries.
- **Companies and contacts:** look up a company, find or verify a work email.
- **Web:** Google search, scrape a page.

What you send to a market tool goes to o11.ai and that vendor.

See the [full list of jobs](https://tools.airshelf.ai/#jobs) and the [market examples](https://tools.airshelf.ai/#market).
Prices, kept answers and context cost are answered in the [questions list](https://tools.airshelf.ai/#asked).

## A receipt

A free `search` call through the door ended with this line:

```
served_by: quick_search | tried: quick_search | ms: 971 | cost_usd: 0.000000
```

It names each tool tried, the one that served, the time and the cost.

## Your data

Clerk keeps your email. We keep a hash of your email and a hash of your token.
For each call we keep the tool, the time and the site's host name, never the full address or the query.
Read the [privacy and beta terms](https://tools.airshelf.ai/start#privacy-title).

## Remove it

Remove `toolbox` from your MCP client.
To end a token, sign in at https://tools.airshelf.ai/start and press "Replace my token". The old token stops working at once.

## Problems and credit

[Open an issue](https://github.com/airshelf/toolbox-mcp/issues) in this repo.
For more credit or to delete your account, write to evgeny@airshelf.ai.

## Licence

The text in this repo is MIT licensed.
