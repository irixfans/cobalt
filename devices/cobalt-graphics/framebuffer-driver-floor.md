# Frame-buffer-only driver: the smallest set of facts a Windows display driver needs

What someone writing a display driver without 3D for the Visual Workstation 320 and 540 (a replacement HAL and miniport
for Windows XP, or a model that has to run SGI's own drivers) has to get right, how well each item is known, and where
the answer comes from. Back to the [overview](README.md). The display back end's registers are in
[display-engine.md](display-engine.md), the engine in [graphics-engine.md](graphics-engine.md); this page only picks
from them and adds what the NT drivers ask of the operating system.

Other names for the things here: the machines are the SGI 320 and 540 ("VisWS", PROM system types SG320 and SG540); the
display back end is Arsenic (the DBE of the Linux driver); "the frame-buffer floor" means this page; the drivers are SGI's
XPDM video miniport `sgcomp.sys` and GDI display driver `sgcodd.dll` (NT 4.0 and Windows 2000), and the Windows 2000 CD's
`sglfb.sys`, `sglfb.dll` and `sgibvid.dll`; the HAL is SGI's `halborg.dll`.

Ratings are the repository's three ([AGENTS.md](../../AGENTS.md)): a statement about what a shipped routine does is
**established** when the routine was read in full (the NT 4.0 5.2.4 miniport `sgcomp.sys` and display driver `sgcodd.dll`,
read in Ghidra with the vendor's symbols and types applied; section 5 was checked against the disassembly, and the HAL
exports in section 2 and the Windows XP files in section 3 were read by disassembly alone); what the hardware
does in response is **inferred**; anything not stated is **unknown**. No register has a known reset value. The Windows 2000 CD
drivers (`sgibvid.dll`, `sglfb.sys`, `sglfb.dll`) are described in [their own page](../../software/windows/w2k-display-drivers.md);
section 5 cites their routines by address.

## 1. Registers a frame-buffer driver needs

All in the display back end at physical `0xd0000000` (the NT miniport maps `0x80020` bytes), unless the row says
otherwise. Every access the NT drivers make is a 32-bit load or store, with one exception: byte loads. The stop routines poll single
bytes of three live words (`+0x30008`, `+0x20004` and `+0x40002`, the last being bit 16 of `+0x40000`), and the mode set, the
firmware, the NT 4.0 HAL and `sglfb.sys` test the freeze bit with a byte load of `+0x10003` (bit 7).

| Need | Registers and what the NT driver does | Known | Source |
|---|---|---|---|
| Identify the part | `id` (`+0x14`) must read `0x666`; the SGI miniport compares the whole dword (`cmp dword [eax+0x14],0x666` at `sgcomp.sys@0x1196f`), the Windows 2000 CD drivers only the low 16 bits; anything else and the driver does not attach | established (the check), inferred (what the chip is) | `CobaltInitialize`; both Windows 2000 drivers ([page](../../software/windows/w2k-display-drivers.md)) |
| Pixel format | the window table: 32 words at `+0x48000`, all the same, `3` for 8 bits per pixel, `0x1b` for 16 and `0x17` for 32. A replacement driver must write it: the SGI miniport leaves it to its display driver, and the NT 4.0 HAL leaves it at 8 bits | established (values written), inferred (meaning) | `bSetModeAndWarmupHardware@0x20b84`; `sglfb.sys` ([pixel formats](#5-status-what-must-be-bit-exact-and-what-may-be-approximated)) |
| Mode set, order | stop the interrupt, normal, overlay and DID fetches; dot clock sequence; the timing window words; `config`; the tile and frame size words; `ctrlstat` = `0x30000000` last | established (the order the NT driver writes), inferred (hardware effect) | `asSetConfigAndTiming`, [display-engine.md](display-engine.md#video-timing-block-0x10000) |
| Pixel clock | `dotclock` (`+0x04`): `((N-1) << 8) \| (P << 14) \| (M-1)`, then `RUN` (bit 20) after 40 ms; 27 MHz times `M/N` divided by `2^P` fits 26 of the 27 table rows to 1.4 percent. No lock bit is read. The one-second restart dance is reproduced; its purpose is unknown and only a chip description would settle it ([open questions](../../questions/open-questions.md)) | established (writes), inferred (formula) | `asSetConfigAndTiming`; table `cobaltVTimings` |
| Timing | `vt_xymax`, `vt_vsync`, `vt_hsync`, `vt_vblank`, `vt_hblank`, `vt_hpixen`, `vt_vpixen`, `vt_hcmap`, `vt_vcmap`, `did_start_xy`, `crs_start_xy`, `vc_start_xy`, `fp_*`, `vt_f2rf_lock`, from the 27-row mode record | established (every field written), inferred (field meanings from the O2's display back end) | `asSetConfigAndTiming`, [mode table](display-engine.md#mode-table) |
| Configuration | `config` (`+0x18`): `0xe5`, `0xe7` for sync on green, `0x08` always set, bit 0 cleared when a flat panel answered; a model should accept any value | established (writes), inferred (bits) | `asSetConfigAndTiming` |
| Scan-out base and stride | `frm_size_tile` (whole 512-byte tile columns in `[12:5]`, remainder in 32-byte units in `[4:0]`, depth in `[14:13]`, FIFO reset bit 15, written twice around the pulse), `frm_size_pixel` (height in `[31:16]`), `frm_control` (`+0x3000c`): tile-list physical address, bit 0 DMA enable, optionally bit 1 linear (physical address >> 9 when set) | established (NT writes the tile list form; Linux and the Windows 2000 drivers write the linear form), inferred (hardware reading) | `asStartFrm`; [display-engine.md](display-engine.md#overlay-normal-plane-did) |
| Tile list in memory | five non-cached lists of 16-bit entries, 512-byte aligned, one entry per 64 KB tile (`tileAndBank >> 4`, the tile's first 4 KB frame number shifted right 4 and truncated to 16 bits, so bit 15 is physical address bit 31 and no other bit is an attribute; all four routines that write a list, `sgcomp.sys@0x1c094`, `0x1c1d8`, `0x1c2c8` and `0x1c386`, store that and nothing else, and none ORs in `0x8000` or any address offset), `(height + 127) / 128` rows of `widthintiles` entries; lists 0 to 3 are the normal plane's (the current index is flipped with an XOR of 1), list 4 is the overlay's | established (what is built), inferred (the engine's reading, taken from the O2's display back end) | `asStartFrm`, `CobaltInitialize` |
| Page flip and its completion | rewrite the list, write `frm_control`; completion is the live copy `frm_inhwctrl` (`+0x30008`) matching the value written, polled by `ddrvalUpdateFlipStatus` | established, inferred | `asFlipTiles`, `DdFlip`, `ddrvalUpdateFlipStatus` |
| Stop fetch | clear bit 0 of the control word (bit 16 for the DID), poll the live word up to 20,000 times with a 10 microsecond stall | established | `asStopNormal`, `asStopOverlay`, `asStopDID` |
| Colour map (8-bit modes) | `+0x50000` entries, one dword each as `R << 24 \| G << 16 \| B << 8`; before every 32nd entry, spin until `+0x58000` shows a low six bits of 0 or a value of `0x30` or more. The Windows 2000 boot video driver is stricter: before every entry it waits for the low six bits to read above `0x30`, up to 1,000 tries of 10 microseconds, then 100 microseconds after the write. A status of `0x3f` satisfies every reader here; `0x40` does not | established (writes), inferred (FIFO meaning) | `asSetColorRegisters` (`sgcomp.sys@0x1c302`); `sgibvid.dll@0x80010c6e` |
| Gamma (optional) | `+0x60000` (256 dwords) and `+0x68000` (1,024 dwords), plain dword stores; identity ramp `i * 0x01010100` is what the Windows 2000 boot driver writes | established (NT writes), inferred (meaning) | `GammaDataCallback`, IOCTL `0x23208c` |
| Hardware cursor (optional) | `+0x70000` position `((y - hotY) & 0xfff) << 16 \| ((x - hotX) & 0xfff)`, `+0x70004` control (1 on, 0 off; hidden by writing `0x0fe00fe0` to the position and 0 to the control), `+0x70008` three colours, `+0x78000` 64 dwords of 2-bit pixels, 32 by 32; a driver may draw the pointer in software instead, as `sgcodd` does for pointers that do not fit | established (display driver writes), inferred (meaning from the O2 layout) | `vMovePointer`, `bCopyColorPointerIntoHardware`, [display-engine.md](display-engine.md#colour-map-gamma-cursor-video-capture) |
| Scan line and vertical blank | read `vt_xy` (`+0x10000`) bits 23:12; the NT display driver treats lines from the screen height less a fudge to 47 lines later as "in blank"; the fudge is `(height + 45) * r * 300 / 1,000,000 + 1` in integers, plus a developer offset set by escape 9, with `r` read from the device record and taken to be the refresh rate in Hz (about 10 lines at 640 by 480 at 60 Hz; the routine that sets it is at `sgcodd.dll@0x1f616`, NT 4.0). For a retrace interrupt, the register at `0xca000000` (read, then write its complement) and the Cobalt interrupt line 24 | established (reads and the ISR); inferred that bits 0 and 1 are the latches of the two scan-line interrupts ([below](#5-status-what-must-be-bit-exact-and-what-may-be-approximated)); unknown what bits above 1 report, which the Arsenic or Cobalt specification would settle | `asGetScanline`, `VBLANK_IS_ACTIVE`, `CoVRetraceHandler` |
| Blanking and DPMS | `vt_flags` (`+0x10018`) bits 1 and 3 (standby, suspend); with a flat panel, bit 2 of the panel's status byte over I2C (set for normal, clear for power save, [display-engine.md](display-engine.md#the-panels-four-devices)) | established (writes), inferred (which signal each gates) | `asSetPowerState` |
| Monitor and panel identity | CRT: DDC over `i2c` (`+0x08`, bit 0 SDA, bit 1 SCL, 1 pulls low), device write addresses `0xa2`, `0xa6`, `0xa0`, three tries each (when a flat panel was found the same EDID reader uses `i2cfp` instead); flat panel: `i2cfp` (`+0x10`), device `0x70`/`0x71`, panel id in bits 7:5 of the status byte; the Windows 2000 drivers instead read back `fp_hdrv` and `fp_vdrv` | established | `i2cHW*`, `mli2cFlatPanelStatus`, `CoDDC_GetEDID` |
| Not needed | the engine window (`0xc8000000`), video capture (`+0x80000`), the system clock PLL (`+0x0c`) | | |

Two cautions. The miniport writes `fp_vdrv` as `0x1000 | (H + 1)`, so a panel probe by readback sees `0x401` in the low
12 bits on a 1024-row panel in both drivers. And the pixel byte order is not settled:
the NT table and the Windows 2000 drivers put red in the top byte, Linux in the low byte
([nt-software.md](nt-software.md#linux-sgivwfb)).

Offsets the table names by word: `ctrlstat` `+0x0`, `dotclock` `+0x04`, `config` `+0x18`, the timing words `+0x10004` to
`+0x1004c` ([the block](display-engine.md#video-timing-block-0x10000), with the visible-window rule), `vt_intr01` `+0x10020`
(line of scan-line interrupt 0 in bits 23:12, of interrupt 1 in 11:0) and `vt_intr23` `+0x10024`, `ovr_width_tile`
`+0x20000`, `ovr_control` `+0x20008`, `frm_size_tile` `+0x30000`, `frm_size_pixel` `+0x30004`, `did_control` `+0x40004`.

## 2. What `sgcomp` and `sgcodd` need from the HAL and the NT driver model

**The HAL.** `DriverEntry` ends in `VideoPortInitialize`, so the driver is a video miniport. `CobaltFindAdapter` (system I/O
bus 0 only) calls `HalDispatchTable->HalQuerySystemInformation(0x8100001, 16, ...)` and prints "cobalt: Not an SGI HAL" and
stops when the status is not zero. The answer fills the device extension's `CacheOpInfo`: three cache-flush routines (for a
memory descriptor list, a physical buffer and a virtual buffer) and a one-byte invalidate flag; the miniport calls them
through that record and nothing else of the HAL's. Established (the HAL's side is read in
[the chips HAL page](https://github.com/jamesbraid/chips/blob/main/software/visws/nt-hal.md#the-sgi-specific-hal-interface)).
A HAL that returns success for that class and supplies the three routines satisfies the check; the 3D path depends on them
for cache coherence, a frame-buffer-only driver does not call them (inferred).

| What | How the miniport asks | Source |
|---|---|---|
| Interrupt vectors | `HalGetInterruptVector(Internal, bus 0, level 0x19, vector 0x19)` for the engine and `(0x18, 0x18)` for retrace; SGI's NT 4.0 HAL answers vector `0xa3` and `0xa5`, both at Irql `0x14` ([`HalGetInterruptVector`](#halgetinterruptvector)); each `IoConnectInterrupt` is latched (mode 1), not shared, with one shared spin lock and the larger level as the synchronise level; no floating-point save. A frame-buffer driver needs only line 24 | `CobaltInitialize`; [interrupt delivery in the HAL](https://github.com/jamesbraid/chips/blob/main/software/visws/nt-hal.md#interrupt-delivery-in-the-hal), [the Cobalt controller](https://github.com/jamesbraid/chips/blob/main/devices/cobalt/README.md#interrupt-controller-the-cobalt-apic), [line assignments](https://github.com/jamesbraid/chips/blob/main/platforms/visws/interrupts.md#cobalt-lines-established-from-the-header) |
| Interrupt acknowledge | the driver does no end-of-interrupt write to the controller; its handlers clear only their own source (below). The controller's acknowledge sequence is the HAL's | `CoInterruptHandler`, `CoVRetraceHandler` |
| Mapped ranges | `MmMapIoSpace` (uncached) of `0xd0000000` `0x80020`; `0xc8000000` `0x19000` (engine); `0xca000000` 4; `0xc0000020` 4 (both only after the ID check); `0xc2000008` 8 (revision, mapped and released in `CobaltFindAdapter`) | `CobaltInitialize`, `CobaltFindAdapter` |
| Resource claim | `IoAssignResources`, only when `PsGetVersion` reports a major version above 4: one memory descriptor, device-exclusive, `0xd0000000` to `0xd008001f` (length `0x80020`, alignment 1), interface type 12 (processor internal). If it fails the miniport's find routine returns 55 (device does not exist) and the driver does not attach | `CobaltFindAdapter`, Windows 2000 `sgcomp.sys@0x105ac` to `0x106b0` |
| Revision check | high nibble `0xa`, low nibble neither 0 nor 8; the register is read once, in `CobaltFindAdapter`, and the copy kept at `+0x1180` of the device extension is read in `CobaltInitialize` (`0x11f5c`) to build the `HardwareInformation.ChipType` string; no routine reads the register after an interrupt handler | `CobaltFindAdapter` |
| Memory | `HKLM\System\CurrentControlSet\Services\SGICtrl\Memory`: `NumberOfBanks`, `BankAddr00`..`31`, `BankSize00`..`31`, all dwords; fewer than two banks and the driver prints "GRAPHICS: no preallocated memory" and bug-checks (`0x5a`). The HAL writes them, `BankAddrNN` as a byte address and `BankSizeNN` as a count of pages ([the HAL's side](https://github.com/jamesbraid/chips/blob/main/software/visws/nt-hal.md#boot-display-and-graphics-memory)). A Windows 2000 `sglfb` reads only `GraphicsMemory` (the frame buffer's physical base, not zero) and `GraphicsMemorySize` (at least `0x400000`) | `pCoBankLoadBanks`; `sglfb.sys@0x103dc`; each passes `RtlQueryRegistryValues` the services key as the starting point |
| Frame buffer mapping (Windows 2000 `sglfb`) | `frm_control` is `GraphicsMemory` with bits 8:2 cleared, then `\| 3` (`sglfb.sys@0x111ae`). The video-memory map request maps `GraphicsMemory` for `GraphicsMemorySize` bytes with `VideoPortMapMemory` and space flags 8, which the driver kit's video headers name the write-combining request (inferred name); nothing flushes the cache after drawing, so the display fetch is taken to see the processor's writes (inferred) | `sglfb.sys@0x10a0f` to `0x10a48` |
| Persisting the memory profile | `HalSetEnvironmentVariable("cogfxmem", "count,pages,...")` from a private IOCTL (`0x232094`) | `CobaltStartIO` |
| Aperture and physical memory | the pool and surfaces are mapped with `MmMapIoSpace` at `0x80000000`, `0x82000000`, `0x85000000`, `0x86000000` (April 1999 build; the 5.2.4 builds map `0x87000000` instead of the last; 16 MB each; descriptor ids 0, 2, 5, 6, or 0, 2, 5, 7; the id 2 window is the frame buffer the video port returns, [format and reading](graphics-engine.md#cpu-aperture-windows-at-0x80000000)), and the miniport opens `\Device\PhysicalMemory` with `ZwOpenSection` and `ZwMapViewOfSection` to map packet buffers into the calling process | `pCoInitializePacketPool`, `pCoMapPktMem` |
| Memory for tile lists | `MmAllocateNonCachedMemory` of `0xbff` bytes, carved into five 512-byte lists, `MmGetPhysicalAddress` for each | `CobaltInitialize` |
| Registry | `...\Software\Silicon Graphics\Control Panel\Display` (`GammaData`, `EnableDDCSupport`, `15Is16BitColor`, timing records) and `...\Graphics` (`GdiOnOverlay`, the scheduler tuning values) | `CobaltInitialize` |

**Three HAL exports the drivers lean on.** Both SGI HALs held export them.

### `HalGetInterruptVector`

`HalGetInterruptVector`, `oem-1999-04/halborg.dll` `0x8002b520` and `xp-2223/halborg.dll` `0x8002b36e`: looks up the bus
handler for the interface type and bus number (call to `0x8001fbf0`, XP `0x8001f5fc`), zeroes the caller's Irql byte and
affinity, returns 0 when there is no handler, and otherwise returns what the handler's routine at offset `0x44` answers for
the level and vector, then releases the handler. For the internal bus that routine indexes the HAL's table by the level, so
level `0x18` (retrace, Cobalt line 24) gives vector `0xa5` and level `0x19` (engine, line 25) `0xa3`, the same on every board
generation; the Irql is the vector shifted right by 3. Established for the export (both routines read in full); the table and
Irql rule are the NT 4.0 HAL's as read in [chips](https://github.com/jamesbraid/chips/blob/main/software/visws/nt-hal.md#interrupt-delivery-in-the-hal). A replacement HAL may answer other values: the miniport only hands them to `IoConnectInterrupt` (inferred).

### `HalSetEnvironmentVariable`

`HalSetEnvironmentVariable`, `oem-1999-04/halborg.dll` `0x8001bd60` and `xp-2223/halborg.dll` `0x8001b3da`: the call that
carries the graphics memory profile (`cogfxmem`) to the next boot. It returns 3 before the environment is set up, 16 for a
non-empty value of `passwd_key` (compared without case) or a shadow table marked bad, and otherwise builds a new 8 KiB
image: `0x1fe8` bytes preset to `0xff`, every other variable copied, the variable of the same name (without case) dropped,
and the new one appended if its value is not empty and there is room (the test counts twice the value's length plus 2, not
the name's; with no room the status is non-zero and the call returns 8). A `0x18`-byte trailer follows, and the dword at
`0x1ff8` is set so the 2,048 dwords sum to zero. The HAL then rebuilds its shadow copy, erases flash offsets `0x7a000` to
`0x7c000`, programs the image a halfword at a time, skipping `0xffff`, and returns 0 without looking at the write's status.
Established (both routines read; each calls `_stricmp` and `HalpMakeNewImage`, the builder, at `0x8001c370`, XP at `0x8001aea6`; the checksum is at `0x8001b9c0`, XP at `0x8001a98c`, and the flash writer at `0x8001b8a0`, XP at `0x8001aa8d`; the names are from their debug strings). How the PROM turns `cogfxmem` into graphics memory is the
firmware's side and is not needed by a driver.

### `HalDisplayString`

`HalDisplayString`, `oem-1999-04/halborg.dll` `0x80018670`: until the HAL's display-ready byte is set, it prints "Console
OUT not yet initialized" and the string to the debug port only (it calls `DbgPrint` twice). After that it takes the display lock and, if screen output
is selected and `HalAcquireDisplayOwnership` (`0x80018610`, which clears the owned flag) has run since the last print, it
first runs its own display set-up again (`0x80014fd0`, then `0x80015520` or `0x80014cd0`), then writes each character to the
screen, the serial port, or both. So a print after a graphics driver has taken the display (a bug check, for one) makes the
NT 4.0 HAL reprogram the display back end over whatever mode the driver set, and a model has to accept that sequence.
Inferred that this happens on a bug check; established for the path (read; the set-up routines' register writes are in
section 5).

`HalDisplayString`, `xp-2223/halborg.dll` `0x80018068`: calls `InbvDisplayString`, the kernel's, by a jump at `0x8001f864`, so under the XP
pre-release HAL the text goes to whatever boot video driver the kernel loaded and this export touches no display register.
Established (the whole 6-byte export read).

**The video port IOCTLs.** The miniport answers the stock codes at `0x230400`: available modes, mode count, current mode,
set mode, reset, colour registers (`0x23041c`), map and unmap video memory (`0x230458`, `0x23045c`), and the public access
range codes (`0x230460`, `0x230478`). Its private range is `0x23204c` to `0x2320c8` (packet buffers, render nodes, texture
table packets, flip `0x232080`, vertical-blank event `0x232084`, gamma `0x23208c`, memory profile `0x232094`, power state
`0x2320c8`); a frame-buffer-only driver needs only the stock codes plus flip and power if it wants them. Established (the
dispatch in `CobaltStartIO`); the names of the stock codes are inferred from their numbers and what each branch does.

**The display driver.** `sgcodd.dll` is a GDI display driver (45 imports from `WIN32K.SYS` in the Windows 2000 build: the
Eng* surface, bitmap, palette, clip and driver-object calls, and `EngSaveFloatingPointState` and
`EngRestoreFloatingPointState`, plus `EngAlphaBlend`, `EngGradientFill` and `EngModifySurface`, which the NT 4.0 build replaces by `EngFindImageProcAddress`). It talks to the miniport with
`EngDeviceIoControl`. A frame-buffer-only driver replaces it; the Windows 2000 `sglfb` pair is Microsoft's and draws in software.

## 3. Would the Windows 2000 builds load on Windows XP (32-bit) unchanged?

By static reading, yes, on a machine whose HAL gives what SGI's gives: the loader stages in XP SP3 accept both display
paths' files. Inferred, because nothing was run, and a model run would not be hardware evidence. The NT 4.0 builds pass the
same tests. The files read are Windows XP SP3 (5.1.2600.5512) `videoprt.sys` and `win32k.sys`; the kernel and HAL export
tables are compared on [the XP page](../../software/windows/w2k-xp-compatibility.md).

- **Imports.** The miniport imports 7 names from `VIDEOPRT.SYS`, and the display driver 45 from `WIN32K.SYS` (NT 4.0: 41).
  Every one is exported by the XP SP3 file. Established. The kernel and HAL names are exported too (the XP page).
- **Video port.** `VideoPortInitialize` (`videoprt.sys` `0x1ffae`) rejects a data structure larger than `0x54` bytes or one
  lacking the find, initialise or start-I/O routine, so the NT 4.0 (`0x28`) and Windows 2000 (`0x50`) sizes pass. It treats a
  miniport as Plug and Play only when the structure is at least `0x38` bytes and the three power and child-device callbacks
  are set (test at `0x1a788`); SGI's leave them zero, so the port takes the legacy path (`0x1fd58`): it asks
  `IoQueryDeviceDescription` for the adapter interface type the miniport passes (0, internal). Established. The routines it
  then calls to make the device object and run the miniport's find routine were not read (inferred). It refuses a structure shorter than `0x54` bytes while `UpgradeInProgress`
  is set under `HKLM\System\Setup`, so the pack does not start during an in-place upgrade (established), and refuses legacy
  miniports once its stuck-driver recovery has run (inferred from the flag's one writer).
- **Display driver.** `win32k.sys` calls `DrvEnableDriver` with engine version `0x30101` and accepts an `iDriverVersion` from
  `0x20000` to `0x30101` (`0xbf8ab35c` to `0xbf8ab377`); SGI's report `0x20000` and do not test the engine version
  (Windows 2000 `sgcodd.dll@0x204c4`). The next routine (`0xbf8ab9dd`) requires hook indexes 0, 1 and 2, requires two other
  pairs to be both present or both absent, and copies every index below 93 into the device's table without comparing any
  index with the driver's version (a display watchdog recovery setting, not set on a healthy system, narrows the copy). The Windows 2000 driver's 35 hooks (four the NT 4.0 build lacks: 67, 68, 71, 88) and the
  NT 4.0 driver's 32 satisfy it. Established. How GDI later calls those four was not followed.
- **Resource claim and hardware tree.** The `IoAssignResources` claim above is made the same way under XP; the XP kernel's
  arbitration was not read, and it is inferred to succeed unless the HAL or another device reports the range as its own, so a
  replacement HAL should not. The legacy path also needs an internal bus in the hardware description tree, which the loader
  builds from the firmware's tree, as under Windows 2000 (inferred).
- **What XP does not supply.** The HAL query of class `0x8100001` and the `SGICtrl\Memory` values are SGI's HAL's
  ([section 2](#2-what-sgcomp-and-sgcodd-need-from-the-hal-and-the-nt-driver-model)); a stock XP HAL answers neither, so
  "unchanged" is about the files, not the machine. The miniport's `\Device\PhysicalMemory` open is from kernel mode, which
  32-bit XP allows (inferred). The drivers are 32-bit; a 64-bit Windows needs new ones written from the register facts above.
- **3D.** The OpenGL driver (`sgcoicd.dll`) passes escape codes through GDI `ExtEscape` and links nothing from the kernel;
  its April 1999 and 5.2.4 escape numberings are not interchangeable
  ([graphics-engine.md](graphics-engine.md#how-the-opengl-driver-builds-and-submits-packets-sgcoicddll-524)). Whether XP's
  `opengl32` takes it is on the XP page and is not part of the frame-buffer floor.

## 4. Hot paths

Bare offsets such as `0x10000`, `0x10018`, `0x10020` and `0x185c0` are in the rendering engine window at `0xc8000000`; names
beginning `vt_`, `frm_` or `crs_` are in the display back end at `0xd0000000`, whose own block also has a `+0x10000` (`vt_xy`).

All accesses are 32-bit and uncached; the miniport uses no write barrier, and its only read-backs are those listed (including the discarded `+0x1001c` load and the second `vt_flags` write in the retrace handler). An
emulator that sequences these correctly passes the NT drivers' loops.

| Path | Accesses, in order | Notes |
|---|---|---|
| Start a packet chain | node's context-switch packets written in memory; for a switch from another node: `0x18800` write (its dump offset), poll `0x10018` until bit 31 reads set, write `0x10018` = `0x7fffffff`; for a restart of the node already running: write `0` to `0x185c8`; then `0x10000` = `pktIdleCount \| (position << 12) \| 0x800` | `pCoContextSwitch`; the start word is the last write |
| Doorbell | `0x10008` = `0x400` after work is appended or a node is resumed | three routines, conditions in [graphics-engine.md](graphics-engine.md) |
| Engine interrupt (pin 25) | a load of `0x10000` whose result is discarded (`CoInterruptHandler`, `sgcomp.sys@0x17bfa`), then read `0x10018` (zero means not ours, counted as spurious); mask with `0x60000000`; write `0`; re-read `0x10018` until its masked bits differ from the value read; queue a deferred routine | the one read-after-write: the clear must be visible before the handler returns |
| Stop-event deferred routine | read `0x10000` (position in bits 31:12), or `0x185c0` when that reads 0; read `0x185c0`, `0x185c8` and, for an OpenGL node, `0x185d0`; for a stop inside a state-restore page rewrite `0x10000` with the same position | `CoProcessCobaltEvent` |
| Retrace interrupt (pin 24) | read the dword at `0xca000000`; write its complement; if bit 1 was set count a frame; in stereo also a discarded load of `vt_f2rf_lock` (`+0x1001c`), then a read-modify-write of `vt_flags` and, when `bFreeRun` is set, a second write of `vt_flags` with bit 6 cleared | no re-read of `0xca000000`; the discarded `+0x1001c` load may have side effects |
| Enable and park | `CoInitHw`: `0x10000` = `0xfffff040`, `0x10018` = 0, `0x10020` = `0x60000000`; `asStopIntr`: `vt_intr01` and `vt_intr23` = `0xffffff` | |
| Scan line poll | read `vt_xy`, bits 23:12 | `VBLANK_IS_ACTIVE` |
| Flip | write `frm_control`; poll `frm_inhwctrl` against the value written | |

**DMA into and out of system memory** (all inferred from the driver's side; no document describes the engine's bus
behaviour): the display back end reads the five tile lists and then the frame, overlay and DID data they name; the
rendering engine reads packet nodes from the pool (bank 0 memory, 16 tiles of 1 MB, named through the engine's translation
table, [packet-set.md](packet-set.md#texture-table-packets-class-11)) and reads and writes the colour, depth and texture
buffers in the graphics banks and in user memory the driver locks (`MmProbeAndLockPages`) and loads into table entries for pixel
transfers; the engine writes the 24-bit sequence and node registers the stop routine reads back and stores context-switch state at the
dump offset it is handed. The video capture and output ports have no driver in the NT 4.0 pack's display path.

## 5. Status: what must be bit-exact and what may be approximated

Checked against the disassembly (not the decompile) of the NT 4.0 5.2.4 miniport `sgcomp.sys` and display driver
`sgcodd.dll`, the Windows 2000 boot video driver `sgibvid.dll` and frame buffer miniport `sglfb.sys`, the NT 4.0 HAL
`halborg.dll` (April 1999 OEM disc 1, 142,496 bytes) and PROM 1.1005 (main module loaded at `0x1100000`). Every register
sequence on this page matches it, and the writers differ as the next table shows. All five programmers
agree on every field layout; they differ in order, waits and which optional registers they touch, which is the evidence that
the hardware accepts more than one order.

**Must be exact** (a shipped reader branches on it, polls it, or lays memory out by it):

- `id` (`+0x14`) reads `0x666` as a 32-bit load. `sgcomp.sys@0x1196f` compares the whole dword; `sgibvid.dll@0x800106cb` and
  `sglfb.sys@0x1057c` mask to the low 16 bits first; the firmware's self-test table compares the whole dword. A read of `0x666` passes all. Established.
- Access widths: 32-bit loads and stores everywhere, plus byte loads. The freeze bit is tested as a byte at `+0x10003` by
  `sgcomp.sys@0x1bd5d`, `sglfb.sys@0x10ef2`, `halborg.dll@0x80014f17` and the firmware (`1.1005@0x1131678`). The live copies
  (`+0x30008`, `+0x20004`, `+0x40002`) are byte loads only in `sgcomp.sys` (`asStopNormal`, `asStopOverlay`, `asStopDID`),
  `sglfb.sys` (`0x10d2f`, `0x10d69`, `0x10da6`) and the firmware (`1.1005@0x11316d3` to `0x11316e5`, `0x1131ccf`);
  `sgibvid.dll` (`0x80010972`) and `halborg.dll` (`0x80014f90` to `0x80014fa1`) read them as dwords. A model must answer a byte
  read with the matching byte, not fault or read as zero. Established.
- Live copies (`+0x30008` bit 0, `+0x20004` bit 0, `+0x40000` bit 16) must follow their shadow words (`+0x3000c`, `+0x20008`,
  `+0x40004`). After a shadow bit is cleared the live bit must clear within 200 ms for the drivers that stall: `sgcomp.sys`, `sgibvid.dll`
  and `sglfb.sys` poll up to 20,000 times with a 10 microsecond stall each. The NT 4.0 HAL's stop (`halborg.dll@0x80014f10`)
  is one loop of at most 20,000 dword loads of the three live words with no stall (a few milliseconds at most), and it skips
  the whole stop when the freeze bit reads set. The firmware's stop runs only when `ctrlstat` bits 29:28 read 3 and the freeze
  bit is clear (`1.1005@0x1131661`): it writes `0x20000000` to `ctrlstat` first (`0x1131547`), so on a chip that reads back
  `0x20000000` the stop and its inverted wait never run. After the firmware writes `frm_control` with bit 0 set, the live bit must read 1 or the firmware waits forever
  (`1.1005@0x1131ccf`, no time-out). When a follows-at-vblank delay is modelled it can be any value inside those bounds.
  Established as the driver contract; the hardware's own delay is unknown.
- Colour-map FIFO status (`+0x58000`) must read a low six bits above `0x30` (use `0x3f`) whenever software writes the colour
  map. `sgibvid.dll@0x80010c85` times out and prints "Setting color map" for anything else, including `0x40`. Established.
- `vt_xy` (`+0x10000`): bits 23:12 are the current line, read live; bit 31 (`FREEZE`) reads back what software set by writing
  `0x80000000` and clears when software writes 0 (`1.1005@0x1131751`, `0x1131647`, `sgcomp.sys@0x1bd5d`). Established.
- `ctrlstat` (`+0x000`): the low nibble is read by the firmware as the chip revision (a real 320 shows "Display Engine: 002");
  bit 25 must read 1 for the firmware to select the internal dot clock (`1.1005@0x1131d0a` to `0x1131d40`, written `0x30000000` only if bit 25 read
  set and no flat panel answered). Bit 25 reading 1 is inferred.
- The retrace register at `0xca000000`: bit 1 set means a frame has ended; the handler writes the bitwise complement of what
  it read (`sgcomp.sys@0x191bb` to `0x191c4`) and does not read it again. The `vt_flags` read-modify-write in that handler runs
  only in stereo, when `[device extension + 0x11c0] & 1` is set (`0x191d8` to `0x191e4`), and clears bit 6 again only when
  the free-run flag is set. That only clears the bits if a written 0 clears a bit
  and a written 1 leaves it, so the register is write-0-to-clear (inferred). The pin is Cobalt line 24 and is latched.
- Mapped ranges and the revision check: `sgcomp.sys` reads the dword at `0xc2000008` once (`0x10cb9`) and attaches only when its
  high nibble is `0xa` and its low nibble is neither 0 nor 8, so revisions `0xa0` and `0xa8` never get the SGI display driver.
  Established.
- Memory layout read by the engine: tile geometry (512 bytes by 128 lines, 64 KB per tile), the 16-bit tile-list entries
  (`PFN >> 4`, from a 512-byte aligned list whose physical address goes in `frm_control` `[31:9]`), the depth field `[14:13]`,
  and for the linear form (`frm_control` bit 1) a raster whose line pitch depends on the width register's remainder: whole
  columns times 512 bytes when the register has a remainder (the firmware at `1.1005@0x113154e`, `sglfb.sys` and `sglfb.dll`), the
  visible width in bytes when it has none (`sgibvid.dll`, whose row step is the mode width, and Linux).
  Layout established, hardware reading inferred. Per-mode register values and the visible-rectangle rule:
  [display-engine.md](display-engine.md#overlay-normal-plane-did).
- Pixel formats per depth. Three programmers pick the same hardware type for each depth: the window-table word is `3` (buffer
  mode 3, type 0, an 8-bit index) at 8 bits per pixel, `0x1b` (type 6, RGBA5) at 16 and `0x17` (type 5, RGB8) at 32. NT's display driver writes those three
  values (`bSetModeAndWarmupHardware@0x20b84`), `sglfb.sys` writes `3` and `0x17`, and Linux's `sgivwfb_set_par` stores `DBE_CMODE_I8`,
  `DBE_CMODE_RGBA5` and `DBE_CMODE_RGB8` with `DBE_BMODE_BOTH` in all 32 words (codes 0, 6 and 5 in the type field, `sgivw.h`). The
  miniport's own table `ArsenicPixelFormats` (`sgcomp.sys` data at `0x1de90`, four dwords each) pairs the same codes with the masks it
  reports to GDI: type 0 with `0xff`, type 6 with red `0xf800`, green `0x07c0`, blue `0x003e`, type 5 with red `0xff000000`, green
  `0x00ff0000`, blue `0x0000ff00`. Established (tables and stores read). Linux's frame buffer declares 16 bits per pixel
  as red 15:11, green 10:6, blue 5:1 (the same masks) and 32 bits as red 7:0, green 15:8, blue 23:16, alpha 31:24 (`sgivwfb_check_var`).
  For 16 bits NT, Windows 2000 (`sglfb.sys`) and Linux therefore agree, and a 2005 posting on the public mailing lists reports X11
  working on a real machine at depth 15 with that mode and not at 24 or 32 (the report names a 2/3-width picture, not a colour fault).
  **For 32 bits the two sources are byte reversals of each other**: NT and Windows 2000 describe a little-endian pixel word with red in
  the top byte (memory order blue-first, red last), Linux with red in the low byte (memory order red first). The `config` little-endian
  bit (`0x20`) is set by every programmer including the value Linux defines, so it does not separate them. Linux's 32-bit mode was
  reported broken in the same posting, and the NT and Windows 2000 drivers were shipped and used at 32 bits on the real machine, so the
  contract this repository gives is the NT one (red in the top byte of the word); the Linux declaration contradicts it. Inferred.
  Three further readings favour the NT order, none of them hardware evidence. (1) The Linux Cobalt frame buffer driver is a copy of
  the one for the O2's display chip: its 16-bit declaration (red 15:11, green 10:6, blue 5:1) is that driver's, and the O2 driver
  declares 32 bits as red 31:24, green 23:16, blue 15:8, alpha 7:0 (`gbefb_check_var`, Linux 2.6.23 `drivers/video/gbefb.c`, case 32). The Cobalt copy
  reverses only the 32-bit offsets. A pixel is one word with red in the top byte in both chips' specification (the GBE 1.1 specification,
  pp. 13-14, through the [crime](https://github.com/jamesbraid/crime/blob/main/devices/gbe/gbe.md) page's colour-format section). (2) The 16-bit layout is the same in all three
  programmers and is a little-endian word with red at the top, so a single "memory is little-endian words" rule (`config` bit 5, set by
  every writer including the firmware's value `0xa7`) gives red in 31:24 at 32 bits. Linux's 32-bit declaration is the one that needs a
  different rule from its own 16-bit one. (3) The same registers, tile geometry and `0x666` identity as the O2 chip (table in
  [family comparison](family-comparison.md)) fit the wider design. Inferred (reasoned; the 32-bit Linux mode was also reported broken).
  A fourth reading is a shipped writer rather than a likeness. **The Windows 2000 frame buffer pair draws the 32-bit screen by CPU stores that GDI composes under the miniport's masks.**
  `sglfb.sys` reports 32 bits per pixel with red `0xff000000`, green `0x00ff0000`, blue `0x0000ff00` (the mode builder at `sglfb.sys@0x10a8e` stores them at `0x10c93`, `0x10c9a` and `0x10ca1`, in the mode records at offsets `0x34` to `0x3c`),
  and `sglfb.dll` makes a palette with those bit fields (the function at `sglfb.dll@0x67e20a84` passes them to `EngCreatePalette`, called at `0x67e20b61` after argument pushes from `0x67e20b52`; the masks come from the record that `sglfb.dll@0x67e21288` fills, copied at `0x67e2138b`, and the link from that record to the call is not traced) and creates the screen as a GDI bitmap of format 32 bits per pixel over the mapped frame buffer, its line delta the miniport's stride
  (`sglfb.dll@0x67e20876`, the function that calls `EngCreateBitmap` with the frame buffer pointer; it takes the stride and format, not the masks). That driver has no drawing routine of its own (its 29 functions are mode, surface, palette, dither and cursor-colour set-up), so GDI's own software renderer writes red
  into bits 31:24 of each little-endian dword of the very memory `frm_control` points at, with `config` bit 5 set (value `0xa5`). Whatever the chip does with that dword, the shipped Windows 2000 product expected red in the top byte at 32 bits,
  with no engine in between, which is the NT order and not Linux's. Established for the driver's expectation; inferred for the hardware, because no report says the colours were right on a real machine.
  `LENDIAN` (`config` bit 5): every writer sets it (`0xe5` NT, `0xa5` and `0xad` the Windows 2000 frame buffer miniport, `0xad` and `0xac` its boot video driver, `0xa7` the firmware and Linux's definition: [display-engine.md](display-engine.md#general-block)) and none clears it, so no shipped software depends on the cleared state; the table of the O2's chip says
  nothing about it. What would make the whole row established: the Arsenic specification, a screenshot of Windows 2000 setup or the desktop at 32 bits on a real 320 or 540, or an engine-side read of a screen pixel whose bytes software then uses.
- 15-bit to 8-bit expansion at scan-out: no shipped software, document or public driver states it (routes tried: the palette and gamma
  set-up of both NT drivers and the Windows 2000 pair, the Linux driver, the window-table type codes). Linux loads an identity
  gamma map and an identity colour map at every depth, NT loads colour-map bank 0 (a 256-entry palette) only at 8 bits per pixel and a
  3-3-2 ramp into entries `0x1101` to `0x11ff` at every depth, and neither touches the gamma map except from the registry or the
  private escape. Two things the drivers do expect point at bit replication: the ramp written for entries `0x1101` to `0x11ff` widens each 3-bit
  component to 8 bits by replication, and the display driver widens a 16-bit colour key by replicating the top bits
  (`k5 << 3 | k5 >> 2`, [colour key](2d-blit-video.md#colour-key)). Neither is the scan-out expansion. **Inferred, from the sibling chip:** the GBE 1.1
  specification (p. 17 and its diagram 1 on p. 18, read in the crime repository's GBE page) states that the O2 display chip expands 2-, 3-, 4- and 5-bit
  components to eight bits by bit replication before the colour map and gamma stages (a 5-bit component becomes bits 4:0 then bits 4:2). The
  Arsenic registers match the GBE's offset for offset ([family comparison](family-comparison.md)), but which GBE revision it is, if any, is not
  known, and the 16-bit type here is the RGBA5 code that Linux names and the specification's diagram does not draw, so this is a reading by analogy.
  No shipped Cobalt software or document states the expansion. Emulator choice: replicate the top bits (white `0xfffe` shows `0xffffff`; the same rule at 3 and 4 bits). A
  guest cannot tell the difference except by reading the screen back pixel by pixel from outside.
- DDC and flat-panel I2C: only if a monitor or panel is to be emulated. Bit 0 is SDA and bit 1 SCL, a 1 pulls the line low and
  a read returns 1 while the line is low. With no device both lines read 0; the NT driver then falls back to its mode table
  and the firmware to 1024 by 768 at 75 Hz. Established.

**May be approximated** (nothing shipped reads the difference):

- The PLL: `dotclock` fields are write-only in effect. No lock bit is read and every wait is a plain delay (`sgcomp.sys@0x1bc13`
  to `0x1bc8d`, `sgibvid.dll@0x800109e5`). A model can derive the refresh rate from the totals and the clock, or ignore the
  clock and use the mode's nominal refresh.
- Scan-out pacing: only the line number (`vt_xy`), the vertical-blank window and the retrace interrupt are observed. They need
  a monotonic line counter that wraps at the vertical total and an interrupt once per frame; the exact horizontal timing,
  the hsync, vsync and blank windows, `did_start_xy`, `crs_start_xy`, `vc_start_xy` and the pixel-enable windows are not read
  back by any shipped software. `sgibvid.dll` writes `0xffffffff` to the last three (`0x80010b36`).
- Colour map, gamma and the 10-bit gamma map: store and return what was written; their effect is display-only.
- Hardware cursor: `sgcodd.dll` programs it (`vMovePointer@0x282a0`, `bCopyColorPointerIntoHardware@0x293ac`, the set-pointer
  path at `0x28f6b`); a replacement driver can draw its pointer in software. Every other writer only switches it off:
  `sgibvid.dll`, `sglfb.sys` and `halborg.dll` write `+0x70004` = 0 (`0x80010bcc`, `0x10f33`, `0x80015043`), and the HAL's stop
  also clears bit 0 of it with a read-modify-write (`0x80014fb7`). The firmware writes the colours (`+0x70008`, `+0x7000c`),
  position 0 and the glyph at `+0x78000`, then control 0 (`1.1005@0x11318cb`). `sgcodd.dll`'s order varies: parking writes the
  position then control (`0x282ce`), showing writes control 1 then the position (`0x283a2`, `0x283d8`), and the set-pointer path
  writes the position then control 1 (`0x28f6b`). A model that stores words and honours control bit 0 satisfies all of them;
  scanning the 32 by 32 two-bit glyph is from the O2's layout.
- The scanline interrupt registers (`+0x10020`, `+0x10024`): the drivers park them at `0xffffff` (`asStopIntr`,
  `sgibvid.dll@0x80010922`), but the SGI miniport then arms them in `CoSetMode@0x1a293` through `asSetInterrupt@0x1c378`:
  interrupt 0 at the screen height less an allowance less one (the store is at `0x1a312`, the call at `0x1a318`) and interrupt 1 at the
  height plus one, plus two when mode flag `0x1000` (the flat-panel timing) is set (call `0x1a338`). The allowance is
  `(fields_sec / 1000) * vtotal * asPreblankInterval / 1,000,000` in integers, with `asPreblankInterval` the constant 300
  (`0x14715`, never written again): 9 lines for the built-in 640 by 480 record at 59.94 Hz, so the lines are 470 and 481; the other
  records of the built-in table (`0x1d4a0`) give, for example, 588 and 601 for 800 by 600 at 60.3 Hz, 753 and 769 for 1024 by 768 at 60 Hz and
  1004 and 1025 for 1280 by 1024 at 60 Hz. Established (the whole of both routines and the table were read).
  The two interrupts are not handled by a routine of their own. Both arrive through the retrace latch on pin 24, and
  `CoVRetraceHandler@0x191ab` queues the whole latch word, not only the frame-end bit it counts: it takes a record from the free list
  (`CoAllocIdleEvent@0x17ce1`), stores the word in it, links it behind the pending records and queues the deferred routine
  (`CoDPC@0x18314`, which calls `CoProcessRetraceEvent@0x17dae` for a retrace record). If a record is already pending when
  another interrupt arrives, only a counter grows and the new word is dropped. The handler itself counts a frame when bit 1 is set: always in a mono mode, and in a stereo mode only on the fields where the low bit of `StereoField` is 1. The deferred routine tests bit 0, and bit 1 only when bit 0 is clear (a word with both set gets the bit 0 work alone, apart from the wake-up described under bit 1):
  - Bit 0: nothing happens while the byte `SwapbufCopyPending` (`+0x100` of the device extension) is nonzero. Otherwise read the live line (`asGetScanline@0x1c3f8`, bits 23:12 of
    `+0x10000`) and release the held chunks (`CoMoveChunksFromRetraceToSerializedQueue@0x17d12`) only when the line is at or above
    interrupt 0's line (`asPreblankScanline`) and below the height less `cmcfrtsqOverhead` (the constant 3, `0x1de84`), which is 477 at
    640 by 480; with stereo on the line is not tested. Established.
  - Bit 1: the frame-end work: in a mono mode only while `SwapbufCopyPending` is nonzero, and in a stereo mode on every such word, flip the display tile list and clear
    `SwapbufCopyPending` (the Windows swap pages cover the rest of the swap; stereo clears it on one field parity only). When the word has bit 1 set and `pEventWaitVBlank` (`+0xc18`) is nonzero, the routine then
    signals that event and zeroes the pointer; the one path that skips this is bit 0 with `SwapbufCopyPending` set. Established for the tests, inferred for what each flip step does.
  So a model that raises only a once-per-frame interrupt with bit 1 never releases a held swap copy, and one that raises bit 0 while the
  line is outside the window, or before the previous release has run, releases nothing. That the two bits are the latches of scan-line
  interrupts 0 and 1 is inferred from the order and positions of the two lines: no shipped code names the source of a bit. The firmware's later hand-over routine parks both
  (`1.1005@0x1108040`) and then writes `0x1fff` to `+0x10020` (`0x11083d8`).
- The self-test masks of the firmware (`prom-init.md`) matter only for a model that is to pass the firmware's register
  walk; a failed display test does not stop the boot.
- Reset values: unknown for every register, and nothing reads a register before writing it except `id`, the low nibble of
  `ctrlstat` and `+0x1c`, so any starting state with `FREEZE` clear and the live bits clear is acceptable.

**The five boot-time writers differ.** What each programmer writes, from the disassembly. A model that gives the same result for
all of them has the right contract; one that insists on the SGI miniport's order fails the others.

| Step | SGI 5.2.4 miniport | Windows 2000 `sgibvid.dll` | Windows 2000 `sglfb.sys` | NT 4.0 HAL `halborg.dll` | PROM 1.1005 |
|---|---|---|---|---|---|
| `ctrlstat` | `0x30000000` last | `0x30000000` first (`0x800109cc`), never again | `0x30000000` last (`0x111a1`) | not written, except `\|= 0x04000000` with a panel (`0x80015141`) | `0x20000000` first; `0x30000000` last only if bit 25 read set and no panel |
| PLL | clear `RUN`, 40 ms, `0x4101`, 40 ms, `RUN`, 1 s, `0x4101`, 100 ms, then value, 40 ms, `RUN`, 200 ms | clear `RUN`, 20 ms, value with `RUN`, 20 ms | same as `sgibvid.dll`, and the same value written again after the tile registers, followed by an 11 ms stall (`0x110f5`, stall `0x2af8` microseconds) | clear bits above 15 (`0x80015166`), value with `RUN` in one write, no waits (`0x800153a3`) | value with `RUN` in one write, then 11 ms |
| `config` | `0xe5`, `0xe7`, plus `0x08`, bit 0 cleared with a panel and set again by mode flag `0x2000` (`0x1bcd5`) | `0xad`, `0xac` with a panel; reads `+0x10004` back and discards it (`0x80010b9d`) | `0xa5`, `0xad` with a panel | `0xa7`, then \|`0x08` | `0xa7` (`0xaf` with a panel) |
| `vt_flags` | 4 for hsync flag, 1 for vsync flag (`0x40` then 0 before) | 5 if the hsync flag is set, else 0 | 0 | 0 (`0x8001516d`, `0x8001528a`) | not written |
| `did`/`crs`/`vc` start | computed | `0xffffffff` | computed | `did` and `vc` computed, `crs_start_xy` not written | computed |
| `frm_size_tile` | whole columns, remainder in 32-byte units | width rounded up to whole tile columns, remainder 0 | whole columns plus remainder, depth field | from a precomputed word | whole columns, remainder |
| `ovr_width_tile` | full width then pulse | 0 | full width, then `0x2000`, then 0 | 0 then pulsed | `0x2000` then 0 |
| `frm_control` | tile list \| 1 | base \| 3 | `GraphicsMemory` base, low bits masked, \| 3 | base \| 3 | base \| 3 |
| Stop wait sense | waits for the live bit to clear | waits to clear | waits to clear | waits to clear, no stall, skipped when frozen | waits for the live bits to read **1**, so with a real stop it times out after 100 ms; runs only if `ctrlstat` bits 29:28 read 3 and the freeze bit is clear |
| `mode_regs` | not written | 32 words of 3 | word 0: 8 bpp 3, 32 bpp `0x17`, 16 bpp `0xf` (unreachable) | 32 words of 3 | 32 words of 3 (graphics console) |
| Colour map | wait before every 32nd entry | 16 entries, wait before each | wait before every 32nd entry | two words (`0xff00`, `0xffffff00`) at `+0x50000`, no FIFO wait (`0x80015059`) | two words zero, wait before each |

Binary addresses in the table: `sgcomp.sys@0x1bbcc` (`asSetConfigAndTiming`), `sgibvid.dll@0x800109b6`, `sglfb.sys@0x10de6`,
`halborg.dll@0x80014f10` to `0x80015511`, `1.1005@0x1131949`. All are established readings of whole routines. What the hardware
does with each difference is inferred.

Display firmware context: the PROM's legacy BIOS placement is described in
[the chips firmware console-path page](https://github.com/jamesbraid/chips/blob/main/software/firmware/visws/prom-console-path.md).
The 1.1005 image carries the strings "Enable VGA Mode" (a boot-menu entry) and "Monitor, Mini DB15 VGA with DDC2B Control" (a
device name table entry), neither of which touches the display back end's registers.

Still unknown, with the route tried: reset values (no shipped software reads one to learn it); what `ctrlstat` bit 25
means and when it reads set; what `RUN` going low does to scan-out (the NT 4.0 HAL clears it with one write and sets it with the
next, with no wait); the exact live-copy delay; what the hardware does with Linux's layout (line length equal to the visible width) for a width that is not a multiple of 512 bytes;
the write semantics of `0xca000000` beyond the inference above. [questions/open-questions.md](../../questions/open-questions.md)
lists each with what would settle it.

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | [Registers a frame-buffer driver needs](#1-registers-a-frame-buffer-driver-needs) |
| reset values | Unknown for every register; no shipped software reads one before writing it except `id`, the low nibble of `ctrlstat` and `+0x1c` ([approximations](#5-status-what-must-be-bit-exact-and-what-may-be-approximated)). The Arsenic specification would settle them |
| bring-up sequence | Inferred (driver code): the [mode set order](#1-registers-a-frame-buffer-driver-needs) and [the five boot-time writers](#5-status-what-must-be-bit-exact-and-what-may-be-approximated) |
| interrupts | [Vectors and lines](#2-what-sgcomp-and-sgcodd-need-from-the-hal-and-the-nt-driver-model), [retrace latch and scan-line registers](#5-status-what-must-be-bit-exact-and-what-may-be-approximated) |
| DMA and descriptor formats | Tile lists and linear fetch ([registers](#1-registers-a-frame-buffer-driver-needs), [hot paths](#4-hot-paths)) |
| byte order | [Pixel formats per depth](#5-status-what-must-be-bit-exact-and-what-may-be-approximated): inferred red in the top byte at 32 bits |
| error behaviour | No path of these drivers reads an error register of the display back end; a failed ID or claim means no attach, and too few memory banks a bug check ([section 2](#2-what-sgcomp-and-sgcodd-need-from-the-hal-and-the-nt-driver-model)) |
| timing and ordering | [Hot paths](#4-hot-paths) and the live-copy waits in [section 5](#5-status-what-must-be-bit-exact-and-what-may-be-approximated) |
| revision differences | Cobalt CPU block revision `0xa1` to `0xaf` except `0xa8` is accepted by SGI's miniport ([section 5](#5-status-what-must-be-bit-exact-and-what-may-be-approximated)) |
| software expectations | This whole page |
| pixel formats and arithmetic | [Window table values and expansion](#5-status-what-must-be-bit-exact-and-what-may-be-approximated) |
| algorithms | The [pixel clock formula](#1-registers-a-frame-buffer-driver-needs) and the scan-line allowance in [section 5](#5-status-what-must-be-bit-exact-and-what-may-be-approximated) |
| errata and driver workarounds | The one-second dot-clock restart and the colour-map waits ([registers](#1-registers-a-frame-buffer-driver-needs)) |
| board wiring | [Panel and monitor buses](#1-registers-a-frame-buffer-driver-needs), [interrupt lines](#2-what-sgcomp-and-sgcodd-need-from-the-hal-and-the-nt-driver-model) |

Checklist: complete

## Cold read

Last read at 6dfcf2f60bc1 on 2026-12-28: 10 gaps fixed, 8 hardware-only listed below.

- Reset values of every register (the Arsenic specification, or a dump taken before the PROM runs).
- What `ctrlstat` bit 25 is and when it reads set (the Arsenic specification).
- What clearing `RUN` does to scan-out, and why the NT miniport restarts the dot clock after one second (the Arsenic specification).
- How long a live word takes to follow its shadow (a capture from a real machine).
- Whether the display takes 32-bit pixels with red in the top byte, and how 15-bit components widen (the Arsenic specification, or a 32-bit desktop seen on a 320 or 540).
- How the hardware fetches a linear buffer whose line is not a multiple of 512 bytes (the specification).
- The write semantics of the register at `0xca000000` and what its bits above 1 report (the specification).
- Whether the display fetch sees the processor's cached and write-combined stores without a flush (the Cobalt memory controller's specification).

