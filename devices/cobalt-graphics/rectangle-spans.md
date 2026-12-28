# Cobalt graphics: primitive type 6, the rectangle-span primitive

What the shipped software sends under primitive type 6 (the primitive-mode word `0xc0008000`), who sends it and when, and
what an engine has to draw for it. Also asked for as: rectangle spans, `vFillRectSpans`, stipple spans, and the
hatch-brush or monochrome-pattern path fill of the NT display driver. Back to the [overview](README.md). The words are in
[packet-set.md](packet-set.md), the mode word's fields in
[draw-and-buffers.md](draw-and-buffers.md#primitive-mode-word), the rest of the 2D packet streams in
[2d-blit-video.md](2d-blit-video.md). The 2D page ([operations](2d-blit-video.md#4-operations)) and row 17 of the
[guest-visible list](../../software/windows/guest-observable-gaps.md) point here for what type 6 draws.

Sources: `sgcodd.dll` of the 5.2.4 NT 4.0 pack (addresses are image virtual addresses, base `0x10000`; vendor routine names
from its symbol file), the same file of the 5.2.4 Windows 2000 pack and of the April 1999
OEM NT 4.0 disc, `sgcomp.sys` of all three, and `sgcoicd.dll` of all three and of the Supplemental Software Kit 5.1 (four
builds, [section 5](#5-who-does-not-send-it)). Grades as in [AGENTS.md](../../AGENTS.md): **established**
is a routine read in full or an immediate checked in the disassembly; **inferred** is a reasoned reading of what the engine
does, because the drivers are the only witness; **unknown** is what nothing shipped decides.

## 1. Summary

| Question | Answer | Grade |
|---|---|---|
| Which packets carry type 6 | one: the primitive-mode word `0x18002020` followed by the data word `0xc0008000` (bits 31:29 = 6, bit 15 = 1, every other bit 0), then pairs of port-A vertices `0x18a33060` | established (the words written) |
| Who sends it | only the 2D display driver, from two places: the span routine `vFillRectSpans` and the stipple trapezoid walker `vStipTrapezoid` (set up by `bFillSetup`). Neither OpenGL driver build sends it, nor does the miniport | established for the display driver; inferred for the absence elsewhere (a scan of every immediate and data table, [section 5](#5-who-does-not-send-it)) |
| When | when GDI fills a path with an 8 by 8 monochrome brush (hatch and two-colour pattern brushes) under `DrvFillPath`, unless `bFastFill` takes a convex outline of at most 328 points as a type 5 fan ([3.2](#32-vstiptrapezoid)) | established (the routine selection); inferred (what GDI then asks for) |
| What it draws | one horizontal span per vertex pair: row `y`, pixels `x0` up to but not including `x1`, with the 8 by 8 polygon stipple applied | inferred |
| Why it exists | the line primitive can only carry the line stipple; a span that must carry the polygon stipple needs a polygon-class primitive | inferred |

## 2. The words

Header `0x18002020` (register `A` = `0x0c0`) writes the primitive-mode register; the word that follows is its value.
`vFillRectSpans` writes `0xc0008000` at `0x1161d`. Read as the vendor's `CoPrimModeReg`
([packet-set.md](packet-set.md#the-vendors-register-word-types)):

| Bits | Value | Meaning |
|---|---|---|
| 31:29 | 6 | primitive type. Types 1 to 5 are lines, line strips, triangles, strips and fans (type 0 is the point word `0x8000`); 6 and 7 appear in no OpenGL path ([draw-and-buffers.md](draw-and-buffers.md#primitive-mode-word) lists 1 to 5) |
| 28 | 0 | not anti-aliased |
| 27 | 0 | not a closed line. The solid trapezoid walker sets it (`0x28008000`, type 1) |
| 26:15 | 1 | the line-width field, same position as in the line words `0x20008000` and `0x28008000` and the point word `0x8000` (bit 15 alone). Whether the engine reads the field for a type 6 primitive is unknown |
| 14:13 | 0 | no face culling |
| 12:0 | 0 | |

Established for the value written (all three builds: NT 4.0 5.2.4 `0x1161d` in `vFillRectSpans` and `0x22d71` in
`bFillSetup`; Windows 2000 5.2.4 `0x1150d` and `0x22ceb`; April 1999 build `0x11800` and `0x272bd`). The bit-by-bit meaning
is inferred from the field names, as for the other types.

## 3. Who sends it, and when

### 3.1 `vFillRectSpans`

NT 4.0 5.2.4 `0x1153e` to `0x116f4`, Windows 2000 5.2.4 `0x1142e` to `0x115e4` (the same instructions with the device
offsets moved by 4 bytes) and April 1999 `0x11750` to `0x1192b` (compiled without a frame pointer, first span unrolled),
all read in full, send the same words. Established.

It is a span callback with five arguments (`ret 0x14`): the device, a count, a pointer to the spans, and two words it does not
read. A span is **16 bytes: left x at `+0`, y at `+4`, right x at `+8`; the word at `+0xc` is not read** (so the entry is not a
rectangle: its bottom is never used). `x` and `y` are integers turned into floats by the table pointed to by the global at
`0x3423c` (`vInitFloatTable@0x1afd2`, entry `i` is the float `i`). Per call it writes:

1. the window-parameter packet `0x98250160`: the valid mask at device `+0x738`, `+0x73c` rectangles of words from `+0x744`, zero
   padding to `+0x740` words, or, when `+0x73c` is zero, a mask of zero and eleven zero words (`0x11557` to `0x115d7`);
2. the window origin `0x9845b020` with the word at device `+0x770` (`yOffset << 16 | xOffset & 0xffff`, set by `DrvFillPath` at
   `0x236b2`);
3. `0x18002020` and `0xc0008000`;
4. the colour `0x18e84020` with the word at device `+0x730` (the stipple's set-bit colour);
5. for each span, two vertices, each `0x18a33060, x, y` with the same y: first `(left, y)`, then `(right, y)`
   (`0x11684` to `0x116d5`).

`vFillSpans@0x11384` (NT 4.0, `0x11384` to `0x1153a`, read in full), called from `DrvFillPath` as the brush callback, fills
solid-brush spans: for every 16-byte span it emits a left and a right vertex on the same row under the line word
`0x20008000`, after the clip rectangles, window origin and fill colour (mode word stored at `0x11463`, vertices from
`0x114ca`), appending to the open packet node without dispatching it. Established.

`vFillRectSpans@0x1153e`, called from `DrvFillPath` for a monochrome brush, emits the same left and right vertex per span as
`vFillSpans`, but under the type 6 word `0xc0008000` (stored at `0x1161d`, vertices from `0x11684`), so that the engine
applies the loaded 8 by 8 stipple. Established for the words written; the stipple effect is inferred. The textured sibling
`0x116f8` (colour pattern fills) uses `0x20008000`.

**Caller.** `DrvFillPath@0x23612` (seven arguments, `ret 0x1c`; Windows 2000 `0x23138`). For a path that `bFastFill` declined it
walks GDI's active edge table scan line by scan line and builds the span array at `0x24074` to `0x2408d`: for each pair of
crossings with `x0 < x1` (the loop skips the pair when `x0 >= x1`, `0x24027`) it stores `x0` at `+0`, the scan line at
`+4` and `x1` at `+8`. It calls the callback chosen earlier for the brush, at most `0xa4` spans per call (`0xa4` stored at
`0x23a7a`, compared at `0x2402c`), then pads the node to 32 bytes, dispatches it and starts a new one (`0x24045` to `0x24067`).
The choice at `0x23a58` to `0x23a73`: the brush is not a solid colour (`0xffffffff`) and the realised brush's flag word has
bit 0 set, the monochrome brush, so `[ebp+0x10] = 0x1153e`. A solid brush selects `vFillSpans` (`0x23de2`), a colour pattern
the textured routine (`0x23c71`). Established.

**The brush.** `DrvRealizeBrush@0x17970` sets bit 0 of the brush's flag word (`or [eax],1` at `0x17b46`) in the branch for a
1 bit per pixel pattern, which it accepts only at 8 by 8 pixels (`cmp [edi+0x10],8` and `cmp [edi+0x14],8` at `0x179bb` and
`0x179c5`, format test at `0x179cf`). It builds 32 pre-rotated 8 by 8 patterns of two dwords each (eight x phases by four y
phases; the y phase's bit 2 is applied by swapping the two dwords when the pattern is sent), **reverses the bits of every
byte** (the table at `0x30c1c`, GDI's most significant bit leftmost becomes the engine's least significant bit leftmost),
keeps the translation entry for a clear bit at `+4` and the one for a set bit at `+8` of the brush, and stores `vFillStip`
(`0x12282`) as the brush's own fill routine at `+0xc`. Established (the loop at `0x17ab9` to `0x17b26` read in full).
`DrvFillPath` stores the brush's set-bit word at device `+0x730`, unchanged at 8 and 32 bits per pixel and spread to the
32-bit form at 16 (`0x23a86` to `0x23ac5`; Windows 2000 `0x23a1c`, April 1999 `0x28276`). Its mono route sends the
pattern as `0x04a42040` with the two dwords selected by `(brush origin x & 7) + 8 * (brush origin y & 3)` and swapped when
bit 2 of the origin y is set (`0x23bf9` to `0x23c5b`). Established.

GDI hands a hatch brush to the driver as an 8 by 8 one-bit bitmap, so hatch brushes and any two-colour 8 by 8 brush take this
route (inferred from GDI's interface; `win32k.sys` has not been read). An engine model does not depend on it: it draws
whatever packets arrive.

### 3.2 `vStipTrapezoid`

NT 4.0 5.2.4 `0x2268e` to `0x22b2f` (read in full); Windows 2000 `0x22608`; April 1999 build `0x269e0` (the value `bFillSetup`
stores as the callback). `bFastFill@0x231be` (reached from `DrvFillPath` at `0x23a2c`) accepts only a convex outline that is
monotone in y (inferred: its test is read in part) and calls `bFillSetup@0x22b32` (Windows 2000 `0x22aac`; April 1999 build the routine that stores at `0x272bd`,
first instruction after the preceding `int3` `0x26f80`) at `0x2340c`. `bFillSetup` chooses by the brush and the point count:

| Brush | Points at most the limit | Points above the limit |
|---|---|---|
| solid colour (`0x22bd5` to `0x22bfb`) | the fan routine `vTriFanPoly` (callback value `0x21a2a`), `0xa0000000` | `vSolidTrapezoid@0x221e4`, `0x28008000` (type 1, bit 27, width 1) |
| 8 by 8 monochrome, the argument is `-1` and the brush flag bit 0 is set (`0x22cd1`, `0x22cd4`, `0x22d4e` to `0x22d71`) | the fan routine, `0xa0000000` | **`vStipTrapezoid@0x2268e`, `0xc0008000`** |
| colour pattern (`0x22f8b` to `0x22fd7`) | `vTriFanPatPoly` (callback value `0x21ace`), `0xa0000000` | `vPatTrapezoid@0x21be6`, `0x20008000` (limit `0xc5` at `0x340bc`) |

The limit for solid and monochrome is the dword at `0x340b8`, `0x148` (328) in the file, and the textured limit the dword at
`0x340bc`, `0xc5` (197); the image only reads them (`0x22bd8`, `0x22d4e` and `0x22fad`; no store). 328 points of three dwords each, `0xc5` (197)
points of five dwords for the textured fan, both about a 4 KiB packet node: the limit is the largest fan one node holds
(inferred from the products). So **the stipple trapezoid is reached only by a convex, y-monotone outline of more than 328
points with a monochrome brush**, a rare case; the fan routine carries the convex outlines up to the limit and
`DrvFillPath`'s own scan converter with `vFillRectSpans` the paths `bFastFill` declines. Established for the selection by point count and brush;
the fit of the limit is inferred, and so is that the outline reaching the walker is convex and y-monotone, which rests on `bFastFill`'s
convexity test, read in part ([2d page](2d-blit-video.md#4-operations)).

When it runs, per scan line `vStipTrapezoid` writes two `0x18a33060` vertices with the same y: `(left, y)` and `(right, y)`, where
`right` is the edge walker's right x **without** the subtraction of one that `vSolidTrapezoid` applies (`dec ebx` at `0x22211`
in the solid routine; none in the stipple routine, `0x226b8` to `0x22700` and `0x2274b`). After `0xa4` lines (`[ppdev+0x778]`,
decremented at `0x22764`) it dispatches the node and restarts it with `0x98250160`, `0x9845b020`, `0x18002020` with
the word at device `+0x72c`, and `0x18e84020` with the colour at `+0x730` (`0x227ab` to `0x228ab`). Its fast path (both edge
slopes' remainders zero) skips the line when `left >= right` (`0x226bd`); the general path skips it only when `left > right`
(`0x228ed`), so a row with `left == right` sends a pair with equal x. The solid routine skips such a row (its test is
`left > right - 1`, `0x22212`, `0x22442`). Established.

An equal pair does happen. `bFastFill` starts both edges at the same top vertex (`0x23483` to `0x235d4`), with x and the
first scan line each rounded up from 28.4 fixed point, so a pointed apex on an integer x and y gives `left == right` on the first
row, and the sloped edges send it to the general path. The Windows 2000 routine (`0x22608`) is the same instructions as
NT 4.0's apart from addresses and device offsets; April 1999 (`0x269e0`) has the same packets and the same two skip tests
(`left >= right` fast, `left > right` general). Established.

The same function sets the packets that precede both senders (`0x22b63` to `0x22e6b`; for `DrvFillPath` `0x23a81` to `0x23c63`),
in this order:

| # | Packet | Value | Note |
|---|---|---|---|
| 1 | flush marker `0x98804000`, zero | | only when the draw-buffer word changes or a logic operation is sent |
| 2 | draw buffer `0x91aa0020` | the screen's colour format word | only when it differs from the last one sent |
| 3 | flush marker, logic operation `0x92ca9020` | `_lHWLogicOp[rop2]` ([ROP2 table](2d-blit-video.md#5-the-rop2-table-and-the-rop3-reduction)) | omitted for the plain copy (index 13) |
| 4 | pixel-pipe mode `0x80003020` | `0x1000000` if step 3 was sent, `\| 0xc000` for an opaque stipple, `\| 0x4000` for a transparent one | bit 15 opaque stipple, bit 14 polygon stipple. Opaque is chosen when the two ROP3 bytes of the ROP4 are equal (`0x22d85` to `0x22d9e`, `0x23b5b` to `0x23b6e`); transparent otherwise |
| 5 | background colour `0x91ca1020` | the brush's clear-bit colour | opaque only; 16 bits per pixel are spread to the 32-bit form, 8 and 32 bits per pixel go as they are (`0x22da8` to `0x22deb`, `0x23b72` to `0x23bc1`) |
| 6 | polygon stipple `0x04a42040` | two dwords, the pre-rotated 8 by 8 pattern | see 3.1 |
| 7 | draw buffer again if it changed, then 32-byte padding and a dispatch | | |
| 8 | in the new node: `0x98250160`, `0x9845b020`, `0x18002020`, `0xc0008000`, `0x18e84020`, then the vertices | | the span routine or the trapezoid walker supplies these (steps 1 to 5 of 3.1) |

At 8 bits per pixel the colours are palette indices, passed in the low byte with nothing shifted; the screen format word is
`0`. Established.

## 4. What the engine has to draw

**Inferred**, by the argument below; no driver reads a type 6 pixel back.

1. **The pair is a span.** Both vertices carry the same y, and `vFillRectSpans` writes the same (x, y) values as `vFillSpans`,
   which draws the same spans under type 1. Both are fed from the same GDI scan converter and differ only in the mode word. So
   one pair draws what one type 1 pair of the same coordinates draws on one row.
2. **Why not type 1.** Every monochrome-brush path fill of the display driver selects the polygon stipple (bit 14 of the pixel-pipe
   mode word `0x80003020`, pattern `0x04a42040`, 8 by 8, anchored to the pixel position) and never bit 13, the line stipple (`0x04841020` and the repeat word
   `0x04640020`), which the line routines set ([pixel-pipe mode word bits](packet-set.md#pixel-pipe-mode-word-0x80003020)). A line primitive takes the line stipple;
   so a span that must carry the polygon stipple is drawn as a polygon-class primitive. The fan route (type 5) of the same
   `bFillSetup` for small outlines uses the identical state, so type 6 must give the pixels a fan would give for the
   same rows.
3. **Coverage is end-exclusive.** `vFillSpans` passes the same exclusive right edge (the crossing's x) under type 1; `vSolidTrapezoid`
   passes `right - 1` under `0x28008000` (type 1 with bit 27) and `vStipTrapezoid` passes `right` under type 6, and the two
   trapezoid routines run the same edge walker on the same outlines. For the two to cover the same pixels, the type 1 line
   with bit 27 reaches its last vertex and the type 6 pair does not. Inferred. Consistent with the end-exclusive rule the
   OpenGL transfer lines depend on ([line ends](../../software/windows/engine-clip-degenerate-and-line-ends.md#4-is-a-textured-line-in-pixel-transfer-mode-end-exclusive)).
   An equal pair (`left == right`) therefore draws nothing, as GDI's left-inclusive, right-exclusive fill rule needs for the
   apex row that `vStipTrapezoid` can send ([3.2](#32-vstiptrapezoid)). Inferred.
4. **Rows.** y is the pixel row, with no half-pixel offset: the y words are exact integers, as for the type 1 transfer lines.
5. **Pairing.** Vertices pair up independently, `(v0, v1)`, `(v2, v3)`, up to `0xa4` pairs after one mode word, like the separate
   segments of type 1 and not like a strip. Inferred (the drivers never send an odd count).
6. **Clipping.** The clip rectangles of the window-parameter packet apply, and `DrvFillPath` relies on them. It loads them
   itself: a rectangular clip (`0x237b3` to `0x237fe`) becomes mask `0x08000000` with one rectangle, a clip of two to four
   rectangles (the clip object's complexity at most `FC_RECT4`, `0x236d1`; the mask comes from the table at `0x30b64`,
   `0x23728` to `0x237aa`) one rectangle per entry; a more complex clip is refused and left to GDI (`0x236d5`). Each rectangle
   is minimum `(top + yOffset) << 16 | (left + xOffset)` and maximum `(bottom + yOffset - 1) << 16 | (right + xOffset - 1)`,
   inclusive. The driver sends the origin `yOffset << 16 | xOffset` in the same node, and the span loop at `0x24074` to `0x2408d`
   and the edge-table builder (`0x241d0`, `0x24296`) add no offset to the path's x and y, so the clip is expressed after the
   origin is added. Established for what is written; inferred for the engine's reading, and the only shipped path that sends clip
   rectangles together with a non-zero origin.
7. **Stipple, colours and logic operation.** A set bit of the pattern writes the colour of `0x18e84020`; a clear bit writes the
   colour of `0x91ca1020` when pixel-pipe mode bit 15 is set and leaves the pixel alone otherwise (the polygon stipple as a mask).
   The logic operation (pixel-pipe mode bit 24) is taken to apply as for other primitives (inferred; the drivers send it for these fills).
   Byte `k` of the two words (word 1 low byte first) covers rows with `y & 7 = k` and bit `b` the columns with `x & 7 = b`,
   as the OpenGL sender also has it ([polygon stipple](draw-and-buffers.md#polygon-stipple); inferred). The driver has
   already rotated the brush by its origin ([3.1](#31-vfillrectspans)). Whether x and y are taken before or after the window
   origin is unknown.

### Ordered checklist for an engine model

1. Latch the draw-buffer format, the logic operation, the pixel-pipe mode word (bits 24, 15, 14), the constant colour, the background
   colour, the 8 by 8 stipple, the clip rectangle(s) and the origin, as they arrive.
2. On a primitive-mode data word with bits 31:29 equal to 6, select "span pairs". Ignore bit 15, the low bit of the width field
   (unknown whether the engine reads it; the drivers always send 1); take bits 28, 27 and 14:13 as zero (the drivers send
   them zero).
3. Collect vertices; each `0x18a33060` has two floats, x then y.
4. For each complete pair, require equal y (the drivers guarantee it; draw nothing and note the case otherwise); round
   nothing (the values are exact integers).
5. Add the origin to x and y. Draw row `y` for integer `x` with `x0 <= x < x1`; nothing if `x1 <= x0`.
6. Drop pixels outside the window's clip rectangles (after the origin), and outside the colour buffer.
7. For each remaining pixel, read stipple bit `(y & 7) * 8 + (x & 7)` of the 64-bit pattern, word 1 being bits 31:0 (byte
   order as in item 7 above; inferred).
8. Set bit: foreground colour. Clear bit: background colour if pixel-pipe mode bit 15, else skip. Apply the ROP2 word if pixel-pipe mode bit 24.
9. Write the colour in the draw buffer's format. The registers hold the 32-bit form (red 31:27, green 23:19, blue 15:11)
   for a 16 bits per pixel buffer, red in the top byte for 32 bits per pixel, and the palette index in the low byte at 8.
10. Log an odd vertex count and pairs with unequal y; the drivers send neither.

## 5. Who does not send it

The OpenGL driver: no immediate with bits 31:29 equal to 6 is ORed into or stored as a primitive-mode word in `sgcoicd.dll` of the
NT 4.0 5.2.4, Windows 2000 5.2.4, April 1999 and Supplemental Software Kit 5.1 builds. The routines that build the line and
triangle words (`__glCoBegin*`, `RestartDispatch*`, the fill routines) OR in `0x20000000`, `0x40000000`, `0x60000000`,
`0x80000000` and `0xa0000000` only. Every other `0xc0000000` immediate was traced: the logic-operation table entry `0xc` (a
move of `0xc0000000` before a `0x92ca9020` store), and the depth-format words (`or ecx,0xc0000000` at `0x6902d086` and
`0x6901956a`, which build the 24-bit depth format on the word at `+0x2e310`, 24-bit being the value `0x18` compared at `0x6902d06f`)
and a test of bits 31:30 of the word at `+0x2dbb0`; the `shr 0x1d` sites (`0x69023547`, `0x6902d594` and eight others) extract
the format type of a colour or depth word. A scan of every aligned dword of the data sections finds no primitive word. The
miniport's only primitive-mode store (`CoCopyRect`, `sgcomp.sys` `0x178b1`) writes type 4, `0x80000000`. So type 6 is a
display-driver-only primitive. Inferred, because it rests on a scan for immediates and tables; a primitive type computed in
a register from a variable the scan did not trace would escape it.

## Still unknown, and what would settle it

- **The engine's real behaviour for type 6.** Everything in section 4 is inferred from substitution with other primitives.
  Nothing shipped reads a type 6 pixel back and no engine description is held. Route: an engine specification (the white
  paper, [board data](board-data.md), and the patents of the period, [family comparison](family-comparison.md#7-sgi-patents-of-the-period), do not give one).
- **The end rule**: whether x1 is excluded, what an equal pair draws, and whether bit 27 means "closed" and so draws both
  ends of a type 1 line. Route: an engine specification.
- **Whether the engine reads bit 15 (the width field) for type 6.** The drivers always send 1. Route: an engine specification.
- **Whether the logic operation applies to type 6 pixels** as to other primitives. The drivers send it for these fills.
  Route: an engine specification.
- **Whether the stipple phase comes from x and y before or after the window origin**, and whether byte 0 is the row with
  `y & 7 = 0` as both drivers assume. Route: an engine specification.

## Cold read

Last read at 123ab97 on 2026-12-28: 7 gaps fixed, 5 hardware-only, 0 model approximations listed below.

No emulator model or manual page for this primitive exists yet. The hardware-only gaps: x1 exclusion and the equal-pair
result; the meaning of bit 27 for line ends; whether bit 15 is read for type 6; the coordinates and row order the stipple
phase is taken from; and whether the logic operation applies to type 6 pixels as to other primitives.
