---
name: taildrop-me
description: Check which devices are online for Taildrop and send files when the user says “Taildrop me” or asks to send files via Tailscale. Default to the sole online mobile recipient.
---

# Taildrop Me

1. Run `tailscale file cp --targets` to list eligible recipients and `tailscale status --json` to see which peers are online and what OS they run. If `tailscale` is missing from `PATH` on macOS, try `/Applications/Tailscale.app/Contents/MacOS/Tailscale`.
2. Match each target’s first column to a peer’s `TailscaleIPs`. For automatic selection, count only targets with no `offline` or `unknown-status` marker whose peer has `Online: true` and an `OS` of `ios` (including iPadOS) or `android`. `Active` tracks recent traffic, so an idle device can still be online.
3. If the user asks to send files and names a recipient, use the matching Taildrop target. Otherwise, send to the sole online mobile target automatically. If several qualify, ask which one to use. If none qualify, say so and ask whether to use a specific listed target. For a status-only request, report the devices and their status.
4. Send the requested files with `tailscale file cp "$file" "$target:"`, using quoted absolute file paths and the selected target’s Tailscale IP. For IPv6, use `[address]:`. Put all requested paths before the target. Report the device and the transfer result.
