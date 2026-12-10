# PhantomHEN 14.04 - Fixed Version

## Changes Made

1. **Fixed payload reference** in `ps4_offsets.js`: Changed from `official-hen1402_184.bin (placeholder)` to `hen1404.bin (GoldHEN 2.4b for 14.04)`

2. **Updated launch.js** with 14.04-optimized parameters:
   - `g=sweep:1` - Enable heap configuration sweep (tries 25 different hole sizes)
   - `g=drain:24` - More conservative drain count
   - `g=drainsz:0x8000` - Larger drain size
   - `g=slots:800000` - 800k carrier slots
   - `mem=2` - Low memory profile (1.5M slots)
   - `afterglow=run` - Use afterglow kernel stage (own kernel offsets)
   - `mode=kpstep` - Kernel patch step mode

## How to Run

1. **Start the server:**
   ```bash
   python serve.py
   ```

2. **On PS4 browser:** Navigate to `http://<PC_IP>:8080/index.html`

3. **Click "LAUNCH PHANTOMHEN 14.04"** button

## What to Expect

- The exploit will try 25 different heap configurations (sweep mode)
- Each attempt takes ~10-30 seconds
- If successful: GoldHEN notification appears on PS4
- If black screen: The WebKit gadgets may be wrong for your 14.04 build

## Known Limitations

⚠️ **WebKit gadgets are inherited from 13.52 and NOT verified on 14.04 hardware**
- If the browser crashes at "[core]" stage, the `wk_*` offsets in `ps4_offsets.js` are wrong for your libSceNKWebKit.sprx
- Fix requires: Dump libSceNKWebKit.sprx from your 14.04 console and diff the gadgets

⚠️ **Kernel .text patches (SceShellUI/SceShellCore) carried from 14.02 - UNVERIFIED**
- These are userland patches, not in the kernel dump
- May need adjustment for 14.04

## Files

- `hen1404.bin` (503KB) - GoldHEN 2.4b for 14.04, starts with 0xE9 (valid raw payload)
- `hen1402_184.bin` (764KB) - 14.02 payload (NOT used on 14.04)
- `patchset.bin` (641B) - Afterglow kernel patch set
- `afterglow-g.js` - Kernel exploit stage (handles 14.04 correctly)
- `core.js` - WebKit exploit stage (memory profiles + sweep)
- `jb-g.js` - Main exploit orchestrator

## Debugging

Add `&log=1` to URL (already in launch.js) to see detailed logs in server console.

If exploit fails consistently, try different memory profiles by changing `mem=` parameter:
- `mem=1` - Balanced (3M slots)
- `mem=2` - Low (1.5M slots) - DEFAULT
- `mem=3` - Very Low (800k slots)
- `mem=4` - Minimum (500k slots)
- `mem=5` - Extreme (250k slots)

## Alternative: Media Player Exploit

If webkit exploit doesn't work, try the Media Player chain:
1. Format USB as FAT32
2. Copy all 17 MKVs from `brute_final/` + `hen1404.bin` to USB root
3. Plug into PS4 → Media Player → play each MKV
4. Watch for freeze → GoldHEN notification
