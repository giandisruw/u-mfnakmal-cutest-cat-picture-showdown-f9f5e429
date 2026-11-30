# Test log — Cutest Cat Picture Showdown entry

Run: 2026-12-01 ~00:33 WIB (build session).
Command, run twice with separate temp output dirs:

    MAKEFUN_OUTPUT_DIR=/tmp/test-out1 python3 main.py   # run 1, exit 0
    MAKEFUN_OUTPUT_DIR=/tmp/test-out2 python3 main.py   # run 2, exit 0

## Results

- Both runs exited 0.
- SHA-256 of all three files identical:
  `3759588f06e3dba3975dcf6528b58c3e41346ee36b83bedb61d95e0157f772d5`
  (entry.png, /tmp/test-out1/entry.png, /tmp/test-out2/entry.png).
- `cmp` confirms byte-identical output across both runs and against the
  shipped entry.png.
- Gate check inside main.py (v2) also passed on both runs: PNG signature
  valid, 1,026,187 bytes ≤ 1,048,576, dimensions 960×960 ≤ 1024×1024.

## entry.png

- Valid PNG (magic bytes 89 50 4E 47 0D 0A 1A 0A verified).
- Dimensions: 960 × 960.
- File size: 1,026,187 bytes.
- Content: tiny ginger kitten mid-yawn wedged in a cardboard box, warm
  golden light (resized from the 1600×1600 generation with Lanczos;
  resized image viewed and confirmed intact).

## main.py revisions

- v1: plain copy of entry.png to $MAKEFUN_OUTPUT_DIR/entry.png with a
  size check (pattern of ~/workspace/makefun-cutest-picture-01/main.py).
- v2 (genuine revision, separate write): added verify_png() — PNG
  signature, 1 MiB cap, 1024×1024 cap — before copying, and a SHA-256
  comparison of the copied file against the shipped picture after
  copying. Never restored from git.
