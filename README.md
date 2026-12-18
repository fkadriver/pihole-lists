# pihole-lists

Personal allow and block lists for my Pi-holes, layered on top of the Hagezi
lists. Configured in `modules/pihole.nix` of
[fkadriver/nixos](https://github.com/fkadriver/nixos).

| File | Pi-hole list type | Raw URL |
|---|---|---|
| `allow.txt` | allow | https://raw.githubusercontent.com/fkadriver/pihole-lists/main/allow.txt |
| `block.txt` | block | https://raw.githubusercontent.com/fkadriver/pihole-lists/main/block.txt |

After pushing a change, Pi-hole picks it up at its next gravity update (weekly
by default). To apply it now, run `pihole -g` on each Pi-hole, or use
"Update Gravity" in the web UI.

## Per-host exports (written by the Pi-holes)

`pihole01/` and `vm02/` are written by each Pi-hole's `pihole-lists-sync`
service (`modules/pihole-lists-sync.nix` in fkadriver/nixos). Whenever a
domain is added, removed or toggled in the web UI or the Pi-hole Remote app,
that host exports its domain entries here and pushes, so don't edit these
files by hand. Edit `allow.txt` / `block.txt` at the top level instead.

| File | Contents | Subscribed as a list? |
|---|---|---|
| `<host>/allow.txt` | exact allow entries | yes, by both Pi-holes |
| `<host>/block.txt` | exact deny entries | yes, by both Pi-holes |
| `<host>/allow-regex.txt` | regex allow entries | no (Pi-hole lists can't hold regexes); record only |
| `<host>/block-regex.txt` | regex deny entries | no; record only |

Because both Pi-holes subscribe to both hosts' exports, an exact domain added
on one reaches the other at its next gravity update.
