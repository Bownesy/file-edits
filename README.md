# file-edits

## vodka-12gb v0.0.3-alpha (base: `skuza-oss/vodka v0.9.0-rc.4`)

Drop-in `vodka.exe` engine build tuned for **12 GB NVIDIA GPUs** (e.g. RTX 4070 / 4070 Super / 3060 12 GB).

- **Download:** [`vodka-12gb-v0.0.3-alpha-win64.zip`](https://github.com/Bownesy/file-edits/raw/main/vodka-12gb-v0.0.3-alpha-win64.zip) (`13 MB`)
- **Source patch (GPL-3.0):** [`patches/vodka-12gb-v0.0.3-alpha.patch`](patches/vodka-12gb-v0.0.3-alpha.patch) (246 lines across 7 files)
- **Checksums:** [`SHA256SUMS.txt`](SHA256SUMS.txt)

### Requirements
- Existing install of **`skuza-oss/vodka v0.9.0-rc.4`** — **do not** drop into `v0.8.x` or other versions (mismatched `shader-replace\` causes broken lighting / shadow striping).
- **`x86-64-v3`** CPU (AMD Ryzen or Intel 4th-gen Haswell+).

### What changed
1. **Tight-VRAM threshold raised `10 GiB -> 12 GiB`** (`LARP_TIGHT_BUDGET_GIB=12`) — activates all 6 built-in low-VRAM subsystems, `AliasPool` (`~407 MB` saved), and proactive texture compaction on 12 GB cards.
2. **`LARP_PRELUDE_UPLOADS=all` default on NVIDIA** (`one-hardware-queue`) — rides small/slab/tiled/piece uploads inside the graphics submission instead of stalling on the copy queue.
3. **Tuned CPU defaults** (all overridable via env var):
   - `LARP_THIN_THREADS=6` (default up to 24T CPUs)
   - `LARP_THIN_SPIN_US=100`
   - `LARP_SEND_AS_PREPARED=off`
4. **Extra hitch breakdown timers** (`send_uploads_ms`, `send_tiles_ms`, `send_card_ms`, `send_close_ms`) when `LARP_LOG_HITCH_DETAIL=1`.

### Quick Install (30 seconds)
1. Close Vodka Launcher and the game.
2. Open your Vodka folder (the one containing `vodka.exe`, `shader-replace\`, and `mods\`).
3. **Back up** your original `vodka.exe` → rename or copy it to `vodka.exe.bak-rc4`.
4. Extract `vodka-12gb-v0.0.3-alpha-win64.zip` and drop the new **`vodka.exe`** into that folder.
   - Do **not** touch `mods\`, `shader-replace\`, `dlss\`, `fsr\`, `xess\`, or settings.
   - *(Or run `powershell -ExecutionPolicy Bypass -File .\install.ps1` from inside the extracted folder.)*
5. Open your normal Vodka Launcher and play.
   *(An informational custom-build notice for `VODKA-BUILD-ID:v0.9.0-rc.4-12gb-v0.0.3-alpha;` is expected and safe to ignore.)*

### Verify it's active
In `launcher.log`, check for:
```text
vodka-12gb v0.0.3-alpha (base: vodka v0.9.0-rc.4, defaults: tight=12GiB thin=6 spin=100us sendprep=off prelude=all)
vodka-12gb v0.0.3-alpha: tight VRAM budget threshold active tight_budget_gib=12
LARP_PRELUDE_UPLOADS=all: ... all=true
```

### Optional env var overrides
| Env var | Effect |
|---|---|
| `LARP_TIGHT_BUDGET_GIB=10` | Revert tight-VRAM threshold to stock `10 GiB` |
| `LARP_ALIAS_SHARE=0` | Disable `AliasPool` host copy sharing |
| `LARP_THIN_THREADS=8` | Override translator thread count |
| `LARP_THIN_SPIN_US=0` | Disable translator spin-wait |
| `LARP_SEND_AS_PREPARED=1` | Re-enable send-as-prepared |
| `LARP_PRELUDE_UPLOADS=0` | Revert uploads to copy queue |
| `LARP_LOG_HITCH_DETAIL=1` | Log detailed `prep_send_ms` breakdown |

### Revert / Uninstall
1. Close Vodka Launcher and the game.
2. Delete the patched `vodka.exe`.
3. Rename `vodka.exe.bak-rc4` back to `vodka.exe`.

### SHA-256
```text
d8dc2d6f97b4fcde3f89bc143a110f6925aef1309c9861a3b9d4af062fd5e4a5  vodka.exe
eeb6ed733a72d314bdea9a241c5c882c6fbbd2db7827ee691f5a7dbb050cdf0b  vodka-12gb-v0.0.3-alpha-win64.zip
```
