# Compatibility

What each operator release was verified with, and the order the four repositories ship in. The
operator is what installs the set: `values.yaml` pins the MCP server (`mcpServer.tag`), the bots
(`bots.fabricTag`, `bots.azaleaTag`) and the asset fetcher (`bots.assetFetcherImage`), and
`make verify` ran the join loop against exactly these. A row is added when a release moves any
of them.

Two rows say "not recorded". Four releases shipped between 0.22.0 and 0.25.0 without the table being
written to -- 0.23.0, 0.23.1, 0.23.2 and 0.24.0 -- and of those only the first two moved a pin, so
by the rule above only the first two get a row: 0.23.2 and 0.24.0 install what 0.23.1 does. What
they pinned has been read back out of their tags, which are the record, so the versions are as
reliable as any other row's. The order they shipped in is the part that only lived in whoever was
doing it, and a guess here would read exactly like the rows that are not guesses. Note the asset
fetcher sitting at 0.73.1 across both while bot-fabric moved: the comment beside it in `values.yaml`
says the two move together, and for those releases they did not.

The catalogue is the tool schema the bots were generated from; a bot built from another one has
its mismatched tools disabled at handshake rather than the link refused. Minecraft is the version
each bot image is built for, carried in its tag as `-mc<version>`; since 26.3 fabric and azalea no
longer share one.

| operator | mcp-server | catalogue | bot-fabric | bot-azalea | mc-assets | Minecraft | release order |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0.29.0 | 0.81.0 | 5.13.0 | 0.85.0 | 0.28.0 | 0.85.0 | fabric 26.4.1, azalea 26.1.2 | bot-fabric, then mcp-server, then the operator: a fabric bot without a version needs 0.81.0 to be asked for 26.4.1 |
| 0.28.2 | 0.80.1 | 5.13.0 | 0.84.0 | 0.28.0 | 0.84.0 | fabric 26.4, azalea 26.1.2 | the bots and mcp-server, then the operator: a fabric bot without a version needs 0.80.1 to be asked for 26.4 |
| 0.26.1 | 0.75.0 | 5.11.0 | 0.79.0 | 0.28.0 | 0.79.0 | fabric 26.3, azalea 26.1.2 | the bots and mcp-server, then the operator: a fabric bot without a version needs 0.75.0 to be asked for 26.3 |
| 0.25.0 | 0.74.0 | 5.11.0 | 0.78.0 | 0.28.0 | 0.78.0 | 26.1.2 | bot-fabric first: render.distance under 5 needs its clamp |
| 0.23.1 | 0.71.6 | 5.10.0 | 0.76.0 | 0.27.0 | 0.73.1 | 26.1.2 | not recorded; read back off the tag |
| 0.23.0 | 0.71.4 | 5.10.0 | 0.76.0 | 0.27.0 | 0.73.1 | 26.1.2 | not recorded; read back off the tag |
| 0.22.0 | 0.71.2 | 5.10.0 | 0.75.0 | 0.26.0 | 0.75.0 | 26.1.2 | mcp-server, then the operator; the bots are unchanged |
| 0.21.0 | 0.71.1 | 5.10.0 | 0.75.0 | 0.26.0 | 0.75.0 | 26.1.2 | mcp-server, then the bots, then the operator |
| 0.20.0 | 0.68.0 | 5.6.0 | 0.74.0 | 0.26.0 | 0.74.0 | 26.1.2 | mcp-server, then the bots, then the operator |
| 0.19.0 | 0.67.0 | 5.5.0 | 0.73.1 | 0.25.1 | 0.73.1 | 26.1.2 | mcp-server, then the operator; the bots are unchanged |
| 0.18.1 | 0.66.0 | 5.5.0 | 0.73.1 | 0.25.1 | 0.73.1 | 26.1.2 | the bots, then the operator; mcp-server is unchanged |
| 0.18.0 | 0.66.0 | 5.5.0 | 0.73.0 | 0.25.0 | 0.73.0 | 26.1.2 | mcp-server, then the bots, then the operator |
| 0.17.5 | 0.65.9 | 5.4.0 | 0.72.0 | 0.24.0 | 0.72.0 | 26.1.2 | the bots, then mcp-server, then the operator |
| 0.17.4 | 0.65.7 | 5.4.0 | 0.72.0 | 0.24.0 | 0.72.0 | 26.1.2 | the bots, then mcp-server, then the operator |
| 0.17.3 | 0.65.6 | 5.4.0 | 0.72.0 | 0.24.0 | 0.72.0 | 26.1.2 | the bots, then mcp-server, then the operator |
| 0.17.2 | 0.65.2 | 5.4.0 | 0.72.0 | 0.24.0 | 0.72.0 | 26.1.2 | the bots, then mcp-server, then the operator |
| 0.17.1 | 0.65.1 | 5.4.0 | 0.72.0 | 0.24.0 | 0.72.0 | 26.1.2 | the bots, then mcp-server, then the operator |
| 0.17.0 | 0.65.0 | 5.4.0 | 0.72.0 | 0.24.0 | 0.72.0 | 26.1.2 | the bots, then mcp-server, then the operator |
| 0.16.1 | 0.64.1 | 5.3.0 | 0.71.0 | 0.23.0 | 0.71.0 | 26.1.2 | mcp-server, then the operator; the bots are unchanged |
| 0.16.0 | 0.64.0 | 5.3.0 | 0.71.0 | 0.23.0 | 0.71.0 | 26.1.2 | mcp-server, then the operator; the bots are unchanged |
| 0.15.0 | 0.63.0 | 5.2.0 | 0.71.0 | 0.23.0 | 0.71.0 | 26.1.2 | mcp-server, then the bots, then the operator |
| 0.14.0 | 0.62.0 | 5.1.0 | 0.70.0 | 0.22.0 | 0.70.0 | 26.1.2 | the bots, then mcp-server, then the operator |

## Why that order

A change that touches the wire between the three lands tolerant on both sides before the operator
turns it on: the MCP server ignores what it was not configured for, a bot sends only what it was
given, and only an operator release puts the two together. The link token is the example: a server
with no `BOT_LINK_TOKEN` ignores the field, a bot with none set sends none, and the operator hands
the token to both. At every step the pair already deployed keeps working, so a rollback is one
release backwards rather than three. The operator is always last, since its chart pins the other
three; between the server and the bots the order is whichever the release's CI gate needs. The
0.14.0 row went bots first: the server's end-to-end suite now runs with a link token and pulls the
bots' `latest` images, so the bots that present one had to be published before the server could
be.

Installing a row is `helm install --version <operator>` and nothing else: the MCP server and bot
tags in the row are the chart's defaults. Overriding `mcpServer.tag` or a profile's tags to
versions from another row is running a set nobody verified.
