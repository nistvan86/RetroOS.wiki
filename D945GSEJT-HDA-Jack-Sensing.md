# D945GSEJT HDA Jack Sensing and Output Routing

## Status

Research note. Runtime jack-aware automatic routing is not implemented yet.

The earlier HDA DMA investigation on this page described a large PXE kernel
with an embedded TarFS and games payload. RetroOS now boots a small kernel and
loads its filesystems as GRUB Multiboot modules, so that low-memory failure and
its proposed PCI-DMA rewrite are no longer the subject of this page.

## Current behavior

The D945GSEJT exposes an Intel ICH7M HDA controller with a Realtek ALC662 codec.
RetroOS discovers the codec rather than relying on fixed node IDs. During HDA
initialization it queries:

- audio function groups and widgets;
- pin capabilities and firmware default configuration;
- connection lists between pins, selectors, mixers, and DACs;
- complete output paths that can carry PCM to an analog pin.

`Auto` is nevertheless a RetroOS policy. The codec supplies topology and pin
labels, while `output_pin_score` ranks the valid paths. The codec does not have
a command that selects the best output on behalf of the operating system.

The current driver does not issue the HDA `Get Pin Sense` verb, so an external
jack is considered usable from its declared topology even when nothing is
plugged into it.

## Minimal jack-aware Auto design

The first implementation should use synchronous Pin Sense queries and avoid a
new interrupt/event subsystem.

1. While enumerating output pin widgets, retain whether the pin advertises the
   HDA Presence Detect capability.
2. For a presence-capable external pin, issue `Get Pin Sense` (`F09h`).
3. Interpret response bit 31 as the current presence state.
4. Add a strong score bonus to a valid external route whose jack reports a
   connected device.
5. Keep the existing static topology score as the fallback when sensing is not
   supported or returns inconclusive data.
6. Never penalize fixed/internal speaker pins merely because they do not expose
   jack sensing.

Presence should be evidence for ranking, not a requirement for route validity.
Board wiring and codec firmware are not always reliable enough to discard an
otherwise valid output solely from a negative or unsupported sense result.

Conceptually, `Auto` should rank routes as follows:

```text
valid external route with detected plug
valid route without usable presence sensing
valid fixed/internal speaker fallback
sense-capable external route reporting no plug
```

Exact score values are implementation details and should remain HDA-local.

## Reusing runtime OSD switching

The current OSD already supports adjusting sound settings at runtime. A future
HDA output row can expose:

```text
Auto  Speaker  Jack  Headphone
```

Manual choices remain preference categories over the codec-discovered graph;
they must not contain ALC662 node IDs.

When the user selects or returns to `Auto`, the adjustment path should:

1. restart CORB/RIRB for a short codec transaction if they are stopped;
2. refresh Pin Sense for eligible output pins;
3. re-run path selection using the fresh presence state;
4. disable or detach the old route when its pin or DAC changes;
5. configure the selected route and stop the command rings again.

This makes jack sensing useful without adding permanent polling. It also gives
the user an explicit way to refresh the decision after plugging or unplugging a
device.

## Deferred hot-plug support

Fully automatic switching after a plug event is separate future work. HDA can
emit unsolicited responses when pin presence changes, but supporting those
would require:

- enabling unsolicited responses and assigning tags on relevant pins;
- keeping RIRB event processing available;
- dispatching codec events independently of PCM playback;
- safely switching an active route without pops or verb races;
- handling codecs and combo jacks that need vendor-specific behavior.

The synchronous refresh-on-`Auto` design should be implemented and validated
before considering unsolicited events.

## Validation questions

Testing on the D945GSEJT should record, for every output pin considered:

- node ID, default device type, and fixed/external port classification;
- Presence Detect capability;
- Pin Sense result with the rear jack empty and occupied;
- Pin Sense result for the front-panel header, when connected;
- the complete pin-to-DAC route selected by `Auto`;
- the result of each manual OSD preference.

Acceptance criteria for an initial implementation:

- `Auto` prefers the occupied rear analog jack on the SEJT;
- unplugged or unsupported sensing still leaves a usable fallback route;
- returning to `Auto` through the OSD refreshes sensing and route selection;
- QEMU HDA remains functional when its emulated codec lacks meaningful jack
  state;
- no node ID or codec-specific output route is hardwired.

## References

- [Intel High Definition Audio Specification](https://www.intel.com/content/www/us/en/standards/high-definition-audio-specification.html)
- HDA Pin Sense Get verb: `F09h`; analog response bit 31 is Presence Detect.
- HDA Pin Capabilities parameter: use Presence Detect capability before
  interpreting the Pin Sense state.
