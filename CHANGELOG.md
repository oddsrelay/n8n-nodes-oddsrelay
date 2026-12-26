# Changelog

## 0.2.2 (2026-12-26)

- The node says how to pay for less. The **Markets** filter says that the Standard, Dutching and Raw boards charge for
  every market when it is left out, and **Event, Get Odds** says how to read one event in fewer markets.
- The error for a call priced above Max Tokens names the markets first.

## 0.2.1 (2026-12-25)

- The node is found in n8n's nodes panel by what it reads: "betting", "bookmaker", "sportsbook", "football", "horse
  racing" and more. Before, only its own name found it.
- **Board, Get Raw**: an **Event IDs** filter with no ID in it, such as an expression that found nothing, stops with an
  error. It read every event, at the whole board's price.
- The description and the README say in plain words what the API serves.

## 0.2.0 (2026-11-18)

- Regions: the API now serves raw odds for more regions than the UK & Ireland. The bookmaker, exchange and sport
  pickers follow the operation's **Region** option (they listed `uk` whatever the region was). Board, Get Raw takes
  a comma list of international codes such as `us,global` and its pickers then merge those regions' lists.
  Bookmaker, Get Many takes a Region.
- Region help says what the API does: empty means `uk`, Get Matched is served for `uk` only, and `uk` is asked on
  its own.
- The node's description, the README and the listing texts no longer say "pre-match" or UK only. No in-play option
  yet.

## 0.1.0 (2026-10-14)

First version, written against the OddsRelay API's OpenAPI document `2026-07-08`.

- One node, OddsRelay, with six resources: Board (Get Matched, Get Raw), Event (Get Many, Get Odds), Sport
  (Get Many), Bookmaker (Get Many), Coverage (Get) and Account (Get Usage).
- An OddsRelay API credential: the key in a password field, sent only as a Bearer header, tested against
  `/v2/usage`, which costs no tokens.
- Token Spend on the three operations that spend tokens: Check Price First (the default) asks the API for the
  price and refuses a call above Max Tokens; Price Only returns the price and spends nothing; No Check skips it.
- Return All and Limit on every list. Cursor paging for the raw board, events and sports. The raw board asks
  for no more rows than it returns.
- Bookmaker and exchange pickers loaded from the API, and a searchable sport list.
- Usable as an AI Agent tool.
- Errors that say what to change for 400, 401, 402, 403 and 429; a 429 waits for Retry-After and tries again,
  up to three tries in all.
- `Accept-Encoding: gzip` on every request.
