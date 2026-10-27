# Proxy Types

| Value | Type |
|--:|:--|
| `0` | All providers in `config.json` |
| `1` | HTTP |
| `4` | SOCKS4 |
| `5` | SOCKS5 |
| `6` | Random |

## Layer 4 support

| Method | HTTP | SOCKS4 | SOCKS5 |
|:--|:--:|:--:|:--:|
| `TCP` | yes | yes | yes |
| `CPS` | yes | yes | yes |
| `CONNECTION` | yes | yes | yes |
| `MINECRAFT` | yes | yes | yes |
| `MCBOT` | yes | yes | yes |
| `UDP`, `SYN`, `ICMP`, `OVH-UDP` | no | no | no |
| `VSE`, `TS3`, `MCPE`, `FIVEM`, `FIVEM-TOKEN` | no | no | no |
| `MEM`, `NTP`, `DNS`, `ARD`, `CLDAP`, `CHAR`, `RDP` | no | no | no |

Amplification methods need raw sockets and a reflector list; proxies are not used.

## Layer 7 support

All Layer 7 methods accept HTTP, SOCKS4, and SOCKS5 proxies.

```bash
python3 start.py GET https://example.com 5 100 socks5.txt 10 60
```

## Choosing a type

- Use `1` for HTTP-only targets and HTTP proxies.
- Use `5` for mixed traffic and most modern proxy lists.
- Use `4` only when the list is SOCKS4.
- Use `6` when you have a mixed list and want one type per run.
- Use `0` when you want every provider in `config.json` considered.
