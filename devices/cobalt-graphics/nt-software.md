# Software that drives the Cobalt graphics: Windows NT driver set and Linux

What each shipped or public piece of software programs, and what that says an emulator must provide. Back to the
[overview](README.md); registers are in [display-engine.md](display-engine.md) and
[graphics-engine.md](graphics-engine.md).

This is the software side of the SGI 320 and 540 Visual Workstation ("VisWS") graphics: the NT miniport `sgcomp.sys`,
the GDI display driver `sgcodd.dll`, the OpenGL installable client driver (ICD) `sgcoicd.dll`, and Linux's `sgivwfb`.

## The SGI Cobalt Graphics driver 5.2.4 (NT 4.0)

The package is patch SG0020054, dated 12 December 2001, for NT Workstation 4.0 on SGI versions 1.0 and 1.1 of the
320 and 540. Its release note lists the fixes in this version: the bounding-box test of a display list overflowed
for coordinates above 2 to the 24th, a point light above a plane lit the plane below it (a sign error), and RGB textures
wider than 640 pixels were corrupted when loaded into texture memory. It supersedes 4.1.2 to 4.1.4 and 5.2.1 to 5.2.3,
and an earlier "MR software 1.8". A Windows 2000 build with the same version number ships separately (different binaries: `sgcomp.sys` 65,808 bytes against 62,992,
`sgcodd.dll` 339,040 against 299,696, `sgcoicd.dll` 1,120,336 against 1,069,328); the NT 4.0 build is the one read in full, and the
Windows 2000 display driver's OpenGL escape table was read and matches it. Inferred (release note); the file list and sizes are established (read from the package).

| File | What it is | Grade |
|---|---|---|
| `sgcomp.sys` (62 992 bytes, linker timestamp 13 Dec 2001) | kernel-mode graphics driver. Imports `VIDEOPRT.SYS`, `ntoskrnl.exe` and `HAL.dll`. It does the mapping, the interrupt handlers, the scheduler and the display back-end programming | established (imports), inferred (behaviour) |
| `sgcodd.dll` (299 696) | GDI display driver (`WIN32K.SYS` imports: `EngBitBlt`, `EngCopyBits`, `EngStretchBlt`, `EngCreateDeviceSurface`, `WNDOBJ_*`, `EngDeviceIoControl`, ...). Names the commands it sends to the kernel driver: see below | established (imports and names) |
| `sgcoicd.dll` (1 069 328) | OpenGL 1.1 installable client driver. Exports the standard `Drv*` ICD entry points (`DrvCreateContext`, `DrvSetContext`, `DrvSwapLayerBuffers`, `DrvDescribeLayerPlane`, layer palette calls, `DrvShareLists`, `DrvGetProcAddress`, `DrvValidateVersion`; [six of them are read below](#the-drv-entry-points)). Advertises the WGL extensions `make_current_read`, `pbuffer`, `pixel_format` and `swap_interval`, plus the SGIX pbuffer and instruments extensions (`glStartInstrumentsSGIX`, `glReadInstrumentsSGIX`, ...) | established (exports and strings) |
| `sgcotab.cpl` (94 992) | the extra Display Properties tabs (colour, graphics, stereo, power) | established (existence) |
| `sgiFP.dll` (7 440) | flat-panel library: brightness, power save, gamma ramp, EDID get and set, a sensor interface (`sgiFP_*`, `edidAPI_*`); every call is an escape to the miniport's I2C request, read in full in three builds ([display-engine.md](display-engine.md#i2c-and-the-flat-panel)) | established |
| `sssgipwr.scr` | screen saver that powers the display down | inferred (its name and its escape imports) |

The driver ships with its symbol files (`.dbg` and `.pdb`, built with Microsoft C 12.00), so the function and variable
names quoted in these pages are the vendor's own.

### Startup and platform dependencies

`DriverEntry` first asks the HAL for system information through the HAL dispatch table, class `0x8100001`, 16 bytes
back. If the answer is not success it prints "cobalt: Not an SGI HAL" and does not attach. So the NT HAL on these
machines is SGI's, and answers a query no stock HAL answers. What it returns is read in the HAL: three cache-flush
routine pointers and the cache-operation-invalidate flag ([nt-hal.md](https://github.com/jamesbraid/chips/blob/main/software/visws/nt-hal.md#the-sgi-specific-hal-interface)). Inferred (the HAL's side is described in chips; the driver's use is from the driver).

`CobaltFindAdapter` (which runs only for system I/O bus number 0) then reads the chip revision at
`0xc2000008` (accepted if the high nibble is `0xa` and the low nibble is neither 0 nor 8) and stores it, and, when `PsGetVersion` reports a
major version above 4 (Windows 2000 and later, not NT 4.0), claims `0xd0000000` to `0xd008001f` with `IoAssignResources`. It reads the
revision through an eight-byte mapping of `0xc2000008` (`push 8` before `MmMapIoSpace`); the Cobalt CPU block that holds it is described in
[the Cobalt page](https://github.com/jamesbraid/chips/blob/main/devices/cobalt/README.md#cpu-block-revision-and-system-timer-established) of the chips repository. The revision
names the chip set as "Cobalt Graphics ChipSet A0" to "AF" in the registry's `HardwareInformation.ChipType`. The
adapter string is "Cobalt Graphics", the DAC "Cobalt Graphics Backend". Inferred (driver behaviour).

`CobaltInitialize` runs once (it counts calls and returns the first status after that) and does, in order: reads the
memory-bank list; maps the engine window `0xc8000000` and the display back end `0xd0000000`; reads the ID at `+0x14`
and, if it is `0x666`, maps `0xca000000` and `0xc0000020`; probes the flat panel over I2C; reads registry values;
sets up the tile and packet pools; connects both interrupts; and finally programs the display back end's mode.

### Memory banks (the UMA carve-out)

The driver does not size memory itself. It reads, from the control key `SGICtrl\Memory` under the system's `Control`
tree, the values `NumberOfBanks` and `BankSize00` to `BankSize31` and `BankAddr00` to `BankAddr31` (up to 32 banks). If
fewer than two are present it prints "GRAPHICS: no preallocated memory" through the HAL's display routine and bug-checks
(`0x5a`); a second start-up check prints "not enough preallocated memory" and bug-checks too ([completion points](../../software/windows/icd-completion-points.md#4-a-slow-engine) lists both; its condition is not recorded here). The list is not the loader's own: the HAL builds it from the loader block's graphics-memory descriptors (type `0x16`) and
publishes it under `SGICtrl\Memory` (`HalpSpliceGfxMemory` and `HalpAddGbeDisplayToRegistry`, read in
[the boot path](https://github.com/jamesbraid/chips/blob/main/software/firmware/visws/boot-path.md) and [the HAL page](https://github.com/jamesbraid/chips/blob/main/software/visws/nt-hal.md#boot-display-and-graphics-memory) of the chips repository,
which also give the 4 MiB alignment rule and the "You need an updated PROM!" fallback). The graphics memory is
carved out of RAM ahead of the OS, as it is for Linux. The extent is a static split, as the trade
press says. The profile the user picks is kept in the HAL's environment variable `cogfxmem`: video IOCTL `0x232094`
(`VIDEO_SET_MEMUSE`, a bank count of at most 12 and a byte count per bank) turns the byte counts into 4 KB page counts, formats
`count,pages,pages,...` and calls `HalSetEnvironmentVariable("cogfxmem", ...)`, logging an error when that fails. Established for the IOCTL routine (read in the typed decompile).
At the next boot the PROM's `gfxmem_alloc` parses the variable and carves the graphics descriptors; without a usable
value it takes 4 MiB and 8 MiB. The chips repository reads that routine in full for both PROM images
([memory controller and graphics memory](https://github.com/jamesbraid/chips/blob/main/software/firmware/visws/boot-path.md#memory-controller-and-graphics-memory)). Established there.

### What is programmed where

| Step | Registers | Page |
|---|---|---|
| Mode set (`CoSetMode` to `asSetConfigAndTiming`, `asStartFrm`) | display back end `0x04`, `0x18`, `0x10004`..`0x1004c`, `0x20000`, `0x30000`..`0x3000c`, `0x40004`, `0x0` | [display-engine.md](display-engine.md) |
| Stop (`asStopAll`) | `0x10020`, `0x10024` set to `0xffffff`, then clear DMA enables of normal plane, overlay and DID, waiting for each live copy | same |
| Palette | `0x50000` colour map with FIFO at `0x58000` | same |
| Flip | rewrite tile lists, then `0x3000c` | same |
| Power (DPMS) | `0x10018` bits 1 and 3 | same |
| Gamma | `0x60000` and `0x68000` | same |
| Context switch and kick | engine `0x10000`, `0x10008` | [graphics-engine.md](graphics-engine.md) |
| Interrupts | engine `0x10018`, `0x10020`; retrace `0xca000000` | same |

The miniport does not program the hardware cursor, the video capture block or the system clock PLL at `+0x0c`. It does write
the gamma maps (`+0x60000` and `+0x68000`, from the `GammaData` registry value and from video IOCTL `0x23208c`), and the display driver programs the
hardware cursor block and the overlay fetch ([display-engine.md](display-engine.md#colour-map-gamma-cursor-video-capture)); a pointer that does not fit the
hardware cursor is drawn in software in the overlay plane.

### Commands from the display driver and the ICD

`sgcodd.dll` carries the names of the commands it sends to the miniport: `CO_CMD_CREATECONTEXT`,
`DELETECONTEXT`, `RELEASECONTEXT`, `SETCONTEXT`, `FIRSTSETCONTEXT`, `FINISH`, `CLEARBUFFER`, `KICKSCHEDULER`, `PIXELDMA`,
`PIXELDMA_CLEANUP`, `CACHEOP`, `SETUP_SCR2SCR`, `CREATE_BUFFER`, `FREE_BUFFERS`, `BIND_BUFFERS`, `UNBIND_BUFFERS`,
`SWAPBUFFERS`, `CREATE_PBUFFER`, `DELETE_PBUFFER`, `PIXELFORMATEXTDESCRIBE`, `GET_GAMMA`, `SET_GAMMA`, `WAIT_FOR_HARDWARE`,
`ALLOC_PACKET_BUFFER`, `FREE_PACKET_BUFFER`, `SHARELISTS`, `DESCRIBELAYERPLANE`, `SETLAYERPALETTEENTRIES`; the texture
table commands `CO_CREATE_TEXTLBPKT`, `CO_FREE_TEXTLBPKT` and `CO_SET_READY_TEXTLBPKT`; and an `OPENGL_GETINFO` query.
Each is a video IOCTL in the `0x23xxxx` range of the video device type that `CobaltStartIO` in `sgcomp.sys` dispatches
(base code `0x230400`; others include `0x230478` and `0x23206c`). The OpenGL driver does not call the kernel
driver: its import list has `ExtEscape` from GDI and no `DeviceIoControl`, so it goes through the display driver. Established for the names; inferred for the path, from the call sites read.

Reading the names together, the OpenGL driver asks for a packet buffer mapped into its process
(`ALLOC_PACKET_BUFFER`), fills it with packets itself, and then asks the kernel to run it (`KICKSCHEDULER`,
`FINISH`, `WAIT_FOR_HARDWARE`). The call sites and the miniport's pool mapping are read since: see [the command path](../../software/windows/nt-opengl-icd.md#command-dma-in-one-place). Inferred there (the call sites and the pool mapping are read; the reading above is from the names).

### The OpenGL driver

`sgcoicd.dll` is mostly a software OpenGL front end: its 8 672 symbols include the `__glim_` (immediate mode), `__gllc_`
(display-list compile) and `__glle_` (display-list execute) families for every OpenGL 1.1 call, the span unpack and
pack routines for pixel transfer, and 15 texture storage formats (`Luminance8`, `LuminanceAlpha8`, `RGB8`, `RGB332`,
`XRGB1555`, `RGB565`, `RGBA8`, `RGBA4`, `ARGB4`, `RGBA5551`, `ARGB1555`, `Alpha8`, `Intensity8`, `ColorIndex8`,
`ColorIndex16`). The generic loops `__glDrawVertexes_*` contain no packet writes: they test clip codes, clip on the host and call the
context's render procedure, and the Cobalt render, begin and fill routines (`__glCo*`, 572 symbols) then send **vertices
and per-vertex attributes** to the engine, not triangle set-up ([packet-set.md](packet-set.md),
[draw-and-buffers.md](draw-and-buffers.md)). The host does not compute edge and attribute slopes:
`__glGenerateSetup` has no code in this build (only unreferenced static constants such as the "MMX q bias"), none of the
52 header values the driver emits carries slopes or edge coefficients, and the white paper lists rasteriser set-up and
attribute interpolation set-up among the engine's functions. Inferred. What the host still does is transform, clip and,
optionally, light; see [draw-and-buffers.md](draw-and-buffers.md#who-does-what).

#### The `Drv*` entry points

Six of the entry points `opengl32` calls, read in four builds of `sgcoicd.dll`: NT 4.0 5.2.4, Windows 2000 5.2.4, the
April 1999 NT 4.0 disc's (1999) and the Windows 2000 Supplemental Software Kit 5.1's (SSK); each entry ends with the
files it was read from. Addresses are each image's own, at base `0x69000000`. Each failure goes through one routine (`0x69013c3e` NT 4.0, `0x69015c65` Windows 2000,
`0x690160b0` 1999, `0x69015c35` SSK) that logs the call's name and calls `SetLastError` with `0xc0070000` OR'd with the
Win32 code. Established.

- **`DrvCreateContext(hdc)`** (NT 4.0 `0x6901567c`, Windows 2000 `0x690173dd`, 1999 `0x69017e10`, SSK `0x690173ad`)
  calls `DrvCreateLayerContext` with plane 0 (at `0x69015453`, `0x690171ed`, `0x69017b90` and `0x690171bd` in the same
  order) and returns its handle, so the context is on the main plane
  ([what that builds](../../software/windows/nt-opengl-icd.md#entry-points)). Established. Read in `nt4-5.2.4/sgcoicd.dll`, `w2k-5.2.4/sgcoicd.dll`,
  `oem-1999-04/sgcoicd.dll`, `ssk-5.1/sgcoicd.dll`.
- **`DrvValidateVersion(version)`** (NT 4.0 `0x69015826`, Windows 2000 `0x69017598`, 1999 `0x69017fa0`, SSK `0x69017568`)
  returns 1 when `version` is 2 and 0 otherwise; Windows 2000's `opengl32` calls it (at `0x69528f4b`) with the display
  driver's `DriverVersion` and refuses the ICD on 0. Established. Read in `nt4-5.2.4/sgcoicd.dll`, `w2k-5.2.4/sgcoicd.dll`,
  `oem-1999-04/sgcoicd.dll`, `ssk-5.1/sgcoicd.dll`.
- **`DrvGetProcAddress(name)`** (NT 4.0 `0x6901581a`, Windows 2000 `0x6901758c`, 1999 `0x69017f90`, SSK `0x6901755c`)
  returns 0 with error 6 when the thread has no current context. Otherwise it compares `name` against a table of
  name and address pairs: 125 entries (one name twice) in the 5.2.4 and SSK builds, including the `wgl` extension calls;
  88 in 1999, which has no `glTexImage3DEXT` group and no ARB multitexture. A miss goes to a second table of ten, the
  buffer-region calls (`glNewBufferRegion` and the rest, with `KTX` aliases); a miss there returns 0. Established. Read in `nt4-5.2.4/sgcoicd.dll`, `w2k-5.2.4/sgcoicd.dll`,
  `oem-1999-04/sgcoicd.dll`, `ssk-5.1/sgcoicd.dll`.
- **`DrvDescribeLayerPlane(hdc, format, plane, bytes, descriptor)`** (NT 4.0 `0x69015360`, Windows 2000 `0x69017180`,
  1999 `0x69017b10`, SSK `0x69017150`) returns 0 with error `0x7d0` when `format` or `plane` is 0. Otherwise it sends
  escape `0x47` ([DESCRIBELAYERPLANE](../../software/windows/opengl-escapes.md#the-table)) with `format` at `+0x18` and
  `plane` at `+0x1c`, and when the escape returns a positive value copies up to `bytes` (and no more than the size the
  reply gives, preset to `0x20`) of the `LAYERPLANEDESCRIPTOR` out and returns 1. If the thread's context has no DC
  recorded, it borrows `hdc` for the call. Established. Read in `nt4-5.2.4/sgcoicd.dll`, `w2k-5.2.4/sgcoicd.dll`,
  `oem-1999-04/sgcoicd.dll`, `ssk-5.1/sgcoicd.dll`.
- **`DrvSwapLayerBuffers(hdc, planes)`** (NT 4.0 `0x690157f6`, Windows 2000 `0x69017511`, SSK `0x690174e1`; the 1999
  build does not export it). The NT 4.0 build ignores `hdc`: it swaps the window of the thread's current context,
  marking each context on the window record as having a swap pending and calling the record's swap routine with
  `planes`, and returns that routine's result, or 0 with no current context or no window record. The Windows 2000 and SSK builds find the
  window from `WindowFromDC(hdc)` and call `GdiSwapBuffers` after a swap that returns 1
  ([swap path](../../software/windows/w2k-swap-path.md#the-opengl-drivers-two-swap-exports)). The 1999 build swaps from
  `glFinish` (`0x6906aed0`) when called from within `0x100` bytes of `opengl32`'s `wglSwapBuffers`, as the NT 4.0 build
  also does. Established. Read in `nt4-5.2.4/sgcoicd.dll`, `w2k-5.2.4/sgcoicd.dll`,
  `oem-1999-04/sgcoicd.dll`, `ssk-5.1/sgcoicd.dll`.
- **`DrvShareLists(source, destination)`** (NT 4.0 `0x690151e4`, Windows 2000 `0x69017094`, 1999 `0x69017960`, SSK
  `0x69017064`) takes two driver context handles and returns 0 with error 6 if either is unknown. For two different
  contexts it calls the source's share method (NT 4.0 `0x6901b494`, Windows 2000 `0x6901c638`, 1999 `0x6901e040`, SSK
  `0x6901c602`). The method first makes the destination drop its own texture object names and share lock and take the source's, then
  sends escape `0x46` ([SHARELISTS](../../software/windows/opengl-escapes.md#the-table)) with the two handles, then does
  the same for the display list state. A failed escape returns 0 with error `0x57`, with the textures already shared.
  In NT 4.0 the context holds the texture names at `+0x359c` (what `glGenTextures`, `0x6909646e`, reads), the lock at
  `+0x352c`, and the display list names at `+0x2aac` (what `glGenLists`, `0x690a4de8`, reads) with a second record at
  `+0x2aa8`; all are reference counted. Established.
  The same handle twice is a private query: the call records the context's own record in a global and returns 1.
  `wglMakeCurrentReadSGI` uses it to turn an application's `HGLRC` into that record, by calling `opengl32`'s
  `wglShareLists(h, h)` and reading the global back (NT 4.0 helper `0x69015e12`, global `0x690fae0c`). All four builds
  have the pair. Established. Read in `nt4-5.2.4/sgcoicd.dll`, `w2k-5.2.4/sgcoicd.dll`,
  `oem-1999-04/sgcoicd.dll`, `ssk-5.1/sgcoicd.dll`.

The datasheet lists "Direct X, GDI" next to the OpenGL driver (and OpenGL 1.2; the driver reports 1.1.5.24, see [the expectations page](../../software/windows/opengl-expectations.md)); the OpenGL driver contains `DDERR_*` strings.
The DirectDraw calls the display driver accelerates are read in [2d-blit-video.md](2d-blit-video.md#6-directdraw-overlay-and-video). The display driver offers no Direct3D acceleration: `DrvGetDirectDrawInfo` (NT 4.0 `0x1f4c9`, Windows 2000 `0x1f3be`, 1999 `0x22b00`) fills the capability and memory fields of `DD_HALINFO` and writes nothing past the surface capabilities, where the Direct3D and driver-info callback pointers would go, and none of the three builds contains a `D3D` string. Inferred (the field layout is from the public driver kit, not rechecked against its header). So Direct3D on these drivers runs in Microsoft's software.

## Linux: `sgivwfb`

Linux has a frame buffer driver, `drivers/video/sgivwfb.c`, written by SGI (Jeffrey Newquist, 1999), and the platform
code in `arch/x86/kernel/visws_quirks.c` and `arch/x86/pci/visws.c`. It is the only open driver and uses only the
display back end. It does not use the rendering engine: the Linux 3D acceleration SGI demonstrated in 1999
was never published (SGI engineers' Usenet posts, 2004). Inferred (trade press).

- Reserves the top 8 MB of RAM (`sgivwfb_mem_phys = mem_size - 8 MB`, size defaulted to 8 MB and trimmed to a megabyte)
  and adds it to the kernel's memory map as reserved (`visws_memory_setup`: the RAM entry stops below it and a reserved entry covers it, read in the public source). The memory-size boot value is "alt_mem_k" from the loader.
- Maps the display back end's registers at `0xd0000000`, `0x01000000` long, uncached, and adds a write-combining MTRR
  over the frame buffer.
- Mode set (`sgivwfb_set_par`): the sequence analysed in [display-engine.md](display-engine.md): select the internal PLL
  (`0x20000000` to `ctrlstat`), stop DMA, load an identity gamma and an identity colour map, program the frame tile
  fields with a linear frame buffer (`FRM_LINEAR`, tile pointer = physical address shifted right 9), fill the WID table,
  program timing, start the PLL, wait for the live frame DMA-enable word, set the pixel-enable windows, turn off the
  cursor.
- Supports 8, 16 and 32 bits per pixel from the table of modes in `sgivw.h` (about the NT table, fewer rows; the
  1600 x 1024 flat-panel mode is selected with `monitor:1600sw`). Pseudocolour for 8 bpp; 16 bpp is RGBA5551 and 32 bpp is
  RGBA8888 with red in the low byte in Linux's view. NT's pixel-format table (`ArsenicPixelFormats`) has the same 16-bit
  masks and puts red in the top byte of a 32-bit pixel, the opposite order. Windows 2000's built-in `sglfb.sys` reports the
  same top-byte red masks for its 32-bit mode ([NT drivers](../../software/windows/w2k-display-drivers.md)), so two NT drivers agree. Red in the top byte is inferred for the hardware ([pixel order](display-engine.md#questions-answered-here)); the display specification or a frame buffer capture would settle it ([open question](../../questions/open-questions.md)).
- Does not use any interrupt, DDC or the flat-panel I2C.

The kernel platform code, in the same files, gives the interrupt routing and the board type detection. Those belong to
the system-side pages, not here.

## Windows 2000's own Cobalt drivers

Windows 2000 does not need the SGI pack to put up a desktop: its CD carries a boot video driver (`sgibvid.dll`) and a "Cobalt Graphics" miniport and
display driver (`sglfb.sys`, `sglfb.dll`), both of which drive only the display back end at `0xd0000000` and ask only for an ID of `0x666`. They are read in
[NT drivers](../../software/windows/w2k-display-drivers.md). What they add to this page: the `0x666` check is described by their own
messages as finding the "SGI Arsenic chip ID", so SGI's software names the display back end Arsenic; both set the "linear" bit of the frame control, which the SGI
5.2.4 miniport does not; `sglfb` offers a plain linear 32-bit mode; and the registry values it needs
are `GraphicsMemory` and `GraphicsMemorySize` only (no bank list).

## Emulator checklist

1. `0xd0000000` DBE window with the [display back end's register behaviour](display-engine.md), enough for Windows 2000's `sgibvid` and `sglfb` too (they use the same registers); a scan-out that follows `frm_control`, `frm_size_*`
   and honours either the linear or the tile-list form. Enough for Linux's console and for NT's VGA-class use before the
   Cobalt driver loads. The firmware's own display path is read ([prom-init.md](prom-init.md)): it programs the block itself as an 8-bit linear frame buffer in main memory, with no engine involvement.
2. `0xc2000000` Cobalt CPU block with a revision byte in `0xa1`..`0xa7`, `0xa9`..`0xaf` at `+8`.
3. Memory-bank registry values: NT reads them from its own registry, which the PROM and loader fill; an emulated PROM
   path must supply two or more banks.
4. HAL: an SGI HAL answering `HalQuerySystemInformation(0x8100001)`.
5. Engine window `0xc8000000`, `0x19000` bytes: accept writes everywhere, return zero on reads except `+0x10000` (the
   node position the engine is at; a write sets it), `+0x10018` (cause), `+0x18138` and `+0x18140` (the scissor, read back on a restart, [graphics-engine.md](graphics-engine.md#register-window-at-0xc8000000-0x19000-bytes)) and `+0x185c0`..`+0x185d0`, and keep what the driver writes to the chain
   registers and the texture id.
   That is enough for NT's miniport to attach, init, and schedule; it is not enough to draw.
6. Interrupt pins 24 and 25 with the register at `0xca000000`.
7. For hardware rendering, the packet formats the driver writes are catalogued ([packet-set.md](packet-set.md)); what the engine does with them is not specified: see the [open question on packet semantics](../../questions/open-questions.md).

## Cold read

Last read at e7a7f53184e7 on 2026-12-28: 7 gaps fixed, 2 hardware-only, 3 model approximations listed below.

Read against this page and the QEMU `sgi-origami` model and its manual pages under `docs/system/i386/sgi/`. The two
hardware-only gaps are the byte order the display reads a pixel in, and what the rendering engine does with the
packets (the Cobalt specification or a capture would settle either).

- Chip revision: the model reads `0xa4` and implements neither reduced revision.
- Pixel byte order: the model keeps NT's order, red in the top byte.
- Graphics memory: the model decodes no separate range and chooses no split; the PROM does.
