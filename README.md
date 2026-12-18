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
