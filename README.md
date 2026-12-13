# pbr2shunt - migrate a pbr configuration to shunt

`pbr2shunt.sh` reads an existing `pbr` configuration and writes an equivalent `shunt` configuration. It is a one-shot helper for moving over, not part of the shunt package. pbr's config and a running shunt are never touched: the result goes to stdout or to a file of your choice, and everything that could not be carried over is reported on stderr.

The result needs shunt 0.2.0 or later: device selectors (`src_dev`) and policies that select by port alone do not exist in earlier versions. A policy migrated from `src_port` needs shunt 0.5.0 for `sport`.

## Usage

```sh
pbr2shunt.sh [-c <confdir>] [-o <file>]
```

| Option | Description |
| :--- | :--- |
| `-c` | UCI config directory to read `pbr` from, default `/etc/config` |
| `-o` | write the shunt config to `<file>` instead of stdout |

Typical run on the router:

```sh
sh pbr2shunt.sh -o /tmp/shunt.new
# read the report, review /tmp/shunt.new, then
cp /etc/config/shunt /etc/config/shunt.bak
cp /tmp/shunt.new /etc/config/shunt
service shunt restart
```

Exit codes: `0` everything migrated, `1` fatal error, `2` done, but sections or options were skipped - see the report.

The script needs `/lib/functions.sh` and `/sbin/uci`, so it runs on OpenWrt (busybox ash). Plain dash does not work, OpenWrt's `functions.sh` relies on `export -n`.

## What is migrated

| pbr | shunt |
| :--- | :--- |
| `config.lan_device` | `global.snoop_device` |
| `config.strict_enforcement '1'` (default) | `fallback 'block'` on every routing policy, otherwise `fallback 'main'` |
| policy `name` | section name, reduced to `[A-Za-z0-9_]{1,24}` and made unique (`_2`, ...) |
| policy `enabled` | `enabled '0'` where pbr had it disabled |
| `interface 'ignore'` | `action 'bypass'` |
| `interface '<name>'` (default `wan`) | `interface '<name>'` |
| `src_addr` addresses / CIDRs | `list src` |
| `src_addr` MAC addresses | `list src_mac`, dash notation rewritten to colons |
| `src_addr` devices (`@br-guest`) | `list src_dev`; for a policy with domains the device is added to `snoop_device` as well, so shunt observes its clients' DNS answers |
| `dest_addr` addresses / CIDRs | `list dst` |
| `dest_addr` domains | `list domain` - with `resolver_set 'dnsmasq.nftset'` as `name` plus `*.name`, because dnsmasq includes subdomains; with `none` as `name` only, matching pbr's one-shot resolve |
| `dest_port` | `list dport`, also on its own - a policy with nothing but ports selects that traffic from every client |
| `src_port` | `list sport`, with a note: shunt decides on a connection's first packet, so this selects connections opened from that port; the replies of a server behind a port forward need `inbound` on the uplink's policy instead (shunt 0.5.0) |
| `proto` `tcp` / `udp` | `list proto`; `auto` / `all` are dropped |

Policy order is kept. Both pbr and shunt stop at the first matching policy, so precedence carries over unchanged. `keep_local` stays at its default: pbr already consults `main` with `suppress_prefixlength` ahead of its policy rules.

## What is not migrated

A policy containing any of the following is skipped as a whole, with the reason in the report - dropping just the offending part would silently widen or change what the policy matches:

* negation (`!...`) - shunt has none; express the exception as a `bypass` policy above it
* `proto` other than tcp / udp (`icmp`, ...)
* hostnames in `src_addr` - use the client's address or `src_mac`
* physical devices (`@dev`) in `dest_addr` - shunt has no output interface selector
* URLs in `src_addr` or `dest_addr` - fetch the list outside shunt and use `dst_file` or `domain_file`
* `interface 'tor'` and `xray_*` - for xray, write a `tproxy` policy by hand
* `interface 'mwan4_strategy_<name>'` (pbr 1.2.4) - mwan4 balances or fails over there; for failover, rebuild it as an ordered `list interface` with `track_ip` (shunt 0.4.0), load balancing has no shunt equivalent
* policies without any source or destination selector - pbr rejects them
* `chain 'forward'` or `chain 'output'` - shunt has no chain selector, the policy would match forwarded and router traffic alike
* entries shunt would reject itself: malformed addresses, ports outside 1-65535, ranges that run backwards

Also reported, globally: enabled `dns_policy` and `include` sections, files in `/etc/pbr.d` (pbr 1.2.4 runs them without an `include` section), `icmp_interface`, and non-zero `<iface>_dscp` options. None of them has a shunt equivalent.

## Notes

* shunt routes IPv4 and IPv6 alike. If pbr had `ipv6_enabled '0'`, policies selecting by `src_mac`, `src_dev` or domain now steer IPv6 traffic as well - check that their interface carries IPv6, otherwise that traffic is lost in the tunnel.
* pbr's default `prerouting` chain never touched the router's own traffic. shunt applies address and domain policies in `output` too, so a policy without a client selector now also covers traffic the router itself generates.
* Disabled pbr policies are migrated with `enabled '0'` and marked `(disabled)` in the report.
* With mwan4 configured, pbr 1.2.4 steers policies through mwan4's marks, and mwan4 tracks the interfaces. shunt does not use mwan4, so the report reminds you to set `track_ip` (shunt 0.3.0) if the policy interfaces should keep a health check.
* pbr and shunt can run side by side during the move - their marks, rule priorities and tables do not overlap, and where both match pbr wins. Retire pbr once everything is verified, e.g. with `shunt check`.

## License

Copyright (c) 2026 Dirk Brenken <dev@brenken.org>

pbr2shunt is free software, licensed under the GNU General Public License v3.0 or later (`GPL-3.0-or-later`). See [LICENSE](LICENSE) for the full text.
