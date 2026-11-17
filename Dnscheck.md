# dnscheck

Whether a host is blocked, and by whom.

```bash
istar-gamescripts dnscheck some.host.com other.host.com
istar-gamescripts dnscheck --from-prefix 1234560 --match "launcher|cdn"
istar-gamescripts dnscheck --from-log ~/steam-1234560.log --match "launcher|cdn"
```

Each host is asked of four resolvers: **yours** (the system's, or the address in `ISTAR_GAMESCRIPTS_DNS` - a Pi-hole
or AdGuard Home, say), DNS4EU's protective one, DNS4EU's unfiltered one and Cloudflare. The verdict names who blocks it.

A local blocker marks as blocked only what its own lists block. A filtering upstream such as DNS4EU's protective
resolver answers a domain it filters with a block page address (51.15.69.11, TTL 1) - a normal-looking answer that the
local resolver passes on as processed. `dnscheck` compares it with the unfiltered answers and names the difference. A
domain that an upstream wrongly filters can be sent to another upstream by the local resolver, e.g. in AdGuard Home
(*Settings → DNS settings → Upstream DNS servers*):

```
[/example.com/]86.54.11.100
```

Queries run one at a time on purpose: a local resolver may rate-limit a client, and parallel bursts come back as
timeouts that look like blocks.
