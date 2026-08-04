# SEJT Native VBE Exit Restore Plan

## Problem

Duke runs correctly on the D945GSEJT in native VESA modes, but after the game
exits the monitor retains Duke's final graphics frame with an incorrect
palette. DN continues running and the screen changes, so the machine and DOS
process are alive; physical VGA has not returned to character mode.

Hardware session `520240e8` confirms normal process completion:

```text
[mem] exit tid=2 code=0
exec_return: parent ...
```

The adjacent VGA snapshots show the child entering extended graphics state
and the parent state being restored in software, but the visible card remains
in the VBE scanout mode.

## Current diagnosis

The native VGA ownership handoff saves and restores standard VGA registers,
planes, and DAC state. A native VBE BIOS mode also programs Cirrus extended
SVGA registers that are outside that snapshot. Restoring only standard VGA
state can therefore restore the parent's palette without disabling the VBE
timing/framebuffer, producing the observed stale frame and wrong colours.

## 2026-08-01 investigation log

### Confirmed observations

- The symptom is reproducible on the D945GSEJT's native Cirrus VGA path:
  Duke can use VESA graphics, but returning to DN leaves the final frame on
  screen with an incorrect palette. DOS remains alive.
- The F12 OSD is also garbled while a native VBE mode is active. This is
  related: its native VGA renderer does not establish a valid display mode
  before drawing.
- `DUKE3D.EXE` is a DOS/4GW LE executable. Its embedded strings include
  `VBE2`, `VESA`, `VESA not found!`, and VBE mode-selection diagnostics, so
  the game has its own VBE implementation rather than relying on RetroOS's
  synthetic VBE provider.
- RLOG records native Cirrus option-ROM I/O at `F140/F144` while Duke changes
  modes. The VBE activity is real hardware activity, not only a virtual VGA
  state update.
- The original generic child-exit hook did not fix Duke. It tried to run
  `INT 10h AX=0003` in VM86 before resuming the parent. Its initial version
  re-armed itself from the option-ROM I/O; that recursion was fixed, but the
  screen result remained unchanged.
- A minimal embedded `VBEEXIT.COM` probe was added. It selects VBE mode
  `4111h` (640x480x16 LFB) and immediately terminates. Booted through
  `retroos.exec` in the normal small PXE/RLOG image, the display ended in
  text mode. This proves that the board/option ROM can leave VBE graphics and
  return to text in this PXE configuration. It does **not** prove the
  Duke-child `EXEC` return path, because the probe is launched as the booted
  root process and then the kernel idles.
- Two wider hardware-I/O experiments were deployed to Duke:
  1. pass standard VGA ports through while any DPMI-simulated native `INT 10h`
     is active;
  2. pass standard VGA ports through while VM86 executes from the native
     `C000h..FFFFh` ROM region.
  Neither changed Duke's visible exit result.

### Rejected / insufficient approaches

- Restoring only the saved standard VGA/DAC snapshot: insufficient; it does
  not necessarily disable the active Cirrus VBE scanout state.
- A mode-03 BIOS call solely at RetroOS `exec_return`: insufficient for Duke.
- Treating the `F140/F144` VBE I/O marker as a per-child ownership signal:
  insufficient. Duke's DOS4GW loader/nested process behaviour means it does
  not reliably identify the final graphics-owning teardown.
- Expanding raw VGA I/O pass-through without identifying the exact Duke
  callback/return route: insufficient and risks weakening per-process VGA
  virtualization.

### Current code state / cleanup required

The working tree deliberately contains experimental VBE restore machinery in
`kernel/src/kernel/dos/{dos.rs,dpmi/rm_calls.rs,machine/mod.rs}` and the
minimal `test/dos/vbeexit/` probe plus its `BUILD.bazel` mappings. These are
**not committed** and have not met acceptance criteria. Before resuming,
either retain them as instrumented experiments or reduce/revert the broad
pass-through attempts after preserving any useful tracing.

The unrelated diskless MIDI configuration change in `etc/CONFIG.BOOTFS` is
also uncommitted but was separately tested successfully; do not mix it into a
VBE-focused commit.

### Recommended next investigation

1. Add precise, low-volume tracing for every native video BIOS transition:
   entry CS:IP, AX/BX, whether it came through DPMI 0300h or a direct VM86
   route, and its final IRET target. Avoid inferring lifecycle from extended
   port traffic alone.
2. Instrument Duke's *actual* final mode-reset call. The required comparison
   is the call sequence when it enters VBE mode versus the one after it exits;
   capture both before changing more I/O policy.
3. Trace the DOS4GW real-mode callback / direct-ROM mechanism used by the LE
   binary. The generic `exec_return` point is later than, and may be distinct
   from, Duke's video cleanup.
4. Once the final mode-reset route is identified, pass only that BIOS call's
   standard VGA and Cirrus extended I/O to hardware, then verify the returned
   hardware mode/readback before DN redraws.
5. Treat F12 as a separate foreground-display handoff: it should explicitly
   switch to a mode it owns (or decline to open while native VBE is active),
   and restore the prior mode through the same proven mechanism.

## Work plan

1. Track whether the foreground DOS owner entered a native BIOS VBE mode.
2. On native-VGA owner teardown, call the VGA BIOS outside DPMI to set mode
   03h before restoring the suspended parent's standard VGA/text snapshot.
3. Perform the BIOS transition while ring-0 RLOG remains available; log entry,
   BIOS result, and the final hardware mode/readback.
4. Do not apply the BIOS reset to emulated/substitute VBE or GOP-only paths.
5. Audit DAC mask/index and Attribute Controller flip-flop state after the BIOS
   call so palette restoration does not introduce a second artifact.
6. Test clean exit from several VBE modes, Mode 13h, Mode X, and ordinary text
   programs, including F12 OSD suspend/resume.

## Acceptance criteria

- Exiting Duke from every supported tested VESA mode visibly returns to DN's
  80x25 character display with the correct palette.
- RLOG confirms a successful mode-03h BIOS transition and normal child exit.
- No screen corruption or hang occurs when the game exits abnormally.
- Non-VBE VGA programs and QEMU substitute-VBE behavior remain unchanged.
