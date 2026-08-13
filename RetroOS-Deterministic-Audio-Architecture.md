# RetroOS Deterministic Audio Architecture, Transport Safety, Backend Portability, and Implementation Plan

## 1. Purpose

This document defines the target audio architecture for RetroOS.

It is intended to be self-contained. An implementer should not need access to the discussion that produced it.

The design replaces event-loop-paced audio generation with deterministic time-driven rendering while preserving accurate guest-visible timing for emulated audio hardware.

On bare metal, deterministic servicing is normally driven from a physical timer interrupt.

On `arch-interp`, deterministic servicing is driven from the hosted architecture backend's own guest-time and execution-boundary mechanisms.

The architecture must therefore distinguish:

- logical guest/audio time;
- the mechanism that wakes or invokes audio service;
- source rendering;
- canonical PCM mixing;
- sink transport;
- physical or hosted playback time.

The design also treats real-time audio output as an asynchronous transport with its own:

- clock;
- buffers;
- playback cursor;
- startup requirements;
- preroll;
- queue-depth control;
- pause behavior;
- underrun behavior;
- recovery behavior.

For bare-metal HDA these are hardware DMA concepts.

For a hosted real-time sink such as `retroos-play`, equivalent concepts may be represented by:

- an SPSC PCM queue;
- a host audio callback or consumer thread;
- a host-device playback clock;
- producer and consumer frame counters.

Offline sinks such as WAV output do not have a real-time playback deadline and therefore use a simpler transport policy.

The architecture must remain independent of the active RetroOS personality and independent of the active architecture backend.

DOS emulated audio devices are one possible set of sources. A future Linux personality using an ALSA-compatible interface, native RetroOS applications, or other personalities should be able to feed the same canonical mixer and sink infrastructure.

The same source and mixer architecture should operate under:

```text
arch-metal
    |
    +-- HDA
    +-- AC97
    +-- other physical sinks

arch-interp
    |
    +-- hosted real-time sink
    +-- WAV/offline sink
    +-- null/silent sink
```

The implementation must preserve RetroOS's existing architectural rule that backend differences belong below an explicit architecture or transport boundary rather than being spread through DOS emulation or the kernel mixer.

---

# 2. Source Repositories and Relevant Development Work

The original RetroOS repository is:

https://github.com/gerben-stavenga/RetroOS

The development fork discussed by this document is:

https://github.com/nistvan86/RetroOS

A development branch containing earlier experiments around HDA preroll, resume gating, pause behavior, and output recovery is:

https://github.com/nistvan86/RetroOS/tree/experiment/audio-preroll-resume-gate

That branch is **not** considered the architectural authority for this document. The main design below describes what should exist even if that branch had never been created.

An appendix explains how useful work from that branch can be migrated into this architecture.

A separate development commit dealing with timer correction using HPET, motivated partly by firmware/SMM behavior observed with USB legacy keyboard handling, is:

https://github.com/nistvan86/RetroOS/commit/65dfcf20dabafd2eb2f85df7d38fa1750974dd16

The original repository also contains an audio-library design document relevant to existing device abstractions:

https://github.com/gerben-stavenga/RetroOS/blob/master/SOUND_LIB_DESIGN.md

Relevant current architecture/backend references include:

https://github.com/nistvan86/RetroOS/blob/master/arch-interp/README.md

https://github.com/nistvan86/RetroOS/blob/master/arch-interp/src/machine.rs

https://github.com/nistvan86/RetroOS/blob/master/play/src/main.rs

https://github.com/nistvan86/RetroOS/blob/master/play/BUILD.bazel

https://github.com/nistvan86/RetroOS/blob/master/kernel/src/kernel/sound.rs

At the time this revision was prepared, `arch-interp` is described as a full alternate RetroOS architecture backend. It runs guest code using Unicorn, which embeds QEMU's extracted TCG execution core, and uses instruction-counted execution slices for deterministic timer behavior.

The hosted build also has a KVM-backed variant.

Current `arch-interp` timing distinguishes these cases:

```text
TCG / Unicorn:
    guest-perceived time is derived from retired instructions

KVM:
    guest-perceived time is derived from real elapsed time
```

The current `retroos-play` frontend is an SDL-hosted application built over `arch-interp`.

Its threading model places:

```text
SDL presentation/input
        |
     main thread

kernel + interpreted guest
        |
     worker thread
```

The current inspected `play/src/main.rs` explicitly attaches the existing canonical WAV output when `--wav` is supplied.

The `arch-interp` README describes the Play frontend as supporting real-time audio. If the live hosted sink implementation differs from or postdates the inspected `main.rs`, the implementation plan below should be reconciled with that newer code rather than duplicating it.

Implementers should inspect the current source before applying this document because file names, interfaces, and existing audio support may have changed since this design was written.

---

# 3. Design Goals

The target architecture should:

1. Provide HDA and other real-time sinks with a predictable PCM stream.
2. Remove audio rendering from the unpredictable kernel event-loop cadence.
3. Preserve accurate SB, OPL, MIDI, GUS, and similar guest-visible timing.
4. Preserve hardware-like timing even when rendering happens later than the guest operation that caused the sound.
5. Tolerate delayed or effectively missed physical timer wakeups on bare metal.
6. Use HPET-derived elapsed time on `arch-metal` where available.
7. Continue working on older machines where LAPIC, HPET, or HDA IRQ support may be unavailable.
8. Avoid requiring HDA interrupts.
9. Use existing HDA buffering to absorb short CPU/SMM stalls.
10. Recover explicitly when physical continuity is actually lost.
11. Avoid confusing a long scheduler interval with an audio continuity failure.
12. Account for drift between RetroOS logical time and a physical or hosted playback clock.
13. Keep physical interrupt-disabled regions extremely short.
14. Avoid allocation, filesystem access, paging operations, and blocking locks inside the hard bare-metal audio IRQ path.
15. Keep real-time host callback paths similarly allocation-free and nonblocking.
16. Keep the canonical PCM mixer independent of DOS and VM86.
17. Keep the canonical PCM mixer independent of `arch-metal` and `arch-interp`.
18. Permit future Linux, native, or other personalities to use the same output infrastructure.
19. Permit both real-time and offline sinks.
20. Preserve deterministic hosted execution under the TCG/Unicorn backend.
21. Avoid changing guest-visible device timing merely because a different sink is selected.
22. Avoid changing guest-visible device timing merely because RetroOS runs under metal, TCG/Unicorn, or KVM.
23. Define explicit behavior for event queue overflow, DMA history, mutable sample memory, deadlines, preroll, and recovery.
24. Be measurable and debuggable rather than relying on assumed timing.
25. Keep architecture-specific scheduling and time-source details below a narrow interface.
26. Permit `retroos-play` to consume the same canonical PCM that bare-metal HDA consumes.
27. Permit headless hosted execution to write canonical PCM to WAV without requiring real-time pacing.

---

# Part I: Architectural Layers

# 4. Four Relevant Architectural Boundaries

The complete system should be understood as four related boundaries:

```text
                 PERSONALITY / SOURCE LAYER

       DOS                Linux             Native
        |                   |                 |
   SB / OPL /          ALSA / OSS          PCM API
   MIDI / GUS             PCM                 |
        |                   |                 |
        +-------------------+-----------------+
                            |
                            v

                  CANONICAL MIXER LAYER

                    PCM source streams
                            |
                            v
                       software mixer
                            |
                            v

                 SINK TRANSPORT LAYER

                 pacing / queue control
                  preroll / recovery
                            |
             +--------------+---------------+
             |              |               |
            HDA            AC97        Hosted audio
                                             |
                                             +-- SDL/host DAC

                    or offline sink

                          WAV
                          null


                ARCHITECTURE TIME/SERVICE

             +----------------+----------------+
             |                                 |
         arch-metal                        arch-interp
             |                                 |
      hardware clocks                  backend time model
      physical IRQs                    execution boundaries
```

The first three layers describe the audio data path.

The fourth boundary supplies time and service opportunities.

These responsibilities must not be collapsed into a single "audio pump."

---

# 5. Source Layer

The source layer converts personality-specific behavior into PCM.

For DOS this includes emulation of:

- Sound Blaster digital audio;
- Sound Blaster mixer state;
- OPL;
- MPU-401;
- MIDI synthesis;
- GUS;
- potentially other DOS sound devices.

DOS hardware emulation may internally use:

- timestamped register events;
- DMA staging FIFOs;
- device-owned sample RAM;
- render barriers.

Those mechanisms are DOS-source implementation details.

They are **not** requirements of the canonical mixer.

A future Linux personality might instead provide:

```text
Linux process
    |
ALSA-compatible personality
    |
PCM stream
    |
canonical mixer
```

No OPL/SB-style timestamp queue is required for an ordinary Linux PCM stream.

The source layer must not care whether RetroOS currently runs under:

```text
arch-metal
arch-interp TCG/Unicorn
arch-interp KVM
```

It consumes `AudioTime` and service requests through common abstractions.

---

# 6. Canonical Mixer Layer

The canonical mixer accepts PCM from one or more sources and produces the format expected by the sink transport.

Responsibilities include:

- source mixing;
- gain;
- panning where supported;
- clipping/saturation;
- canonical sample format;
- canonical channel layout;
- production of output frames requested by the sink side.

The mixer must not depend on:

- DOS;
- VM86;
- SB DMA;
- MPU-401;
- guest I/O ports;
- GUS registers;
- HPET;
- LAPIC;
- PIT;
- HDA registers;
- SDL;
- Unicorn;
- KVM.

The mixer should operate against generic PCM-producing sources.

The mixer may be called from different service environments, but its audio semantics must remain the same.

---

# 7. Sink Transport Layer

The sink transport owns output delivery.

For HDA this includes:

- DMA/ring/BDL buffers;
- physical playback position;
- software write position;
- valid queued frames;
- hardware start;
- hardware pause;
- hardware reset/rebaseline;
- preroll;
- underrun detection;
- recovery;
- queue-depth control;
- physical clock measurements.

For a hosted real-time sink this may instead include:

- a preallocated PCM ring;
- producer frame position;
- host-consumer frame position;
- host playback startup;
- host playback pause;
- queue-depth control;
- preroll;
- underrun detection;
- recovery/rebaseline;
- host playback clock measurement.

For WAV or other offline output:

- there is no physical playback cursor;
- there is no DAC deadline;
- there is no real-time underrun;
- preroll is unnecessary;
- samples should normally be generated according to logical `AudioTime`.

The sink transport answers a different question from the mixer.

The mixer answers:

> What PCM corresponds to this interval of audio time?

A real-time sink answers:

> Which PCM is still useful, how much should be queued, and is it currently safe to let the consumer play it?

An offline sink answers:

> Which complete PCM should be retained or written for the logical interval that occurred?

---

# 8. Architecture Time and Service Layer

Time origin and service wakeup are backend-specific concerns.

The audio engine should not directly assume:

```text
HPET
PIT
LAPIC
Unicorn
KVM
wall clock
instruction count
```

Instead the backend provides the logical facilities required by audio.

Conceptually:

```rust
trait AudioClock {
    fn now() -> AudioTime;
}

trait AudioServiceScheduler {
    fn service_due(...) -> bool;
}
```

The exact API may differ.

The intended mapping is:

```text
arch-metal
    |
    +-- AudioTime from monotonic physical time
    |      HPET where available
    |      suitable fallback otherwise
    |
    +-- service wakeup from physical timer IRQ


arch-interp TCG/Unicorn
    |
    +-- AudioTime from deterministic virtual execution time
    |      currently based on retired guest instructions
    |
    +-- service opportunity at deterministic execution/slice boundaries


arch-interp KVM
    |
    +-- AudioTime from real elapsed time
    |
    +-- service opportunity from hosted timer/execution boundary
```

This is the key portability rule for the rest of the document.

---

# Part II: Why Scheduling Must Change

# 9. Event-Loop Scheduling Problem

RetroOS may execute guest code for an unpredictable amount of time before returning to ordinary kernel event processing.

On bare metal this may look conceptually like:

```text
kernel
  |
  +--> execute VM86
          |
          | guest instructions
          |
          | guest instructions
          |
          | guest instructions
          |
          +--> trap / IRQ / fault / I/O
                    |
                    v
                  kernel
```

Consequently:

```text
VM86 -> kernel event -> mix -> VM86
```

does not provide a predictable audio cadence.

One DOS workload may generate many traps.

Another may execute for much longer periods without returning to the ordinary kernel event loop.

Physical HDA playback does not care how frequently the VM86 guest traps.

Therefore the ordinary kernel event loop cannot be the audio scheduler.

The same principle applies to hosted execution.

Under `arch-interp`, interpreted guest execution is broken into backend-controlled execution slices. Audio servicing should use deterministic backend time and service boundaries rather than depending on arbitrary higher-level event-loop activity.

The requirement is therefore not:

```text
audio must always run in a physical IRQ
```

The requirement is:

```text
audio service must be driven by a deterministic backend mechanism
that is independent of incidental kernel event-loop cadence
```

---

# 10. Bare-Metal Physical Timer

`arch-metal` already has a nominal 1000 Hz physical system tick.

Depending on the machine, this may use a LAPIC timer or a PIT fallback.

Conceptually:

```text
newer machine:

HPET used for timing/calibration
        |
        v
LAPIC periodic timer
        |
      1000 Hz
```

and:

```text
older machine:

PIT channel 0
      |
    1000 Hz
```

This timer should become the initial wakeup mechanism for deterministic audio servicing on `arch-metal`.

Do not require a separate timer solely for audio in the initial implementation.

This bare-metal mechanism is an implementation of the general audio-service abstraction. It is not part of guest hardware semantics.

---

# 11. Hosted Deterministic Service

`arch-interp` requires an equivalent concept without pretending that a real LAPIC or HPET interrupt exists.

Current TCG/Unicorn execution already divides guest execution into instruction-counted slices and derives guest-perceived timer time from retired guest instructions.

A hosted implementation can therefore invoke deterministic audio servicing when virtual `AudioTime` crosses the next audio-service boundary.

Conceptually:

```text
execute guest slice
       |
       v
retired instruction count advances
       |
       v
virtual AudioTime advances
       |
       v
audio service boundary crossed?
       |
      yes
       |
       v
audio_service(now)
```

The service should not depend on the SDL event loop or on incidental DOS traps.

KVM-backed hosted execution can use the same logical interface while sourcing `AudioTime` from real elapsed time.

---

# 12. Candidate Audio Service Cadences

At 48 kHz:

| Audio service frequency | Nominal interval | Nominal frames |
|---|---:|---:|
| 1000 Hz | 1 ms | 48 |
| 500 Hz | 2 ms | 96 |
| 250 Hz | 4 ms | 192 |

Start with 500 Hz unless profiling gives a reason to choose otherwise.

This value is only a scheduling cadence.

It must not become part of guest hardware semantics.

The same nominal service cadence may be used across backends, but backend implementations may arrive at that boundary differently.

For example:

```text
arch-metal:
    every second 1 kHz timer IRQ

TCG/Unicorn:
    whenever instruction-counted AudioTime crosses another 2 ms boundary

KVM:
    whenever real-time AudioTime crosses another 2 ms boundary
```

A service delay may require catch-up.

A service invocation must never be interpreted as "exactly one fixed PCM block elapsed."

---

# Part III: Time Model

# 13. Introduce `AudioTime`

Define a common monotonic time representation:

```rust
pub struct AudioTime(u64);
```

Use a fixed-point or integer representation.

Do not use floating point as the fundamental timestamp representation.

Possible units include:

- nanoseconds;
- sufficiently fine architecture ticks converted through an integer ratio;
- fixed-point guest time;
- another sufficiently precise monotonic unit.

Requirements:

- monotonic;
- cheap in hard IRQ context on metal;
- cheap in VM86 trap context;
- cheap under hosted execution;
- sufficiently precise for audio event ordering;
- architecture-neutral at the consumer interface;
- supplied by the active backend's authoritative guest/audio timeline;
- usable independently of mixer cadence.

The backend mapping should be:

```text
arch-metal
    |
    +-- HPET-derived where HPET is available
    +-- appropriate monotonic fallback otherwise


arch-interp TCG/Unicorn
    |
    +-- deterministic virtual time
    +-- derived from retired guest execution
    +-- must not be replaced by wall time merely for audio


arch-interp KVM
    |
    +-- real elapsed time
    +-- coherent with the hosted execution model
```

The existing current `arch-interp` implementation uses approximately:

```text
6,000 retired guest instructions
    =
1 ms guest-perceived time
```

This constant is a backend model and must not become an audio-device semantic.

Future changes to the interpreter's modeled CPU speed should automatically change the relationship between host work and `AudioTime` without requiring changes to SB, OPL, MIDI, GUS, or the mixer.

---

# 14. Do Not Use Delivered Timer Count as Audio Time

This is incorrect:

```rust
event.timestamp = TIMER_TICKS;
```

if `TIMER_TICKS` merely represents delivered 1 kHz interrupts.

Timer delivery and elapsed time can diverge.

Instead:

```text
service notification
        =
scheduler wakeup/opportunity

AudioTime
        =
logical elapsed-time authority
```

On TCG/Unicorn the analogous mistake would be:

```text
one execute() return
    =
one fixed amount of audio time
```

That is also incorrect.

Guest execution slices may retire different amounts of work.

Use the backend time model itself.

---

# 15. HPET Reconciliation on Bare Metal

Firmware and SMM may temporarily prevent ordinary timer interrupts from being serviced.

Example:

```text
100 ms    timer IRQ

101 ms    CPU enters SMM

102 ms    expected timer point
103 ms    expected timer point
104 ms    expected timer point
105 ms    expected timer point

106 ms    CPU returns
          timer service occurs
```

The audio subsystem must not conclude that only one additional millisecond elapsed.

Where HPET is available, use it to determine actual elapsed time.

Relevant development commit:

https://github.com/nistvan86/RetroOS/commit/65dfcf20dabafd2eb2f85df7d38fa1750974dd16

The audio architecture should use the same underlying principle even if the final implementation differs from that commit.

This section is specifically an `arch-metal` concern.

Hosted backends solve the same abstract problem through their own authoritative time source.

---

# 16. TCG/Unicorn Virtual-Time Reconciliation

Under the interpreted backend, wall time must not replace deterministic guest time.

Current `arch-interp` explicitly derives its TCG timer from retired guest instructions because host throughput varies substantially.

Conceptually:

```text
host executes quickly or slowly
        |
        X
        |
does not directly determine guest AudioTime


retired guest instructions
        |
        v
deterministic virtual AudioTime
```

This means:

- a slow host does not automatically make the guest's OPL pitch lower;
- a fast host does not automatically make guest timers run arbitrarily fast;
- deterministic test runs can reproduce guest-time event ordering.

Audio generation under TCG should follow this same timeline.

A live hosted sink introduces a second real-time clock, but that sink clock must not redefine guest `AudioTime`.

---

# 17. KVM Hosted Time

Current KVM-backed `arch-interp` execution uses real elapsed time for guest-perceived timer progression.

That is appropriate because the guest is executing at native or near-native speed.

The audio layer should still see only:

```text
AudioTime
```

rather than containing KVM-specific logic.

The distinction belongs in the backend.

---

# 18. Five Independent Timing Concepts

The implementation must keep these concepts separate:

```text
WHEN GUEST EVENTS HAPPEN
        |
        +--> AudioTime timestamps


WHEN AUDIO SERVICE RUNS
        |
        +--> backend service scheduler


WHEN SOURCE STATE ADVANCES
        |
        +--> interval rendering / AdvanceOnly


WHEN REAL-TIME OUTPUT IS CONSUMED
        |
        +--> HDA / AC97 / host DAC clock


WHEN PLAYBACK IS SAFE
        |
        +--> sink queue / preroll / recovery state
```

Offline sinks have no independent real-time consumer clock.

Confusing any of these concepts creates subtle bugs.

---

# 19. `AudioTime` Is Not Sink Frame Position

Maintain an explicit distinction between:

```text
AudioTime
```

and:

```text
SinkFramePosition
```

`AudioTime` describes the logical synthesis/emulation timeline.

The HDA playback cursor describes how far the physical DAC transport has progressed.

A hosted real-time sink's consumed-frame counter describes how far the host audio device has progressed.

They may drift because:

- the physical or host audio clock is not exactly nominal;
- playback may be paused;
- preroll may accumulate while consumption is stopped;
- recovery may discard obsolete PCM;
- a physical underrun may force transport rebasing;
- a hosted application may temporarily stall;
- TCG virtual time may run faster or slower than host wall time without pacing.

Do not assume a permanent one-to-one mapping between absolute `AudioTime` and sink ring position.

The real-time sink layer establishes and maintains that mapping.

Offline sinks do not require such a mapping.

---

# 20. Emulation Pacing Is Separate from Audio Timing

A hosted interactive frontend introduces a separate problem:

```text
How fast should virtual execution run relative to wall time?
```

That is an execution-pacing problem.

It must not be solved by redefining guest audio time.

For TCG/Unicorn:

```text
guest AudioTime
        =
instruction-counted deterministic virtual time
```

For an interactive `retroos-play` session with live audio:

```text
host pacing
        =
mechanism that keeps virtual execution reasonably near wall time
```

The preferred model is:

```text
instruction-counted AudioTime
         |
         v
guest/audio semantics remain deterministic
         |
         +--------------------+
                              |
                        pacing controller
                              |
                    throttle / yield / sleep
                              |
                       host wall clock
```

Do not make OPL, MIDI, SB, or GUS timing depend directly on SDL callback cadence.

Do not make `AudioTime` equal to SDL playback position.

A headless or offline execution mode may choose not to pace against wall time at all.

---

# 21. Hosted Execution Modes

The architecture should explicitly support at least these modes:

| Execution mode | Logical `AudioTime` | Sink type | Wall-time pacing |
|---|---|---|---|
| `arch-metal` | physical monotonic | HDA/AC97 | naturally real time |
| `arch-interp` TCG headless | instruction-counted | WAV/null | not required |
| `arch-interp` TCG interactive | instruction-counted | hosted real-time | required or strongly preferred |
| `arch-interp` KVM interactive | real elapsed | hosted real-time | naturally close to real time |
| `arch-interp` KVM headless | real elapsed unless explicitly redesigned | WAV/null | backend-defined |

These are different execution configurations, not different emulated sound-card semantics.

---

# Part IV: Classification of Audio State

# 22. Three Categories of Audio State

When implementing or adding a device, classify its state into one of three categories.

## 22.1 Timestamped discrete changes

Examples:

- OPL register write;
- MIDI NoteOn;
- MIDI controller change;
- SB playback command;
- volume change;
- GUS voice register change.

Use timestamped events.

```text
guest operation
      |
      v
timestamped event
```

## 22.2 Continuous internal evolution

Examples:

- OPL oscillator phase;
- OPL envelopes;
- MIDI synth envelopes;
- MIDI voices;
- GUS voice positions;
- SB DAC progression.

These are advanced by rendering an interval of `AudioTime`.

```text
state at T0
    |
render interval
    |
state at T1
```

## 22.3 Externally mutable backing data

Examples:

- SB guest DMA memory;
- GUS sample RAM;
- other guest-modifiable sample storage.

These require explicit historical semantics.

Use one of:

- staging;
- render barriers;
- timestamped payload writes;
- versioning.

Do not lazily reread mutable memory while reconstructing old audio unless doing so is known to match hardware behavior.

---

# Part V: Guest Events

# 23. Guest Hardware Operations Stay Synchronous

Moving waveform generation onto deterministic audio service does not mean delaying guest I/O.

Example:

```text
DOS

OUT 388h
   |
   v
VM86 / interpreter I/O event
   |
   v
RetroOS OPL protocol handling
   |
   v
timestamp event at current AudioTime
```

The guest-visible command happens when DOS performs it.

The waveform may be generated later.

This behavior is identical in principle under:

```text
arch-metal
arch-interp
```

Only the mechanism surfacing the I/O event differs.

---

# 24. Timestamped Event Structure

Conceptually:

```rust
struct TimedEvent<T> {
    timestamp: AudioTime,
    event: T,
}
```

Examples:

```rust
TimedEvent<OpLEvent>
TimedEvent<MidiEvent>
TimedEvent<SbEvent>
TimedEvent<GusEvent>
```

The exact Rust representation may use device-specific optimized structures.

---

# 25. Event Queue Organization

Recommended initial implementation:

- one fixed-size queue per emulated device;
- one producer from the guest/kernel protocol side;
- one consumer from the audio renderer side.

Conceptually:

```text
guest/kernel                         Audio renderer

OPL write ---> [ OPL queue ] ---> OPL engine

MIDI event --> [ MIDI queue ] --> MIDI synth

SB command --> [ SB queue ] ----> SB engine

GUS event ---> [ GUS queue ] ---> GUS engine
```

Avoid dynamic allocation in real-time-sensitive paths.

On bare metal these queues must be safe across guest trap/protocol handling and hard audio service.

Under hosted execution they must remain correct under the selected threading model.

If both producer and renderer reside on the same CPU/kernel worker thread under a hosted backend, the queue abstraction may internally be simpler, but it should preserve the same observable semantics.

---

# 26. Global Event Ordering

Separate queues do **not** mean independent time universes.

During catch-up, events from different devices must conceptually be applied according to their global timestamps.

Example:

```text
10.100 ms    OPL event
10.300 ms    MIDI event
10.500 ms    SB event
```

Correct conceptual rendering:

```text
render engines to 10.100
apply OPL

render engines to 10.300
apply MIDI

render engines to 10.500
apply SB

continue
```

An implementation may optimize this if individual engines are independent, but it must preserve equivalent temporal behavior.

A straightforward renderer can inspect the head timestamp of every active device queue and select the earliest event boundary.

---

# 27. Event Queue Overflow Must Be Explicit

Never silently drop audio events.

A fixed queue can become full.

The queue API must report this:

```rust
enum PushResult {
    Ok,
    Full,
}
```

Initial recommended policy:

1. Use a generously sized fixed queue.
2. Instrument high-water marks.
3. In debug/development builds, make overflow highly visible.
4. If a queue fills in normal operation, force advancement of the affected device to the current timestamp where safe, freeing historical events, then retry.
5. Do not blindly coalesce events.

Coalescing may be introduced only for event types where equivalence is proven.

For example, two writes to the same OPL register cannot automatically be collapsed if meaningful time elapsed between them.

Silent queue loss is unacceptable because it produces difficult-to-debug audio corruption.

---

# Part VI: Catch-Up Rendering

# 28. Exact Event Placement During Delayed Rendering

Suppose rendering last completed through:

```text
100.000 ms
```

and the next service occurs at:

```text
110.000 ms
```

Events occurred at:

```text
102.137    OPL
103.442    MIDI
106.018    SB
108.731    OPL
```

Render:

```text
100.000 -> 102.137
apply OPL

102.137 -> 103.442
apply MIDI

103.442 -> 106.018
apply SB

106.018 -> 108.731
apply OPL

108.731 -> 110.000
```

This is why a 2 ms scheduler interval does not imply 2 ms guest audio timing.

This behavior must be backend-identical.

---

# 29. Generic Interval Renderer

Conceptually:

```rust
fn render_until(end: AudioTime) {
    while let Some(event) = earliest_pending_event() {
        if event.timestamp >= end {
            break;
        }

        render_all_required_engines_until(event.timestamp);
        apply(event);
    }

    render_all_required_engines_until(end);
}
```

Individual engines may maintain their own current time.

Assertions should detect attempts to render backwards.

---

# Part VII: OPL

# 30. OPL Event Handling

OPL register writes naturally become timestamped events.

```text
DOS OUT
   |
parse register operation
   |
timestamp
   |
OPL queue
```

The OPL engine owns:

- oscillator phase;
- envelopes;
- operator state;
- other continuously evolving synthesis state.

The renderer advances these between register events.

OPL is a good first device for implementing and validating the timestamp architecture because it has no external DMA sample-memory problem.

It is also a useful cross-backend determinism test because the same timestamped register sequence should produce equivalent PCM under metal and hosted execution.

---

# Part VIII: MPU-401 and MIDI

# 31. MPU Protocol Versus MIDI Synthesis

Keep MPU-401 protocol parsing synchronous with guest execution.

Do not unnecessarily move MPU protocol parsing into hard real-time context.

Recommended:

```text
DOS writes MPU byte
       |
       v
MPU parser
       |
complete MIDI message
       |
timestamp
       |
MIDI event queue
```

For example:

```rust
MidiEvent::NoteOn { ... }
MidiEvent::NoteOff { ... }
MidiEvent::ControlChange { ... }
```

The audio-side synthesizer consumes those events.

---

# 32. MIDI Patch Data

SoundFont and patch data should be:

- loaded outside hard real-time context;
- completely initialized before publication;
- resident while active;
- immutable from the audio renderer's perspective.

The bare-metal IRQ path must not:

- open files;
- parse SoundFonts;
- allocate patch objects;
- remap patch memory.

A hosted real-time callback must likewise never perform those operations.

Mutable voice state belongs to the audio renderer.

Hosted environments may have more convenient allocation facilities during setup, but that must not leak into the real-time path.

---

# Part IX: Sound Blaster

# 33. SB Command Handling

SB DSP protocol behavior remains synchronous with guest execution.

Audio-affecting state transitions may become timestamped events.

Examples:

- start playback;
- stop playback;
- pause;
- resume;
- sample-rate change;
- format change;
- speaker enable;
- speaker disable;
- mixer volume;
- DMA mode.

Protocol parsing itself should remain outside hard audio service.

---

# 34. SB DMA Progression Is Not Mixer Progression

This distinction is mandatory:

```text
SB DMA engine advancement
        !=
SB waveform rendering
```

The virtual DMA controller and SB DMA semantics must not advance merely because the software mixer happened to run.

Likewise:

- terminal count;
- auto-init wrapping;
- DMA position;
- virtual SB IRQ generation;

must not become functions of mixer invocation count.

The DMA side models guest hardware transfer semantics.

The renderer models DAC/sample generation.

The selected physical or hosted sink must also not redefine guest-visible SB progression.

Specifically:

```text
SB guest-visible DMA cursor / IRQ timing
        !=
HDA consumed-frame cursor

SB guest-visible DMA cursor / IRQ timing
        !=
SDL/host consumed-frame cursor
```

Sink position may influence whether generated PCM can still be delivered, but not when the emulated SB device logically performs its DMA transfer or raises its guest-visible IRQ.

This is important for cross-sink determinism.

---

# 35. Current Sink-Slaved SB Behavior Must Be Revisited

The current development tree contains sink-position-based pacing logic where real-time sink consumption can influence the emulated SB guest-visible cursor and block IRQ timing.

That existing implementation is useful historical context, but it conflicts with the stronger architecture defined here if it causes guest-visible SB semantics to change with the selected sink.

The target rule is:

```text
guest hardware progression
        follows
AudioTime + emulated device semantics

sink consumption
        follows
transport clock + queue state
```

The implementation work must audit current SB cursor, DMA-count, and block-IRQ code and remove any dependency that makes those guest-visible events derive from real HDA or host playback consumption.

The sink still supplies transport feedback for:

- queue depth;
- headroom;
- pacing correction;
- deadline detection;
- underrun detection.

It does not own emulated SB time.

---

# 36. SB Mutable Guest Memory Problem

Suppose:

```text
100 ms    playback active

105 ms    SB DMA would transfer byte X

108 ms    DOS overwrites guest RAM containing X

110 ms    delayed renderer runs
```

If the renderer reads guest RAM at 110 ms, it sees future memory.

That is incorrect.

---

# 37. SB DMA Staging FIFO

Recommended solution:

```text
guest RAM
    |
    | virtual DMA transfer
    v
SB-owned staging FIFO
    |
    | DAC consumption
    v
SB renderer
    |
    v
PCM
```

Once the virtual DMA controller transfers a byte, copy it into SB-owned storage.

Guest modification afterward does not affect already-transferred data.

This matches the conceptual separation described in the original sound library design:

https://github.com/gerben-stavenga/RetroOS/blob/master/SOUND_LIB_DESIGN.md

---

# 38. SB FIFO Requirements

The FIFO must be:

- preallocated;
- fixed-size;
- permanently mapped on bare metal;
- allocation-free in real-time paths;
- safe for the relevant producer/consumer contexts.

Instrument:

- current fill;
- maximum fill;
- minimum fill;
- overflow count;
- underrun count;
- bytes transferred;
- bytes consumed.

FIFO overflow must have an explicit policy.

Do not silently overwrite unread bytes.

---

# Part X: GUS and Mutable Device-Owned RAM

# 39. GUS Memory Model

GUS differs from SB.

Samples are transferred into device-owned RAM.

```text
guest RAM
    |
GUS DMA/PIO
    |
    v
virtual GUS DRAM
    |
GUS voices
    |
PCM
```

Therefore GUS DRAM should be persistent memory owned by the emulated GUS.

---

# 40. GUS Render Barrier

If guest software modifies GUS sample memory while historical audio still needs to be rendered, first advance GUS to the mutation timestamp.

```rust
fn gus_dram_write(
    now: AudioTime,
    address: usize,
    data: &[u8],
) {
    gus.render_until(now, &mut gus_pcm_queue);

    gus.dram[address..address + data.len()]
        .copy_from_slice(data);
}
```

Conceptually:

```text
100 ms                         104.37 ms
  |--------------------------------|
       render old GUS RAM
                                   |
                                   v
                              mutate RAM
```

Later rendering begins after 104.37 ms and sees the new data.

---

# 41. Why Render Barriers Are Preferred Initially

The render barrier means RetroOS pays the cost of preserving historical memory semantics only when guest software actually modifies mutable sample storage.

Normal playback remains simple.

This is preferable initially to continuously maintaining versioned copies of all GUS sample memory.

---

# 42. GUS Alternatives

For small writes:

```text
timestamped payload event
```

may be appropriate.

For large DMA uploads, copying entire transfers into the event queue is undesirable.

A future high-accuracy implementation could use:

```text
copy-on-write pages
```

or:

```text
generation-versioned sample memory
```

Do not implement this unless required by actual software behavior.

---

# Part XI: Deterministic Audio Service

# 43. Audio Service Runs at Backend-Defined Deterministic Boundaries

The renderer must not merely be scheduled by setting a flag for the next ordinary kernel loop.

That would retain the original unpredictable latency.

The common conceptual operation is:

```text
deterministic backend service opportunity
       |
       v
obtain AudioTime
       |
       v
determine work required
       |
       v
advance engines
       |
       v
mix
       |
       v
submit PCM to sink
```

The backend-specific mechanisms are:

```text
arch-metal

physical timer IRQ
       |
       v
audio service


arch-interp TCG/Unicorn

guest execution slice
       |
virtual AudioTime advances
       |
audio boundary crossed
       |
       v
audio service


arch-interp KVM

real-time backend execution
       |
AudioTime advances
       |
audio boundary crossed
       |
       v
audio service
```

The kernel audio model should not contain separate sound-card semantics for these cases.

---

# 44. Logical Advancement Versus PCM Production

Do not assume:

```text
one service invocation = fixed PCM block
```

This is deliberately wrong:

```rust
fn audio_service() {
    mix_96_frames();
}
```

even if the nominal cadence is 2 ms.

There are two separate calculations.

## Logical source advancement

Determined by:

```text
AudioTime
```

If 7 ms elapsed, source state must logically account for 7 ms.

## Real-time physical output requirement

Determined by:

- sink playback position;
- currently queued valid frames;
- target queue headroom;
- physical deadline;
- pacing/clock reconciliation.

Therefore:

```text
AudioTime determines WHAT interval exists.

Real-time sink state determines WHICH output frames are still useful
and HOW MUCH PCM should be queued.
```

For an offline sink:

```text
AudioTime determines WHAT interval exists
and all requested PCM can normally be retained.
```

---

# 45. Conceptual Audio Service

A conceptual real-time implementation is:

```rust
fn audio_service() {
    let now = AudioTime::now();

    let transport = sink.snapshot_transport_state();

    let oldest_useful =
        transport.oldest_deliverable_audio_time();

    sources.advance_state_through(oldest_useful);

    let render_from =
        max(last_pcm_time, oldest_useful);

    sources.render_interval(render_from, now);

    mixer.mix_available_pcm();

    sink.submit_until_target_headroom();

    sink.service_playback_state(now);
}
```

An offline sink may instead be closer to:

```rust
fn audio_service_offline() {
    let now = AudioTime::now();

    sources.render_interval(last_pcm_time, now);

    mixer.mix_available_pcm();

    sink.write_all_available_pcm();
}
```

This is architectural pseudocode, not a prescribed API.

The implementation may combine or split these operations.

The important part is preserving their responsibilities.

---

# Part XII: Physical Deadlines

# 46. Not All Historical PCM Is Still Useful

Suppose RetroOS is delayed.

Logical timeline:

```text
100 ----------------------------- 120 ms
```

But real-time playback has already consumed output corresponding to:

```text
116 ms
```

Then:

```text
PCM corresponding to <116 ms
```

cannot be delivered anymore.

Generating it would waste real-time service work.

However, device **state** must still be advanced through that interval.

This concept applies to:

- HDA;
- AC97;
- hosted live playback.

It does not apply in the same way to an offline WAV sink because there is no expired DAC deadline.

---

# 47. Advance Without Producing Obsolete PCM

The renderer should support, conceptually:

```text
advance state without retaining PCM
```

for intervals that have already missed their real-time playback deadline.

Then:

```text
100 -> 116
```

may update:

- OPL phases;
- MIDI envelopes;
- voice lifetimes;
- GUS positions;
- SB state;

while discarding the resulting PCM.

Then:

```text
116 -> 120
```

produces PCM that is still deliverable.

This distinction is essential for bounded recovery after long stalls.

---

# 48. Define Oldest Deliverable Time

The real-time sink layer should provide enough information to determine the oldest audio point that can still reach the consumer.

The exact implementation depends on the mapping between:

- `AudioTime`;
- sink frame position;
- queue write position;
- playback/consumer position.

This mapping must be explicit and rebased during preroll/recovery.

Do not infer it from ring indices alone.

For hosted playback, the same rule applies to:

```text
producer ring index
consumer ring index
host playback frame count
```

Offline sinks can report that all logical history remains deliverable.

---

# Part XIII: Real-Time Safety

# 49. Bare-Metal Hard IRQ Restrictions

Everything used directly from the bare-metal audio IRQ must already be prepared.

Do not perform:

- heap allocation;
- filesystem access;
- SoundFont loading;
- paging operations;
- memory mapping;
- BIOS calls;
- blocking mutex acquisition;
- sleeping;
- waiting for another kernel task.

---

# 50. Hosted Real-Time Callback Restrictions

A host audio callback, if used, must be treated as a real-time consumer.

It should not:

- execute DOS emulation;
- parse guest hardware protocols;
- render large catch-up intervals;
- allocate;
- perform filesystem I/O;
- acquire blocking locks;
- wait on the kernel worker;
- call into guest memory.

The preferred hosted shape is:

```text
kernel/audio worker
       |
       | produce canonical PCM
       v
preallocated SPSC ring
       |
       v
host audio callback
       |
       | copy/drain PCM only
       v
host DAC
```

The callback may atomically publish:

- frames consumed;
- underrun state;
- other small transport counters.

The audio renderer should remain on the kernel/interpreter side rather than moving into SDL's callback.

---

# 51. Preallocated Real-Time Working Set

Prepare beforehand:

```text
event queues
SB staging FIFO
OPL state
MIDI synth state
MIDI patch data
GUS state
GUS DRAM
PCM scratch buffers
per-device intermediate PCM where needed
mixer state
HDA DMA/ring buffers
hosted PCM ring
sink state
```

No page fault or allocation should be required to produce the next audio period on bare metal.

A hosted build may have pageable process memory at the operating-system level, but RetroOS should still avoid allocations and unpredictable locks in its real-time audio path.

---

# 52. Minimize Physical Interrupt Disabling

Avoid:

```rust
let flags = irq_save_disable();

do_large_sb_operation();

irq_restore(flags);
```

Instead:

```text
parse operation
calculate result
prepare event

disable physical IRQ
    |
publish tiny queue update
    |
restore IRQ
```

Measure the maximum duration of physical IRQ-disabled regions.

This requirement is specific to `arch-metal`, but the same general principle of keeping synchronization critical sections short applies under hosted execution.

---

# Part XIV: Sink Transport State Machine

# 53. Why Deterministic Rendering Does Not Eliminate Preroll

Deterministic rendering solves:

> When does RetroOS produce logically correct audio?

It does not solve:

> Is a real-time output device currently safe to start?

Starting HDA with only one tiny block available leaves essentially no scheduling margin.

The same is true of a hosted DAC queue.

Therefore preroll remains useful for real-time sinks.

Offline sinks do not require preroll.

---

# 54. Authoritative Real-Time Sink State Machine

Use the conceptual state machine:

```text
                       create
                         |
                         v
                      STOPPED
                         |
                  producer appears
                         |
                         v
                      PREROLL
                         |
                 target depth reached
                         |
                         v
                      RUNNING
                     /       \
                    /         \
           known blocking     actual loss
              operation       of continuity
                 |                 |
                 v                 v
               PAUSED          RECOVERY
                 |                 |
                 |           reset/rebaseline
                 |                 |
                 +--------+--------+
                          |
                          v
                       PREROLL
```

Possible representation:

```rust
enum PlaybackState {
    Stopped,
    PreRoll,
    Running,
    Paused,
    Recovery,
}
```

This state machine is transport-generic.

HDA and a hosted live sink can implement the same states with different device-specific operations.

---

# 55. `Stopped`

Meaning:

- no active real-time playback session;
- sink is not consuming;
- no valid preroll assumption exists.

Transition to `PreRoll` when a source becomes active or playback is requested.

---

# 56. `PreRoll`

Meaning:

- PCM is being generated;
- real-time consumption remains stopped;
- a continuous valid queue is being accumulated.

Start the consumer only after:

```text
queued_valid_frames >= preroll_target
```

Then transition to `Running`.

For HDA this means starting hardware DMA playback.

For a hosted sink this may mean unpausing or starting the host audio device only after the PCM ring has sufficient valid data.

---

# 57. `Running`

Meaning:

- real-time output is consuming PCM;
- RetroOS maintains target headroom;
- queue depth is continuously monitored;
- physical or hosted consumption is measured.

Normal deterministic servicing should keep the sink around its target queue depth.

---

# 58. `Paused`

Meaning:

- playback was intentionally stopped;
- no physical continuity failure necessarily occurred.

Examples:

- known blocking firmware operation;
- explicit kernel policy;
- deliberate pause;
- hosted application lifecycle event requiring intentional stop.

The implementation may preserve or discard buffered PCM depending on the reason for the pause, but this policy must be explicit.

Resume should normally pass through `PreRoll`.

---

# 59. `Recovery`

Meaning:

- real-time transport continuity is no longer trustworthy.

Examples:

- true HDA underrun;
- hosted callback consumed beyond available valid frames;
- hardware consumed beyond valid produced data;
- source history required for reconstruction is unavailable;
- ring/cursor state became invalid.

Recovery should:

1. pause the consumer;
2. discard invalid transport state;
3. rebaseline cursor/write mapping;
4. enter `PreRoll`;
5. accumulate safe PCM;
6. restart.

---

# 60. Offline Sink State

WAV and null sinks do not need the real-time state machine.

A simple conceptual offline sink may be:

```text
inactive
    |
source exists
    |
    v
recording / consuming logically
    |
source ends
    |
    v
inactive
```

It should not fabricate underruns, physical deadlines, or preroll.

This difference belongs in the sink transport, not in DOS device semantics.

---

# Part XV: Preroll Semantics

# 61. Preroll Is About Continuous Valid PCM

Suppose:

```text
12 ms preroll accumulated
```

Then the CPU is delayed 10 ms.

If RetroOS later reconstructs the entire missing interval correctly:

```text
+10 ms valid PCM
```

then:

```text
22 ms valid continuous preroll
```

exists.

Do not discard it merely because one scheduler interval was unusually large.

---

# 62. Never Use Elapsed Gap Alone as Failure

Avoid logic equivalent to:

```rust
if elapsed_ms > MAX_PREROLL_GAP_MS {
    discard_preroll();
}
```

Instead ask:

```text
Was the complete required audio interval reconstructed?
```

This applies to HDA and hosted real-time output.

---

# 63. Explicit Render Outcome

Useful representation:

```rust
enum RenderResult {
    Complete,
    DroppedPastDeadline,
    SourceHistoryUnavailable,
    OutputUnderrun,
}
```

`Complete` means continuity is preserved.

`DroppedPastDeadline` means logical state advanced but some PCM was already too late.

`SourceHistoryUnavailable` means correct reconstruction was impossible.

`OutputUnderrun` means the real-time consumer physically exhausted valid audio.

The latter conditions may require recovery depending on transport state.

Offline sinks should normally never report `DroppedPastDeadline` or `OutputUnderrun`.

---

# Part XVI: Real-Time Sink Clock

# 64. Deterministic Scheduling Does Not Eliminate Clock Drift

The RetroOS logical clock and a real-time playback clock are independent.

On bare metal, RetroOS may nominally generate:

```text
48,000.000 frames/s
```

while HDA consumes:

```text
47,998.5
```

or:

```text
48,002.0
```

frames per second.

A hosted audio device has the same fundamental issue.

Under interactive TCG there can additionally be a larger mismatch between:

```text
virtual guest time
```

and:

```text
host wall time
```

unless execution pacing keeps them near one another.

Without correction, a real-time output queue slowly grows or shrinks.

---

# 65. Sink Pacing

The real-time sink layer should observe:

- physical or hosted frames consumed;
- elapsed logical time;
- queue-depth error.

Use these measurements to maintain target headroom.

Do not simply assume:

```text
48 frames every timer millisecond forever
```

is correct.

For interactive TCG, there are two control problems:

```text
guest execution pacing relative to wall time
```

and:

```text
sink queue-depth correction
```

Keep them conceptually separate.

---

# 66. Avoid Guest Pitch Modulation

Guest synthesis should follow stable `AudioTime`.

Physical or hosted clock correction belongs primarily at the mixer/sink boundary and, for TCG interactive execution, at the execution-pacing boundary.

Do not directly make guest OPL or MIDI time speed up and slow down merely because output queue depth changed slightly.

Possible implementation mechanisms include:

- very small sink-boundary resampling correction;
- fractional frame production;
- pacing based on measured sink consumption;
- host execution throttling for interpreted interactive mode.

The exact method can be chosen after measurements.

---

# Part XVII: HDA Buffering

# 67. HDA Buffering Absorbs Short Stalls

If HDA has:

```text
40 ms
```

of valid PCM ahead of playback, a 10 or 20 ms CPU stall can potentially be hidden.

```text
playback
   |
   v
[---------------- valid queued PCM ----------------]

CPU unavailable

hardware continues consuming
```

When RetroOS returns:

```text
read AudioTime
      |
determine elapsed interval
      |
catch up source state
      |
generate still-useful PCM
      |
restore target headroom
```

---

# 68. HDA Stall Budget

Approximate budget:

```text
available valid headroom
    - CPU stall
    - catch-up execution time
    - safety margin
```

Do not equate reported end-to-end latency with guaranteed minimum physical queue headroom.

Measure the latter.

---

# Part XVIII: Hosted Real-Time Output

# 69. `retroos-play` Should Be a Peer Sink, Not an HDA Emulator

A hosted frontend should not need to emulate a complete HDA controller merely to send RetroOS's canonical PCM to the host operating system.

The preferred architecture is:

```text
                        canonical mixer
                              |
               +--------------+--------------+
               |                             |
           arch-metal                   hosted Play
               |                             |
          HDA transport                HostAudioSink
               |                             |
          DMA / codec                 SPSC PCM ring
                                             |
                                      host audio callback
                                             |
                                          host DAC
```

HDA and `HostAudioSink` implement the same conceptual transport responsibilities.

They do not need the same low-level device API.

---

# 70. Hosted Audio Threading

Current `retroos-play` uses:

```text
main thread
    |
SDL event/presentation loop

worker thread
    |
kernel + interpreter
```

Audio should respect this separation.

A recommended live-audio path is:

```text
kernel/interpreter worker
       |
       | deterministic audio_service()
       |
       v
canonical mixer
       |
       v
preallocated SPSC PCM queue
       |
       +---------------------------+
                                   |
                            SDL/host audio consumer
                                   |
                                   v
                                host DAC
```

The host consumer should not synchronously call back into the worker's emulation state.

Transport counters should cross the boundary through atomics or another bounded nonblocking mechanism.

---

# 71. Hosted Transport Counters

A hosted real-time sink should expose equivalents of:

```text
written_frames
consumed_frames
valid_queued_frames
target_queued_frames
underrun_count
playback_state
```

This makes its transport behavior comparable to HDA.

The mixer and source engines still use `AudioTime`.

---

# 72. Interactive TCG Host Pacing

Without host pacing, instruction-counted virtual time can run much faster or slower than the real DAC clock.

For live playback, the frontend or backend should therefore regulate execution so that:

```text
virtual AudioTime
    approximately tracks
host elapsed time
```

within a reasonable bounded error.

Conceptually:

```text
virtual_time - host_time
        |
        v
pacing error
        |
   +----+----+
   |         |
too far    behind
ahead
   |         |
sleep/yield  run
```

This pacing must not alter the actual timestamps already assigned to guest events.

It controls how quickly virtual time is allowed to advance relative to the host.

---

# 73. Hosted Sink Clock Reconciliation

Even with execution pacing, the host DAC oscillator may differ slightly from nominal time.

The hosted real-time sink should therefore retain the same queue-depth and clock-drift concepts as HDA.

Small residual differences can be corrected at the sink boundary.

Avoid letting the host callback pull the entire emulation timeline directly.

---

# 74. Hosted Offline WAV Output

Headless hosted execution and `retroos-play --wav` should remain valid.

A WAV sink has no independent consumer clock.

Therefore:

```text
guest AudioTime
      |
      v
render complete logical interval
      |
      v
canonical PCM
      |
      v
WAV writer
```

The WAV sink should not force wall-time throttling.

This makes it useful for:

- deterministic testing;
- audio regression comparison;
- offline reproduction;
- cross-backend PCM validation.

---

# Part XIX: True Underrun

# 75. Underrun Cannot Be Repaired Retroactively

If a real-time consumer reaches data that RetroOS has not produced, the playback deadline has already been missed.

HPET can tell RetroOS how much time elapsed.

Instruction-counted TCG time can tell RetroOS where guest state logically belongs.

Timestamped events can restore logical device state.

None of these can recreate sound that the DAC should already have played.

Therefore underrun is a transport recovery event.

---

# 76. Underrun Recovery Sequence

```text
RUNNING
   |
valid queue exhausted
   |
   v
RECOVERY
   |
pause consumer
   |
reset/rebaseline
   |
discard obsolete PCM
   |
   v
PREROLL
   |
build safe queue
   |
   v
RUNNING
```

Do not immediately restart HDA or a hosted sink with one 1 ms or 2 ms block.

---

# Part XX: Blocking Operations

# 77. Known Blocking Operations

Some bare-metal kernel operations may knowingly enter firmware or another environment where RetroOS cannot guarantee timer servicing.

Provide a generic hook such as:

```rust
audio::before_blocking_operation();
```

This is a kernel/sink concept, not a DOS concept.

Hosted backends may also have known operations where the kernel worker will be unavailable for long enough to threaten a live sink.

The same conceptual hook can be reused where appropriate.

---

# 78. Initial Conservative Policy

For an unpredictable real-time blocking operation:

```text
RUNNING
   |
pause real-time sink
   |
PAUSED
   |
enter firmware/blocking operation
   |
return
   |
reconcile AudioTime
   |
prepare new continuous PCM
   |
PREROLL
   |
RUNNING
```

This avoids gambling that existing headroom will survive an unknown stall.

---

# 79. Blocking Operation and Logical Time

Two cases must be distinguished.

## Guest continues to execute while output is paused

Guest events may continue to occur.

Those events must retain timestamps and be reflected when rendering resumes.

## RetroOS itself enters firmware and guest execution stops

No new guest register operations occur during the stall.

However, continuously evolving audio devices may still need to advance according to the chosen time model.

For example:

- MIDI envelopes;
- OPL phases;
- sustained notes;
- GUS voice positions.

If audio corresponding to the blocked interval is intentionally not played, advance those states without retaining obsolete PCM.

This policy should be consistent with the rest of RetroOS's elapsed-time behavior.

Under deterministic TCG execution, if no guest virtual time advances during a host-side pause, those continuous guest-time devices should not be advanced merely because host wall time passed.

This is another reason that `AudioTime`, rather than wall time, must remain authoritative.

---

# 80. Future Blocking Optimization

Later, measurements may permit:

```text
predicted maximum blocking duration
        <
current sink headroom - safety margin
```

to continue playback without pausing.

Do not implement this optimization before the conservative mechanism is proven.

---

# Part XXI: Device Service Independence

# 81. Physical Device Service Is Not PCM Generation

Physical sink maintenance may need to happen even when no PCM is being generated.

Examples may include:

- codec state;
- route changes;
- jack/output configuration;
- deferred device-control operations;
- other hardware housekeeping.

Therefore preserve a conceptual separation:

```text
Device::service()
```

from:

```text
submit_pcm()
```

and from:

```text
render_audio()
```

A sink being:

```text
Paused
```

or:

```text
PreRoll
```

must not automatically prevent necessary non-PCM device servicing.

This belongs in the main architecture, not merely in a compatibility appendix.

---

# 82. Hosted Device Service Is Also Separate

The same distinction applies to hosted transport.

Host-side operations such as:

- reopening an audio device;
- reconfiguring sample format;
- reporting device loss;
- reacting to application lifecycle;
- restarting a callback;

are transport concerns.

They must not be implemented as DOS sound-device operations.

---

# Part XXII: Bounded Catch-Up

# 83. Avoid Unlimited Work in Hard Bare-Metal IRQ Context

Suppose nominal service is:

```text
2 ms
```

but:

```text
60 ms
```

elapsed.

Rendering 60 ms of complex MIDI, OPL, SB, and GUS audio synchronously may itself block physical interrupts for an unacceptable duration.

---

# 84. Hosted Catch-Up Must Also Be Bounded

Hosted execution is not constrained by a physical IRQ in exactly the same way, but unlimited catch-up can still:

- starve the SDL frontend;
- starve the live audio producer;
- increase latency;
- prevent useful guest progress;
- cause a feedback loop of further underruns.

Therefore catch-up policy should be common even though the exact execution budget may differ by backend.

---

# 85. Catch-Up Limit

Start on bare metal with an instrumented limit such as:

```rust
const MAX_IRQ_AUDIO_CATCHUP_MS: u64 = 10;
```

This value is provisional.

Profile before finalizing it.

Hosted builds may use a separate execution-time budget, but should preserve the same deadline-aware semantics.

Do not encode the budget into guest-visible timing.

---

# 86. Catch-Up Policy

For each delayed real-time service:

1. Read current `AudioTime`.
2. Read real-time sink position.
3. Determine oldest still-deliverable output time.
4. Advance device state through any already-obsolete interval without retaining PCM.
5. Render deliverable history.
6. Stop or recover if source history is unavailable.
7. Submit enough PCM to restore target sink headroom.
8. Bound total real-time service work.

If a backlog cannot be safely completed inside the service budget, do not recursively create another latency problem by rendering unlimited obsolete PCM.

For an offline sink, step 2 and deadline dropping are unnecessary.

---

# Part XXIII: Personality-Neutral PCM

# 87. Generic Source Interface

A future interface might resemble:

```rust
trait AudioSource {
    fn advance_to(
        &mut self,
        time: AudioTime,
        mode: RenderMode,
        output: &mut [Frame],
    );
}
```

where:

```rust
enum RenderMode {
    ProducePcm,
    AdvanceOnly,
}
```

This is only illustrative.

The architecture needs both capabilities:

- advance state and produce PCM;
- advance state while discarding PCM that missed its deadline.

---

# 88. DOS Aggregate Source

A DOS personality may internally combine:

```text
SB
OPL
MIDI
GUS
```

into one or more PCM source streams.

The generic mixer should not need to know how those streams were produced.

---

# 89. Linux Personality

A future Linux personality could expose PCM streams from an ALSA-compatible implementation:

```text
Linux process
    |
ALSA personality API
    |
PCM buffer/stream
    |
canonical mixer
```

The sink transport remains unchanged.

This is an important reason to keep preroll and HDA recovery below the DOS emulation layer.

The same Linux personality should also work under `arch-interp` with a hosted sink without acquiring HDA-specific logic.

---

# Part XXIV: Sink-Neutral PCM

# 90. Generic Real-Time Sink Interface

A conceptual real-time interface may expose operations equivalent to:

```rust
trait RealTimeAudioSink {
    fn snapshot_transport_state(&self) -> TransportState;

    fn submit(&mut self, frames: &[Frame]);

    fn start(&mut self);

    fn pause(&mut self);

    fn reset_transport(&mut self);

    fn service(&mut self);
}
```

`TransportState` might include:

```rust
struct TransportState {
    written_frames: u64,
    consumed_frames: u64,
    queued_valid_frames: u64,
    target_frames: u64,
    playback_state: PlaybackState,
}
```

This is illustrative.

HDA and a hosted live sink need not share identical implementation objects if that creates awkward dependencies.

They should share the same semantics.

---

# 91. Offline Sink Interface

Offline sinks need a simpler contract:

```rust
trait OfflineAudioSink {
    fn write(&mut self, frames: &[Frame]);
}
```

Possible implementations:

```text
WAV
raw PCM
null
test capture
```

Offline output must not make guest-visible device timing depend on host write throughput.

---

# Part XXV: Instrumentation

# 92. Timer and Backend-Time Metrics

Track on bare metal:

```text
timer IRQ count
maximum IRQ interval
HPET-derived elapsed time
reconciled/missing tick count
maximum observed firmware stall
audio service count
```

Track under TCG/Unicorn:

```text
retired guest instructions
virtual AudioTime
audio service count
maximum virtual interval between services
host wall time per virtual millisecond
pacing lead/lag
```

Track under KVM:

```text
elapsed host time
audio service count
maximum service interval
```

---

# 93. Audio Service Metrics

Track:

```text
average execution time
maximum execution time
maximum catch-up interval
number of bounded catch-ups
number of intervals requiring AdvanceOnly
frames rendered
frames discarded past deadline
```

Keep backend-specific wall-time cost separate from logical interval size.

---

# 94. Event Queue Metrics

Per device:

```text
current queue depth
high-water mark
queue capacity
overflow count
maximum events consumed in one audio service
oldest queued event age
```

Queue overflow should be obvious during testing.

---

# 95. SB DMA Metrics

Track:

```text
FIFO capacity
FIFO current fill
FIFO high-water mark
FIFO low-water mark
FIFO overflow count
FIFO underrun count
DMA bytes transferred
DAC bytes consumed
terminal-count events
virtual SB IRQ count
```

---

# 96. GUS Metrics

Track:

```text
render-barrier count
frames generated by render barriers
maximum render-barrier cost
sample-memory writes
DMA uploads
active voice count
```

---

# 97. Real-Time Sink Metrics

Track:

```text
playback / consumer position
software write position
valid queued frames
target queued frames
minimum observed headroom
maximum observed headroom
physical/host consumption rate
estimated clock drift
```

For HDA also track relevant DMA/BDL cursor diagnostics.

For hosted live audio also track:

```text
callback count
callback requested frames
host-ring underrun count
producer/consumer contention count
```

---

# 98. State Machine Metrics

Track:

```text
preroll count
average preroll duration
maximum preroll duration
intentional pause count
recovery count
true underrun count
source-history-loss count
past-deadline drop count
```

---

# 99. Hosted Pacing Metrics

For interactive TCG:

```text
virtual AudioTime
host wall time
virtual lead
virtual lag
maximum lead
maximum lag
sleep/yield count
host audio queue depth
```

These metrics should make it possible to distinguish:

```text
emulator running too fast
```

from:

```text
audio renderer too slow
```

from:

```text
host device clock drift
```

---

# Part XXVI: Implementation Plan

# Phase 1: Baseline Current Behavior

Before modifying architecture:

1. Locate every current audio pump.
2. Locate every place that advances the software mixer.
3. Locate HDA write and playback cursor handling.
4. Locate the physical 1 kHz timer path.
5. Locate HPET handling.
6. Locate all physical IRQ disable/restore paths relevant to sound.
7. Locate SB DMA progression.
8. Locate OPL register handling.
9. Locate MPU/MIDI parsing and synthesis.
10. Locate GUS sample memory and voice advancement.
11. Document buffer ownership.
12. Measure HDA queue depth.
13. Add baseline timing instrumentation.
14. Locate `arch-interp` timer and virtual-time handling.
15. Locate TCG retired-instruction accounting.
16. Locate KVM elapsed-time handling.
17. Locate current hosted audio output attachment.
18. Locate current WAV port-window or offline PCM path.
19. Locate current `retroos-play` thread boundaries.
20. Determine whether a live hosted PCM consumer exists in the exact branch being modified.
21. Audit current sink-position-driven SB/DMA behavior.

Do not change behavior yet.

---

# Phase 2: Define Backend-Neutral `AudioTime`

Implement the common monotonic time abstraction.

Required operations should include equivalents of:

```rust
AudioTime::now()

AudioTime::duration_since(...)

frames_between(...)
```

Verify monotonic behavior.

Verify use from bare-metal IRQ context.

Verify use from hosted guest-I/O handling.

Do not hardcode HPET into the public abstraction.

---

# Phase 3: Implement `arch-metal` AudioTime

Use a real monotonic source.

Prefer HPET where available.

Provide an appropriate fallback.

Validate that the audio layer sees elapsed time rather than merely delivered interrupt count.

---

# Phase 4: Integrate HPET Correction

Incorporate elapsed-time reconciliation based on the development work around:

https://github.com/nistvan86/RetroOS/commit/65dfcf20dabafd2eb2f85df7d38fa1750974dd16

Do not blindly copy the commit if surrounding code has changed.

Validate the principle:

```text
elapsed time != delivered timer IRQ count
```

under the USB/SMM reproduction case.

---

# Phase 5: Implement `arch-interp` AudioTime

Map hosted backends into the same `AudioTime` abstraction.

TCG/Unicorn:

```text
retired instructions
        |
        v
deterministic virtual time
        |
        v
AudioTime
```

KVM:

```text
real elapsed time
        |
        v
AudioTime
```

Do not change TCG to wall time merely to satisfy live audio.

---

# Phase 6: Define Backend-Neutral Audio Service Boundaries

Create a common way to determine when deterministic audio service is due.

The consumer should conceptually receive:

```rust
audio_service(now: AudioTime)
```

without caring whether `now` was reached through:

- LAPIC IRQ;
- PIT IRQ;
- TCG execution slice;
- KVM elapsed time.

---

# Phase 7: Implement Sink State Machine

Add:

```rust
Stopped
PreRoll
Running
Paused
Recovery
```

for real-time sinks without changing mixer scheduling yet.

Implement startup preroll.

Implement explicit pause.

Implement recovery and re-preroll.

Instrument all transitions.

Preserve HDA-specific mechanics behind this state machine.

---

# Phase 8: Add Blocking-Operation Hook

Add a generic kernel audio hook for known potentially blocking operations.

Initially implement conservative:

```text
Running -> Paused -> PreRoll -> Running
```

behavior.

Do not optimize based on estimated headroom yet.

---

# Phase 9: Implement Timestamp Queue Primitive

Implement a preallocated fixed queue suitable for timestamped events.

Requirements:

- no allocation after initialization;
- explicit full condition;
- memory ordering appropriate for producer/consumer contexts;
- high-water instrumentation;
- no silent overwrite.

---

# Phase 10: Convert OPL First

Change:

```text
guest write -> renderer mutation
```

into:

```text
guest write
   |
parse
   |
timestamp
   |
queue
```

Move continuously evolving OPL state to the renderer side where practical.

Verify identical event timing under metal and hosted execution.

---

# Phase 11: Implement Interval-Aware OPL

Add the ability to render OPL between arbitrary `AudioTime` points.

Test delayed rendering.

Verify events retain their proper sample positions.

Compare deterministic WAV output across repeated TCG runs.

---

# Phase 12: Implement Cross-Queue Ordering

Before adding more devices, implement the mechanism that finds the earliest pending timestamp among active device queues.

Test synthetic ordering:

```text
OPL  10.100
MIDI 10.200
SB   10.300
OPL  10.400
```

Verify correct boundaries.

---

# Phase 13: Convert MIDI

Keep MPU parsing synchronous.

Publish completed timestamped MIDI operations.

Move synthesizer state to audio ownership.

Make patch memory immutable and resident.

Profile high-polyphony rendering.

---

# Phase 14: Convert SB Commands

Keep DSP protocol parsing synchronous.

Publish timestamped audio state changes.

Do not change DMA semantics yet.

---

# Phase 15: Decouple SB Guest Timing from Sink Consumption

Audit existing logic that derives SB DMA position, block completion, or guest-visible IRQ timing from sink `consumed` counters.

Replace it with timing derived from:

```text
AudioTime
+
virtual DMA/device semantics
```

Retain sink-consumption data only for transport management.

Verify that changing between:

```text
HDA
hosted live sink
WAV
null
```

does not alter the guest-visible SB DMA/IRQ timeline.

---

# Phase 16: Implement SB DMA Staging

Add the SB staging FIFO.

Make virtual DMA transfer populate it independently of mixer cadence and sink cadence.

Verify:

- auto-init;
- wrapping;
- terminal count;
- virtual IRQ timing;
- guest memory overwrite behavior.

Test that already-transferred bytes remain historically correct.

---

# Phase 17: Convert GUS Memory Handling

Make GUS sample RAM explicitly device-owned.

Add render barriers before relevant mutations.

Use a private/intermediate GUS PCM queue if barrier-generated PCM must wait for the global mixer.

Do not call the complete global mixer from a VM86 GUS memory write.

---

# Phase 18: Add `AdvanceOnly`

Provide a way for every continuously evolving engine to advance state without retaining PCM.

This is required for audio that has already missed its real-time playback deadline.

Verify state after:

```text
advance 50 ms with no PCM
```

matches state after:

```text
render 50 ms and discard PCM
```

within the expected numerical behavior.

---

# Phase 19: Audit Bare-Metal IRQ Working Set

Verify all bare-metal audio IRQ dependencies are:

- preallocated;
- resident;
- nonblocking;
- allocation-free.

Add debug assertions where feasible.

---

# Phase 20: Reduce Physical IRQ-Off Regions

Search:

```text
cli
irq_save_disable
locks
interrupt masking
```

Measure maximum duration.

Refactor sound paths so IRQ-off regions ideally contain only event publication or tiny atomic state updates.

---

# Phase 21: Move `arch-metal` Audio Service to Timer IRQ

Initially use nominal 500 Hz servicing from the 1 kHz physical timer.

Do not use timer count as logical time.

On each service:

```text
read AudioTime
read sink state
calculate deadlines
advance/render sources
mix
submit
service sink state
```

---

# Phase 22: Add `arch-interp` Deterministic Audio Service

Use backend execution/time boundaries rather than the ordinary kernel event loop as the authoritative audio scheduler.

TCG/Unicorn:

```text
advance retired-instruction time
        |
cross audio service boundary
        |
audio_service(AudioTime)
```

KVM:

```text
advance elapsed real time
        |
cross audio service boundary
        |
audio_service(AudioTime)
```

Use the same source and mixer code as metal.

---

# Phase 23: Remove Event-Loop Audio Dependence

Once deterministic scheduling is stable, remove the ordinary event loop as the mechanism responsible for keeping real-time sinks fed.

The event loop may still:

- handle guest operations;
- publish events;
- service unrelated kernel work.

It must not be required for PCM continuity.

---

# Phase 24: Implement Sink Deadline Mapping

Establish explicit mapping between:

```text
AudioTime
```

and:

```text
real-time sink frame timeline
```

Provide enough information to calculate:

```text
oldest_deliverable_audio_time
```

Rebaseline this mapping during preroll and recovery.

Do this for HDA first.

Use the same conceptual model for the hosted live sink.

---

# Phase 25: Implement Target Headroom

A real-time sink should request enough PCM to maintain a target queue depth.

Do not generate a fixed number of output frames merely because a service invocation happened.

Track target versus actual queue depth.

---

# Phase 26: Add Hardware Clock Reconciliation

Measure physical HDA consumption.

Estimate drift relative to `AudioTime`.

Add gentle pacing/rate reconciliation.

Verify guest pitch remains stable.

---

# Phase 27: Implement Hosted Offline Sink Cleanly

Preserve or refactor existing WAV output so it consumes canonical PCM without pretending to be a real-time device.

Ensure:

```text
no preroll
no underrun
no real-time deadline dropping
```

for the offline path.

Use this mode as an audio regression oracle.

---

# Phase 28: Implement Hosted Real-Time Sink

If the current branch does not already have a complete live sink, add one.

Preferred path:

```text
canonical mixer
      |
preallocated SPSC queue
      |
host audio callback
```

Expose:

```text
written frames
consumed frames
queue depth
underrun
playback state
```

Keep the callback free of emulation work.

---

# Phase 29: Add Interactive TCG Pacing

For live `retroos-play` under TCG/Unicorn, regulate virtual execution against wall time.

Do not change instruction-counted `AudioTime`.

Measure:

```text
virtual lead/lag
host queue depth
underruns
```

Use sleep/yield/throttle behavior outside guest device semantics.

---

# Phase 30: Add Hosted Sink Clock Reconciliation

Once basic interactive pacing works, measure residual drift between virtual time and host DAC consumption.

Apply small correction at the sink boundary if needed.

Do not modulate guest OPL/MIDI time.

---

# Phase 31: Implement Deadline-Aware Catch-Up

For a delayed real-time service:

```text
logical last rendered: 100 ms
now:                   120 ms
oldest deliverable:    116 ms
```

perform:

```text
100 -> 116
AdvanceOnly

116 -> 120
ProducePcm
```

Then restore sink headroom.

The same algorithm should work for HDA and hosted live audio.

Offline sinks render the complete interval instead.

---

# Phase 32: Add Catch-Up Bound

Measure worst-case IRQ execution on metal.

Measure worst-case service execution in hosted mode.

Introduce safe bounds.

Ensure a large historical backlog cannot monopolize physical interrupt context or the hosted CPU worker.

---

# Phase 33: Stress Event Queues

Generate heavy:

- OPL writes;
- MIDI traffic;
- SB commands;
- GUS register traffic.

Measure high-water marks.

Deliberately use artificially small queues in tests to verify overflow behavior.

No event should disappear silently.

Run the same logical tests under metal where practical and under `arch-interp`.

---

# Phase 34: Stress Mutable Memory

Test:

- SB DMA source rewrite during playback;
- SB auto-init;
- GUS sample modifications while voices play;
- GUS DMA uploads;
- repeated render barriers.

Verify historical correctness.

---

# Phase 35: Stress Firmware Stalls

Reproduce the USB/SMM issue that motivated HPET correction.

Artificially test delays of:

```text
1 ms
2 ms
5 ms
10 ms
20 ms
40 ms
60 ms
```

Verify behavior transitions naturally from:

```text
normal catch-up
```

to:

```text
deadline dropping
```

to:

```text
true recovery
```

as headroom is exhausted.

---

# Phase 36: Stress Hosted Stalls

Artificially stall the kernel/interpreter worker while a hosted live sink runs.

Test:

```text
1 ms
2 ms
5 ms
10 ms
20 ms
40 ms
60 ms
```

Verify:

- host callback continues independently;
- queue depth decreases predictably;
- reconstructable history remains valid;
- underrun enters recovery;
- guest state catches up through `AudioTime`;
- no callback calls into guest emulation.

---

# Phase 37: Test Preroll

Test:

- initial playback;
- short delayed render during preroll;
- long but reconstructable delay during preroll;
- pause/resume;
- true underrun;
- source-history loss.

Verify long elapsed time alone never invalidates continuous preroll.

Run equivalent tests on HDA and hosted live output.

---

# Phase 38: Test Blocking Operations

Test known firmware calls.

Verify:

```text
Running
 -> Paused
 -> firmware
 -> reconcile
 -> PreRoll
 -> Running
```

Verify no stale HDA cursor/ring assumptions survive the transition.

Where applicable, test equivalent intentional hosted pauses.

---

# Phase 39: Tune Service Frequency

Compare:

```text
1000 Hz
500 Hz
250 Hz
```

Measure:

- IRQ overhead on metal;
- hosted service overhead;
- maximum handler/service duration;
- source event pressure;
- HDA headroom;
- hosted queue headroom;
- catch-up frequency;
- underruns;
- latency.

Choose based on measurements.

---

# Phase 40: Tune Preroll

Measure actual hardware and hosted-device behavior.

Select preroll based on:

- minimum observed headroom;
- firmware stall distribution;
- hosted scheduling jitter;
- catch-up cost;
- desired latency.

Do not select it merely because existing total audio latency happens to be around a similar value.

Different real-time sinks may legitimately have different preroll targets.

---

# Phase 41: Validate PIT Fallback

Run the architecture without LAPIC/HPET assumptions where supported.

Verify the same logical architecture remains functional.

Precision may differ, but device APIs and sink behavior should not fork into a completely separate design.

---

# Phase 42: Validate TCG Determinism

Run the same DOS workload repeatedly under TCG/Unicorn with WAV output.

Verify:

- identical or acceptably deterministic event timelines;
- identical SB DMA progression;
- identical virtual IRQ timing;
- identical PCM where deterministic DSP implementations permit it.

Wall-clock runtime may differ without changing guest `AudioTime`.

---

# Phase 43: Validate Cross-Sink Guest Semantics

Run the same workload with:

```text
WAV
null
hosted live
HDA
```

where feasible.

Verify guest-visible device behavior is unchanged.

Specifically compare:

- SB DMA counters;
- SB block IRQ points;
- OPL write timing;
- MIDI event timestamps;
- GUS progression.

Transport latency may differ.

Guest semantics must not.

---

# Phase 44: Validate Hosted KVM

Run `retroos-play` through the KVM-backed `arch-interp` variant where supported.

Verify:

- `AudioTime` follows real elapsed backend time;
- the same source/mixer architecture is used;
- hosted sink transport remains independent;
- no TCG-specific pacing logic is incorrectly required.

---

# Phase 45: Formalize Generic PCM Sources

Once DOS audio is stable, expose a generic source abstraction.

Ensure a future Linux personality can provide PCM without depending on DOS emulation internals.

---

# Phase 46: Formalize Generic Sink Semantics

Once HDA and hosted audio are stable, formalize the common transport concepts:

```text
queue depth
written frames
consumed frames
preroll
pause
recovery
clock observation
deadline mapping
```

Do not force HDA register concepts into the generic interface.

---

# Phase 47: Optional HDA IRQ Work

Only after timer-driven audio is stable should HDA completion interrupts be reconsidered.

HDA IRQ could replace or supplement the scheduler wakeup on supported hardware.

It must not change:

- `AudioTime`;
- timestamped source semantics;
- mixer architecture;
- preroll;
- recovery;
- sink pacing.

Only the wakeup mechanism changes.

---

# Part XXVII: Required Test Invariants

# 100. Timing Invariant

A guest event timestamp does not change because the mixer ran late.

---

# 101. Backend Invariant

The same guest operation at the same logical `AudioTime` has the same emulated audio-device meaning under:

```text
arch-metal
arch-interp TCG/Unicorn
arch-interp KVM
```

---

# 102. DMA Invariant

SB bytes already transferred by virtual DMA do not change if DOS later modifies guest RAM.

---

# 103. GUS Memory Invariant

Audio before a GUS memory mutation observes old data.

Audio after the mutation observes new data.

---

# 104. Queue Invariant

A full event queue never silently drops or overwrites an event.

---

# 105. Scheduler Invariant

Changing mixer cadence from 1 ms to 2 ms must not change guest-visible event timing.

Changing the backend mechanism that invokes service must not change guest-visible event timing.

---

# 106. Sink Invariant

Real-time playback never intentionally starts without the configured continuous preroll.

---

# 107. Offline Sink Invariant

An offline sink never introduces fake real-time deadlines, preroll, or underrun behavior into guest device semantics.

---

# 108. Recovery Invariant

A true real-time underrun never resumes directly into `Running`.

It passes through recovery and preroll.

---

# 109. Gap Invariant

A large elapsed scheduler interval does not automatically cause recovery.

If history is reconstructable and physical deadlines were not missed, continuity remains valid.

---

# 110. Deadline Invariant

PCM that can no longer reach a real-time DAC is not needlessly generated.

Logical device state still advances through that time.

Offline output retains the full logical history instead.

---

# 111. Personality Invariant

HDA output code and hosted output code do not require DOS, VM86, SB, OPL, MIDI, or GUS concepts.

---

# 112. Architecture Invariant

DOS source engines and the canonical mixer do not require:

```text
HPET
LAPIC
PIT
Unicorn
KVM
SDL
```

They depend on architecture-neutral time and service abstractions.

---

# 113. IRQ Invariant

Normal bare-metal audio rendering requires no allocation, filesystem access, paging operation, BIOS call, or blocking lock.

---

# 114. Hosted Callback Invariant

A host audio callback does not execute guest emulation or acquire a blocking dependency on the kernel/interpreter worker.

---

# 115. TCG Time Invariant

Changing host CPU performance must not directly change TCG guest `AudioTime`.

Guest time remains derived from the deterministic virtual-time model.

---

# 116. TCG Pacing Invariant

Interactive host pacing may control how quickly TCG virtual time advances relative to wall time.

It must not rewrite timestamps or change guest-visible audio-device semantics.

---

# 117. Sink Independence Invariant

Guest-visible SB DMA counts and SB virtual IRQ timing must not depend on whether the active sink is:

```text
HDA
AC97
hosted live audio
WAV
null
```

---

# 118. Transport Clock Invariant

A real-time sink's consumed-frame cursor is transport state.

It is not the authoritative guest hardware clock.

---

# Appendix A: Migrating `experiment/audio-preroll-resume-gate`

The experimental branch is:

https://github.com/nistvan86/RetroOS/tree/experiment/audio-preroll-resume-gate

The main body of this document is authoritative.

The branch should be treated as an existing partial implementation, not as the source of architecture.

## A.1 Retain

Retain where compatible:

- playback-state concepts;
- preroll;
- explicit pause;
- distinction between pause and complete halt;
- underrun recovery;
- HDA reset/rebaseline mechanisms;
- blocking-operation hooks;
- HDA cursor diagnostics;
- queue-depth measurements;
- physical-consumption feedback;
- pacing concepts;
- device servicing independent of PCM generation.

## A.2 Replace Event-Loop Scheduling

Any existing audio advancement that relies on ordinary kernel event-loop cadence should become subordinate to the deterministic backend scheduler.

On metal this means the physical timer path.

On hosted execution this means architecture-provided deterministic service boundaries.

The event loop should no longer be required to keep real-time output fed.

## A.3 Remove Elapsed-Gap Preroll Heuristics

Remove logic equivalent to:

```rust
if elapsed_ms > MAX_PREROLL_GAP_MS {
    reset_preroll();
}
```

Replace it with continuity-based decisions.

A 20 ms delay followed by correct reconstruction is still continuous audio.

## A.4 Rework Producer-Behind Detection

Base producer-behind decisions on:

- physical or hosted playback cursor;
- valid write position;
- available headroom;
- missed physical deadline;
- unavailable source history.

Do not infer failure from irregular kernel event-loop timing.

## A.5 Retain Pacing Concept

The branch's pacing work remains useful because deterministic scheduling does not synchronize the physical HDA oscillator to RetroOS's time source.

Rework pacing as necessary to fit the explicit `AudioTime`/sink-clock separation.

Do not use sink pacing to redefine guest-visible SB DMA timing.

## A.6 Retain Blocking Hooks

Keep blocking-operation handling initially.

Make it use the authoritative:

```text
Running -> Paused -> PreRoll -> Running
```

transport model.

## A.7 Recommended Branch Migration Sequence

When starting specifically from this branch:

1. Preserve working preroll and pause behavior.
2. Preserve useful HDA diagnostics.
3. Add backend-neutral `AudioTime`.
4. Integrate HPET reconciliation for metal.
5. Add hosted `AudioTime` providers.
6. Remove elapsed-gap assumptions.
7. Add timestamp queue primitive.
8. Convert OPL.
9. Implement global event ordering.
10. Convert MIDI.
11. Convert SB commands.
12. Decouple SB guest-visible timing from sink consumption.
13. Implement SB staging FIFO.
14. Implement GUS render barriers.
15. Implement `AdvanceOnly`.
16. Audit bare-metal IRQ safety.
17. Move metal rendering to the physical timer.
18. Add deterministic hosted rendering boundaries.
19. Remove event-loop dependency.
20. Establish explicit sink deadline mapping.
21. Rework pacing around measured physical consumption.
22. Add or reconcile hosted real-time sink behavior.
23. Add interactive TCG execution pacing.
24. Replace producer-behind heuristics with physical deadline checks.
25. Stress recovery.
26. Tune cadence.
27. Tune preroll.
28. remove obsolete branch-specific workarounds.

At completion, the branch should conform to the architecture in the main body.

---

# Appendix B: Initial Development Parameters

Use these only as starting values:

```text
arch-metal physical timer:
    1000 Hz

initial audio service:
    500 Hz

nominal service interval:
    2 ms

nominal frames at 48 kHz:
    96

initial maximum bare-metal IRQ catch-up:
    approximately 10 ms

preroll:
    determine through measurement
    expect order of tens of milliseconds

arch-metal time authority:
    HPET where available
    appropriate monotonic fallback otherwise

arch-interp TCG time authority:
    deterministic retired-instruction virtual time

current TCG modeled timing:
    approximately 6000 retired guest instructions per ms

arch-interp KVM time authority:
    real elapsed time

interactive TCG:
    pace virtual execution toward host wall time
    without changing guest AudioTime
```

Do not turn these numbers into device semantics.

---

# Appendix C: Final Ownership Summary

```text
ARCHITECTURE BACKEND
--------------------
AudioTime source
audio service opportunity

arch-metal:
    HPET / monotonic fallback
    physical timer IRQ

arch-interp TCG:
    retired-instruction virtual time
    deterministic execution boundaries

arch-interp KVM:
    real elapsed time
    hosted execution boundaries


DOS / VM86 side
----------------
guest I/O protocol handling
SB DSP parsing
MPU parsing
DMA controller semantics
timestamps
event publication


DOS audio renderer side
-----------------------
OPL synthesis
MIDI synthesis
SB DAC/audio state
GUS voices
timestamp consumption
interval rendering


Canonical mixer
---------------
PCM source combination
volume
panning
canonical format
output PCM generation


Real-time sink transport
------------------------
HDA / AC97 / hosted live sink
write cursor
consumer cursor
queue depth
preroll
pause
recovery
playback clock measurement
pacing


HDA-specific transport
----------------------
DMA buffers
BDL
codec
hardware cursor
hardware start/stop/reset


Hosted live transport
---------------------
preallocated PCM ring
host consumer callback
atomic consumed position
host playback start/stop
host-device clock


Offline sink
------------
WAV
null
deterministic capture
no real-time deadline


Shared immutable data
---------------------
SoundFonts
MIDI patches
lookup tables
immutable sample data


Special mutable data
--------------------
SB guest RAM
    -> virtual DMA
    -> staging FIFO

GUS sample RAM
    -> device-owned memory
    -> render barrier before mutation
```

---

# Appendix D: Architectural Checklist for New Audio Devices

When adding another emulated sound device, answer these questions explicitly.

1. Which operations are guest-visible discrete state changes?
2. Which of those need timestamps?
3. Which state evolves continuously with `AudioTime`?
4. Does the device read externally mutable memory?
5. If yes, when does real hardware logically take ownership of that data?
6. Should the emulator use staging, a render barrier, payload events, or memory versioning?
7. Can the engine advance without producing PCM?
8. Can every renderer dependency be accessed safely from bare-metal hard IRQ context?
9. Can every hosted real-time dependency operate without blocking the host audio consumer?
10. What is the maximum event rate?
11. What happens if its event queue fills?
12. Does it need an intermediate PCM queue?
13. Does any guest-visible IRQ/DMA behavior currently depend accidentally on mixer cadence?
14. Does any guest-visible IRQ/DMA behavior currently depend accidentally on sink playback position?
15. Can it render arbitrary intervals rather than fixed pump-sized blocks?
16. Does its state remain correct after a 20 or 50 ms `AdvanceOnly` operation?
17. Does it behave identically under `arch-metal` and `arch-interp` for the same `AudioTime` event sequence?
18. Can it run with an offline sink?
19. Can it run with no sink at all while preserving guest-visible timing?
20. Does any part of its implementation incorrectly assume HPET, LAPIC, SDL, Unicorn, or KVM?

Do not integrate the device into deterministic scheduling until these questions have explicit answers.

---

# Appendix E: Architectural Checklist for New Sinks

When adding another PCM sink, answer these questions explicitly.

1. Is the sink real-time or offline?
2. Does it have an independent playback clock?
3. Can it report frames written?
4. Can it report frames consumed?
5. What is its minimum practical queue depth?
6. Does it require preroll?
7. How is an underrun detected?
8. How is recovery performed?
9. How is the `AudioTime` to sink-frame mapping established?
10. How is that mapping rebased?
11. Does the sink require callback-thread restrictions?
12. Does the sink perform resampling?
13. How is long-term clock drift handled?
14. Can it pause intentionally?
15. Can non-PCM device servicing continue while paused?
16. Does the sink ever influence guest-visible device timing?
17. If yes, that dependency must be removed unless it models an actual guest-visible device contract.
18. Can the sink be replaced with WAV/null without changing DOS device semantics?

---

# Appendix F: Backend Test Matrix

At minimum, validate these configurations where supported:

| Backend | Execution | Sink | Purpose |
|---|---|---|---|
| `arch-metal` | native | HDA | primary physical real-time path |
| `arch-metal` | native | AC97 | alternate physical real-time path |
| `arch-interp` | TCG/Unicorn | WAV | deterministic offline reference |
| `arch-interp` | TCG/Unicorn | null | timing without output dependency |
| `arch-interp` | TCG/Unicorn | hosted live | interactive Play path |
| `arch-interp` | KVM | hosted live | hosted native-speed path |
| `arch-interp` | KVM | WAV | hosted/offline compatibility |

For the same DOS audio workload, compare guest-visible:

```text
DMA positions
terminal counts
virtual IRQ timing
OPL event timestamps
MIDI event timestamps
GUS register/memory timing
```

These must not change merely because the sink changes.

PCM output may differ slightly where:

- sample-rate conversion differs;
- physical sink correction is applied;
- implementation-specific floating/fixed-point differences exist.

The logical event timeline must remain invariant.

---

# Appendix G: Current `arch-interp` and `Play` Integration Notes

Current relevant repository references:

https://github.com/nistvan86/RetroOS/blob/master/arch-interp/README.md

https://github.com/nistvan86/RetroOS/blob/master/arch-interp/src/machine.rs

https://github.com/nistvan86/RetroOS/blob/master/play/src/main.rs

https://github.com/nistvan86/RetroOS/blob/master/play/BUILD.bazel

The present architecture describes `arch-interp` as a full alternate implementation of the kernel-facing architecture interface.

Current TCG/Unicorn timer behavior uses retired guest instructions as the source of guest-perceived time.

The current code models approximately:

```text
6 MIPS
```

through:

```rust
VIRT_INSTR_PER_MS = 6_000;
```

The KVM build uses elapsed host real time for its equivalent timer.

This distinction should be retained behind `AudioTime`.

The Play frontend is an SDL application layered over `arch-interp`.

The inspected frontend code places the SDL loop on the main thread and the kernel/interpreter on a worker thread.

This is a good fit for an asynchronous hosted audio transport.

The inspected `play/src/main.rs` explicitly exposes:

```text
--wav FILE
```

and attaches canonical audio to WAV for offline checking.

If real-time audio is implemented elsewhere or has changed since this revision, reuse that implementation where it already matches the transport model.

Do not create a duplicate hosted sink merely because this document describes one conceptually.

The architectural requirement is the interface and behavior, not a specific SDL API.

---

# Appendix H: Migration of Existing Sink-Slaved Pacing

The current sound implementation contains useful concepts around:

```text
written frames
consumed frames
minimum fill
sink pacing
```

These concepts should not be discarded.

They should be divided into two roles.

## H.1 Retain for transport

Use sink consumption for:

```text
queue-depth measurement
target headroom
underrun detection
transport drift
deadline calculation
sink recovery
```

## H.2 Remove from guest hardware authority

Do not use sink consumption as the authoritative source for:

```text
SB DMA transfer timing
SB block completion timing
SB guest-visible IRQ timing
OPL time
MIDI time
GUS time
```

Those belong to:

```text
AudioTime
+
emulated hardware state
```

## H.3 Why this matters

Otherwise:

```text
same DOS program
      |
      +-- HDA sink
      |
      +-- WAV sink
      |
      +-- hosted SDL sink
```

could observe different emulated Sound Blaster timing.

That would violate the intended architecture.

---

# Appendix I: Core Development Rule

The central rule of this architecture is:

> Guest-visible hardware operations occur when the guest performs them. Waveform generation may happen later, but it must reproduce those operations at their original `AudioTime`. The backend decides how `AudioTime` advances and when deterministic audio service can run. A real-time sink may consume on yet another clock, and transport safety must be managed independently through buffering, preroll, pacing, deadlines, pause, and recovery. Offline sinks retain the complete logical PCM without imposing a real-time playback deadline.

In condensed form:

```text
guest timing
    !=
render scheduling
    !=
backend wakeup mechanism
    !=
real-time playback timing
    !=
transport safety
    !=
host execution pacing
```

The architecture should preserve these boundaries throughout implementation.

The backend-specific specialization should remain narrow:

```text
arch-metal
    supplies physical time + timer service

arch-interp TCG
    supplies deterministic virtual time + execution service boundaries

arch-interp KVM
    supplies elapsed real time + hosted execution service boundaries
```

Everything above that boundary should reuse the same:

```text
timestamp queues
device engines
SB staging
GUS barriers
interval renderer
AdvanceOnly logic
canonical mixer
sink-neutral PCM
```

Everything below the canonical mixer should remain free to implement:

```text
HDA
AC97
hosted real-time audio
WAV
null
```

without changing guest-visible sound-device semantics.