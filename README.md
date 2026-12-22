# @pipeworx/afm-substantial-holdings

The notifications a shareholder must file with the Dutch authority AFM once its
stake in a listed issuer reaches 3% of the issued capital — who notified what,
when, with the capital interest percentage and the voting rights percentage.
Live from the AFM register of substantial holdings and gross short positions
("Register substantiële deelnemingen en bruto shortposities").

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 5960+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `afm_substantial_holdings(issuer, holder?, since?, limit?, offset?)` — the notifications
  in the register for one issuer: notifying party, date of the notification
  obligation, capital interest % and voting rights % (each with the register's
  direct/indirect × real/potential split), the issuer's place and
  chamber-of-commerce number. Optional `holder` narrows to one notifying party.
- `afm_holder_notifications(holder, issuer?, since?, limit?, offset?)` — what one holder
  has notified across every issuer, with a per-issuer summary carrying the
  latest and largest notified percentages.

Every answer carries `found`, `count`, `notifications`, `as_of` (the register's
own "Datum laatste update"), `source`, `source_url` and `fetched_at`.
Percentages are numbers; an absent value is `null`, never `0`; dates are ISO
(`YYYY-MM-DD`).

**Distinct matches.** One search term can match several companies or several
holder entities ("BlackRock" is more than one). Both tools return
`matched_issuers: [{issuer, notifications}]` right after `query`, counted over
ALL hits (not only the returned page); `afm_holder_notifications` also returns
`matched_notifiers: [{notifier, notifications}]`. Check them before reading the
list as one company or one holder.

**Paging.** `limit` (default 50, max 200) and `offset` (default 0) page the
newest-first list. `count` is always the full match count; `next_offset` is the
offset of the next page, or `null` when nothing follows. Offset past the end
answers `returned: 0`, `next_offset: null`, and `found` stays true.

**as_of.** The register's own last-update date, read from the export footer and,
failing that, from its page. When it cannot be given, `as_of` is `null` and
`as_of_reason` says why: `register_page_unreadable` (the page did not answer, or
answered an error status) or `date_not_stated` (the page answered but states no
date). `as_of_reason` is absent whenever `as_of` is set.

A name the register does not know answers `found: false` with a `reason`
(`no_notifications_in_register`, or `no_matching_name` when the register
answered rows for the search term but none for the name asked) — never a 200
with an empty list and never an error. An upstream failure (HTTP error, an empty
body, a body that is not the register's export) is an error, not "no holdings".

Measured live on 2026-12-21: `afm_substantial_holdings({ issuer: "ASML Holding" })`
answers `count: 185` from a 2,347,476-byte export (7,427 lines), newest first —
2025-06-12 Capital Research and Management Company, 0.00% capital interest and
4.98% voting rights; 2025-03-19 Goldman Sachs Group Inc., The at 2.97% / 2.97%;
2025-03-12 the same holder at 3.00% / 3.00%.
`afm_holder_notifications({ holder: "Capital Research and Management" })` answers
`count: 340` across 17 issuers. An unknown name ("Qqqzzx Unknown Holdings")
answers a 509-byte export — the header line and the two footer lines, no rows —
and `found: false, reason: no_notifications_in_register`.

## Auth

Keyless. Each call reads the register live; nothing is stored by the pack. The
gateway caches an answer for one hour (`cacheTtl` 3600 in the pack manifest: the
register publishes notifications as they are filed, not intraday), so the
roughly 2.3 MB read for a large issuer such as ASML happens once an hour per
distinct query, not once per call. The search is filtered at the source by the
issuer or holder name, so a call never pulls the whole register.

## Data sources

- **AFM (Autoriteit Financiële Markten)**, Register substantiële deelnemingen en
  bruto shortposities — the notifications of substantial holdings and gross
  short positions in issuers listed on a Dutch (or EU/EER) regulated market.

## What the next person would otherwise rediscover

**The export is Windows-1252, not UTF-8 — this is the bug the first build
shipped with.** The register answers its notifications export with NO
Content-Type at all, and the bytes are Windows-1252: the `ë` of "Rechtstreeks
reëel" and "Middellijk reëel" is byte 0xEB, and a strict UTF-8 decode of the body
fails. `Response.text()` decoded it as UTF-8 anyway, so those two header cells
came back with U+FFFD, the two columns were never found, and **every** call threw
"the export is not the register layout — 23 column(s), missing Rechtstreeks
reëel, Middellijk reëel". The pack now reads the body as bytes and decodes
Windows-1252 unless the body is valid UTF-8 (`decodeExportBody`), and a unit
test re-mangles the fixture the old way so the failure cannot come back
silently. The decode was also run inside the Workers runtime (workerd, via
`wrangler dev --local`, compatibility date 2026-07-01): the Windows-1252 bytes
were rejected by a strict UTF-8 decoder, `decodeExportBody` recovered
"Rechtstreeks reëel", and a full `afm_substantial_holdings` call through the
pack's own code returned the ASML notification, not only in node.

**No ISIN, no LEI.** The register identifies an issuer by name, place and
chamber-of-commerce number only: none of the export's 23 columns is an ISIN and
there is nothing in the register to join an ISIN to. So a lookup by ISIN is not
possible, and passing one answers `found: false` with reason
`isin_not_in_register` and says to call with the company name.
`voting_rights_pct` and `capital_interest_pct` are the AFM's "Totale deelneming"
for Stemrecht and Kapitaalbelang; a holder can notify voting rights with 0.00%
capital interest (ASML's 2025-06-12 notification is exactly that: 4.98% voting
rights, 0.00% capital interest — 0 is the register's own value there, not a
missing one).

**It is a notification, not a position file.** Only notifications at 3% or more
of the issued capital are public, and again at each threshold (3, 5, 10, 15, 20,
25, 30, 40, 50, 60, 75, 95%). A stake below the threshold is never in it, so an
empty answer means nothing was notified — not that a party holds nothing. The
date shown is the date of the notification obligation, not the date the stake
changed.

**The register's search is `KeyWords`, and it is not a filter you can assume.**
The AFM matches the term against the issuing company AND the notifying party,
so either query key is a good term and the other side is filtered here. A term
it does not recognise is not an error: the export then answers the WHOLE
register, which measured 115,217,975 bytes on 2026-12-21 (23,520 notifications),
whereas an issuer-sized term answers a few megabytes (ASML: 2,347,476 bytes) and
an unknown term 509 bytes. Every read is capped at 24 MB for that reason, and
over the cap the tool raises an explicit error naming the size and asking for a
more specific name rather than reading the file. `DateFrom` / `DateTill` take
`dd-MM-yyyy` (an ISO date answers HTTP 500).

**One notification spans several rows.** The export is one row per (share class ×
sub-holding × metric): the capital interest and the voting rights are separate
rows told apart by a metric column, percentages are Dutch-formatted ("4,41 %"),
and the same percentages repeat on one row per subsidiary. The sub-holding
column also carries an HTML break — `Middellijk<BR>(Capital Group International
Inc.)` — which the parser turns into a space. Every export ends in two footer
lines, `"Disclaimer CSV"` and `"Datum laatste update 21 Dec 2026"`; the second is
`as_of`, and its abbreviated month is why the date parser accepts `Dec` as well
as `december`. The parser groups rows into one notification per date × issuer ×
notifier and reads columns by header name, so an inserted column cannot shift the
percentages.

**The register is not always current.** On 2026-12-21 its page carried an AFM
notice that the AFM Loket was unavailable and the registers over shareholdings
and short positions were not being updated; `as_of` is the register's own last
update date, not today. AFM's site-wide register search also answers 500 in that
state — the register's own page and its export kept answering.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "afm-substantial-holdings": {
      "url": "https://gateway.pipeworx.io/afm-substantial-holdings/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/afm-substantial-holdings/mcp` returns the tools in the table
above **plus five Pipeworx tools**: `ask_pipeworx`, `discover_tools`, `ask_pipeworx_grounded`, `company_register_search` and `company_facts`.
`ask_pipeworx` answers a question this pack does not cover by routing across the
whole catalog, without adding a second MCP server.

Add an option to the same URL:

- `https://gateway.pipeworx.io/afm-substantial-holdings/mcp?meta=1` lists this pack's tools plus **up to 49 shared Pipeworx tools** (49 when this README was
generated; a connection without an account lists fewer, and its own `tools/list` is the
exact answer on any given day).
- `https://gateway.pipeworx.io/afm-substantial-holdings/mcp?meta=0` lists this pack's tools alone.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 5960+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one (it is not listed on a `?meta=0` connection).

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/afm_substantial_holdings \
  -H 'Content-Type: application/json' \
  -d '{"issuer":"ASML Holding","limit":10,"offset":10}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/afm_substantial_holdings`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-afm-substantial-holdings` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/afm-substantial-holdings/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "afm-substantial-holdings": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-afm-substantial-holdings"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about Afm Substantial Holdings data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
