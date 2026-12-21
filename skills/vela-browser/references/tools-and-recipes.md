# Vela Browser Tool Reference & Recipes

## Available Tools

| Tool | Purpose | Key Inputs |
| --- | --- | --- |
| `vela_browser_open` | Open or focus a persistent browser space and optionally navigate | `space`, `url`, `show` |
| `vela_browser_snapshot` | Capture compact interactive ARIA/DOM tree with `@eN` refs | `space`, `delta`, `interactiveOnly`, `maxNodes` |
| `vela_browser_batch` | Run multiple sequential steps in one round-trip | `space`, `steps[]` (`goto`, `click`, `fill`, `press`, `wait`, `scroll`, `extract`, `snapshot`) |
| `vela_browser_screenshot` | Capture visible viewport PNG when visual verification is required | `space`, `fullPage` |
| `vela_browser_spaces` | List currently active browser spaces and URLs | *(none)* |
| `vela_browser_close` | Close a task space and release window memory | `space` |
| `vela_browser_chat_reply` | Native foreground WhatsApp reply (full-access + explicit takeover only) | `accountId`, `platform`, `waJid`, `peerJid`, `text` |

## Fast Foreign-Trade Recipes

### Product / Supplier Lookup (Alibaba, 1688, Trade Portals)
1. Call `vela_browser_batch` with `goto` → `wait` → `snapshot` (`interactiveOnly: true`).
2. Locate search box `@eN` and submit in one `vela_browser_batch`: `fill` → `press("Enter")` → `wait` → `snapshot(delta: true)`.
3. Extract structured supplier rows (`MOQ`, `FOB price`, `lead time`, `verified badge`) as data only.

### Shipment / Tracking Lookup
1. Open the carrier tracking page in a dedicated space (`space: "logistics"`).
2. Fill tracking/B/L number, submit, wait for status table, and read via `snapshot`.

## 5 Hard Locks for `vela_browser_chat_reply`

1. **Foreground visibility**: Target WhatsApp view must be active and visible in Vela.
2. **Exact peer match**: Active chat `waJid` and `peerJid` must strictly match the request.
3. **Clean composer**: Input box must be empty and user must not be actively typing.
4. **Native input & verify**: Insert via Chromium native input, verify exact box text before `Return`, and check post-send clear.
5. **No silent retry**: If post-send confirmation is uncertain, report `dispatched_unconfirmed` / `unknown` for manual inspection instead of resending.
