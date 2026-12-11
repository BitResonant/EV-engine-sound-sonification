# EV engine sound sonification

A real-time synthesis engine that turns live vehicle telemetry into an interior engine sound for electric vehicles. A Python bridge reads RPM, engine load and speed from the OBD-II port and streams them over OSC to a hybrid wavetable/granular engine in Max MSP. The system was tested on the road.

[Matteo Caruso Linardon](https://carusolinardon.com) led the research and DSP development. Road testing was done with Gabriele Piscanec, who provided the test vehicle and drove all recorded sessions.

Project page: https://carusolinardon.com/ev-engine-sound

[![License: CC BY-NC-SA 4.0](https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[▶ Road test on YouTube](https://youtu.be/57LZ0kxlU8A): the live OBD-II to OSC stream driving the Max MSP engine in a moving car.

[![Road test video on YouTube](https://img.youtube.com/vi/57LZ0kxlU8A/mqdefault.jpg)](https://youtu.be/57LZ0kxlU8A)

Across 18 recorded drives, a new telemetry frame arrives every 96 ms, while the DSP needs a value every 1.33 ms. About 72 audio blocks pass between one frame and the next, and occasionally 191. Most of the engineering went into building a continuous, believable control signal from that stream and deciding how the sound behaves when a frame arrives late.

## At a glance

- Telemetry arrives every 96 ms and the DSP runs on 1.33 ms blocks. Bridging that [72-block gap](#telemetry-arrives-72-audio-blocks-apart), measured over 22,367 frames, took more work than the synthesis itself.
- The pitch dropouts in the recordings fall on a [128-frame grid](#lost-frames). That pattern separates an acquisition-stack artefact from the gear-change zeros of the test car, which are far more common.
- A fourth OBD-II parameter would cost [16% of the live frame rate](#why-three-parameters). This is why the engine uses three, and why reverse gear has no dedicated sound.
- The granular layer runs 36 voices, [the lowest count that produced the intended texture](#cpu-cost). The count was kept low with constrained hardware in mind; the profiling section describes what has and hasn't been measured.
- All telemetry figures in this document can be regenerated with [`analyze_telemetry.py`](#analysing-recorded-telemetry), which uses only the Python standard library.
- A conservatory examination panel listened to the system [from inside the moving car](#examination-in-the-car). That evaluation and its limits are described below.

> **Scope.** This is an interior, driver-facing sound. Exterior pedestrian-warning sound (AVAS) is outside the scope of the project, and no regulatory compliance is claimed. The prototype was developed on a combustion test vehicle, whose telemetry stands in for an EV's (see [Scope and limits](#scope-and-limits)).

## Design intent

A combustion engine gives the driver information that no instrument shows. Its pitch and roughness report speed and effort continuously, and drivers act on that report without thinking about it: they shift gear, ease off, or drive more gently when the engine audibly strains. An electric vehicle removes this channel.

The project aims to restore it. The sound should let a driver estimate speed and effort peripherally, the way engine noise already does, and keep them connected to the machine. Single-speed EVs have no gear change for this feedback to prompt; multi-speed electric drivetrains would give it a concrete task again.

The synthesis design follows from this goal. Speed and effort need to be heard as separate sensations, so they are mapped to independent perceptual axes. The result also needs to be heard as a single source, the voice of the car, and the FX chain exists to make the layers fuse.

> This is a design position. No user study was run, and no claim is made that the system measurably improves driving behaviour. What has been tested is that it works on the road.

---

## Contents

- [Design intent](#design-intent)
- [System data flow](#system-data-flow)
- [Real-time engineering](#real-time-engineering)
  - [Telemetry arrives 72 audio blocks apart](#telemetry-arrives-72-audio-blocks-apart)
  - [Why three parameters](#why-three-parameters)
  - [Two signals with different behaviour](#two-signals-with-different-behaviour)
  - [Lost frames](#lost-frames)
  - [CPU cost](#cpu-cost)
- [Max/MSP patch](#maxmsp-patch)
  - [Earlier approaches](#earlier-approaches)
  - [Wavetable module](#wavetable-module)
  - [Granular module](#granular-module)
  - [FX chain](#fx-chain)
- [Validation](#validation)
  - [Recorded scenarios](#recorded-scenarios)
  - [Findings from the recordings](#findings-from-the-recordings)
  - [Findings from the road](#findings-from-the-road)
  - [Examination in the car](#examination-in-the-car)
  - [Coverage](#coverage)
- [Scope and limits](#scope-and-limits)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Project structure](#project-structure)
- [Usage](#usage)
  - [Live operation with a vehicle](#live-operation-with-a-vehicle)
  - [Testing with recorded data](#testing-with-recorded-data)
  - [Recording new vehicle data](#recording-new-vehicle-data)
  - [Analysing recorded telemetry](#analysing-recorded-telemetry)
- [Data format](#data-format)
- [Test datasets](#test-datasets)
- [Dependencies](#dependencies)
- [Troubleshooting](#troubleshooting)
- [Development workflow](#development-workflow)
- [Notes](#notes)

---

## System data flow

```mermaid
flowchart TD
    A["Vehicle ECU"] -->|OBD-II protocol| B["vLinker Adapter\n(USB Serial)"]
    CSV["CSV Test Files\ndata-tools/CSV_files/"] -->|play_data.py| OSC
    B -->|"live_data.py\nlive_data_universal.py"| OSC["OSC /car · UDP 127.0.0.1:5005\n[rpm, load, speed]\n~20 Hz live · 10.4 Hz replay"]

    OSC --> SYNTH

    subgraph SYNTH ["Max MSP Synthesis Engine"]
        direction TB
        WT["Wavetable Module\n(Melodic Core)"]
        GR["Granular Module\n(Organic Texture)"]
        FX["FX Matrix\n(Spectral & Spatial Cohesion)"]
        WT --> FX
        GR --> FX
    end

    FX --> OUT["Audio Output"]
```

---

## Real-time engineering

### Telemetry arrives 72 audio blocks apart

OBD-II is a request/response protocol: the bridge asks for one parameter and waits for the ECU to answer. The ECU pushes nothing on its own. Measured over 22,367 frames across 18 drives (35.8 minutes of telemetry):

| | measured |
| --- | --- |
| Median frame interval | 96 ms (10.4 Hz effective) |
| Standard deviation | 2.5 ms |
| 99th percentile | 98 ms |
| Worst case | 254 ms (2.65× the median) |
| Frames later than 100 ms | 162 (0.72%) |
| Frames later than 150 ms | 9 (0.04%) |
| Audio blocks between frames (64 smp @ 48 kHz) | median 72, worst 191 |

For a polled serial protocol the link is stable: 2.5 ms of deviation on a 96 ms period. The rare outliers reach 2.65× the median, so the interpolation has to cope with a frame arriving nearly three times late. The audio engine runs about seventy times faster than its input, which puts almost all of the system's latency in the acquisition path.

The 96 ms period comes from the protocol. `rec_data.py` issues three blocking queries and then sleeps a fixed 50 ms, so the time above that sleep is protocol cost: 15.3 ms per PID round-trip.

### Why three parameters

Three sequential PID round-trips take about 46 ms, so 50 ms is the shortest round period this link can sustain. That limit fixed the parameter budget before any mapping was designed.

The engine is driven by RPM, engine load and speed. Queries are sequential and blocking, so each extra parameter adds a full round-trip to each frame:

| PIDs requested | Live bridge | Recorder |
| --- | --- | --- |
| 3 (current) | 20.0 Hz | 10.4 Hz |
| 4 | 16.3 Hz | 9.0 Hz |
| 5 | 13.0 Hz | 7.9 Hz |
| 6 | 10.9 Hz | 7.0 Hz |

A fourth parameter costs 16% of the live frame rate, which means lower resolution on the three signals that carry the sound. Three parameters was the point where the trade stopped paying off.

The live bridge holds 20 Hz because it subtracts query time from its 50 ms target (`wait_time = max(0, 0.05 - elapsed)`). With three PIDs taking about 46 ms, about 4 ms of headroom is left, so a fourth parameter would miss the deadline outright.

The three values travel in one OSC message (`/car` with three arguments). Each frame is atomic: Max never receives an update where RPM has advanced and speed hasn't, which would drive the wavetable and granular layers from two different moments.

### Two signals with different behaviour

The three inputs misbehave in different ways, so each needs its own smoothing.

| Signal | Distinct values | Frames that change | p99 jump | Max jump |
| --- | --- | --- | --- | --- |
| RPM | 2078 | 94.8% | 183 | 1959 |
| Engine load | 234 | 41.8% | 30.6 | 89.4 |
| Speed | 121 | 18.0% | 1.0 | 54.0 |

**Speed moves in steps.** It arrives as integer km/h and changes on fewer than one frame in five. At steady cruise it holds one value for 5 to 8 frames on average, and in the longest case measured for 48 consecutive frames (4.6 seconds):

| Run | Distinct values | Longest hold |
| --- | --- | --- |
| `03_CAL_Cruising_30kmh` | 4 | 48 frames (4.6 s) |
| `04_CAL_Cruising_50kmh` | 13 | 45 frames (4.3 s) |
| `05_CAL_Cruising_90kmh` | 13 | 22 frames (2.1 s) |
| `14_Highway_max_speed` | 49 | 30 frames (2.9 s) |

Speed drives the granular buffer read position at 1 s ≡ 10 km/h, so a 1 km/h increment moves the read position by 0.1 s at once and changes the timbre abruptly. With raw values, a steady cruise would sound frozen for seconds and then jump. The patch uses 22 `line` / `line~` objects to ramp between successive values when a new frame lands.

**RPM changes constantly.** It moves on 94.8% of frames, with a 99th-percentile jump of 183 RPM and a largest single-frame jump of 1959 RPM. Here the smoothing has to absorb spikes while keeping acceleration feeling immediate.

### Lost frames

When a value arrives as zero, `extract_value()` passes it through, and the same zero is substituted when the ECU returns nothing. In both cases the synthesiser is told the engine has stopped: pitch collapses for one frame, then recovers. For a sound meant to track engine state, this is the most audible artefact in the system.

Two separate causes produce it, and only one appears in the recorded data.

**On the road, zeros arrive at each gear change.** On the combustion test vehicle the reported value drops to zero at each shift and the sound dives with it. This is the common case, and it can be heard in the road test video. It was left unpatched because the target vehicle class is single-speed, and an EV without a gearbox never produces it (see [Scope and limits](#scope-and-limits)).

**In the recorded corpus, zeros are rare and periodic.** The 18 recordings contain 43 frames reporting zero RPM while the vehicle is moving. Since that is physically impossible, these are lost responses, and they share a pattern unrelated to driving:

- each event lasts one frame, never two in a row;
- on the next frame the value is back within about 3% of the previous reading;
- RPM, speed and engine load are never zero in the same frame;
- events appear only after about 4.5 minutes of continuous session, so only the two longest runs contain any;
- all intervals between events are multiples of 128 frames (128, 256, 384, 512).

A 128-frame grid points to the acquisition stack. The recordings can't explain why these zeros are so much rarer than on the road: the recorder polls at 10.4 Hz, the live bridge at 20 Hz, and no live session was logged with timestamps for comparison. The relationship between the two populations is left open.

### CPU cost

Measured on a MacBook Pro (M4 Pro, 24 GB, mains power), macOS 26.5.2, Max at 48 kHz, Overdrive off, Scheduler in Audio Interrupt off, CoreAudio built-in output. The figures are Max's DSP reading, the share of the audio callback deadline used (system-wide CPU was not measured). The stimulus is `14_Highway_max_speed`, the heaviest run in the corpus (76.2% mean engine load, 65% of frames above 80%, highest mean RPM), replayed through `play_data.py`. Three repetitions per configuration, sampled at 4 Hz via `adstatus cpu`.

| `poly~` voices | Vector | Mean CPU | Peak CPU |
| --- | --- | --- | --- |
| DSP on, no telemetry | 64 | 1.00% | 1% |
| 12 | 64 | 1.00% | 1% |
| 24 | 64 | 1.09% | 2% |
| 36 (shipping) | 64 | 2.00% | 2% |
| 48 | 64 | 2.00% | 2% |
| 64 | 64 | 3.00% | 3% |
| 36 | 256 | 2.90% | 3% |

On this hardware CPU is no constraint. Cost grows linearly with allocated voices, about 0.04 points per voice (one percentage point per 25 voices), with no knee in the tested range. A line through the endpoints predicts 1.46% at 24 voices and 2.38% at 48, and both round to what the meter showed. Going from 36 to 64 voices would cost one extra percentage point. The [36-voice count](#granular-module) was set by ear and kept for hardware this measurement doesn't cover; the benchmark shows the shape of the cost, linear in allocated voices with no threshold.

The larger buffer performs worse. Raising the vector from 64 to 256 samples increased CPU from 2.00% to 2.90% and quadrupled output latency (1.33 ms to 5.33 ms at 48 kHz). A likely reason is that an active `poly~` voice is computed for a whole vector, so short grains waste a larger share of a long block. This patch is cheaper at low latency, so 256 samples has no advantage here. The mechanism comes from a single comparison and was not isolated.

Over a 13-minute run (`17_ENV_Suburban`, 36 voices, vector 64) the mean was 2.13% and the peak 3%, with no drift over the session.

Max reports DSP load in steps of about 1%, and the whole experiment spans three of them. A reading of 2.00% means all samples read 2. Repeatability was good (0.13 points of spread across the 24-voice runs, 0.04 across the 256-vector runs), so the trend holds, but the data supports nothing finer than "linear, about 0.04 points per voice".

The CPU figures can be reproduced from the configuration above but aren't scripted. End-to-end latency was never instrumented, because the acquisition path dominates it by about two orders of magnitude. Timing and CPU figures are measurements; the perceptual claims below are the judgement of the developer and the driver, and are labelled as such.

---

## Max/MSP patch

The engine runs two synthesis methods in parallel. The wavetable core gives a pitched, harmonic identity under precise control; the granular layer adds the roughness and unpredictability that keep the sound from feeling synthetic. The FX chain fuses the two into one perceived source.

`engineV1.maxpat` holds 469 objects, three of them at the top level. The engine is split into three module subpatchers, each self-contained and testable on its own against replayed telemetry. All stages are stereo, two in and two out.

```mermaid
flowchart TD
    OSC["OSC /car\n[rpm, load, speed]"]

    subgraph WT ["p Wavetable_modules"]
        direction TB
        BL["p buffers_load"]
        M1["p module_1\nEngine A · dyad"]
        M2["p module_2\nEngine B · tetrad"]
        BL --> M1
        BL --> M2
    end

    subgraph GR ["p granular_module"]
        POLY["poly~ granular 36\n(granular.maxpat)"]
    end

    subgraph FX ["p FX"]
        direction TB
        OD["overdrive~"]
        RES["p Physical_Resonators"]
        ER["p early_reflections"]
        OD --> RES
        RES --> ER
    end

    OSC --> WT
    OSC --> GR
    WT --> FX
    GR --> FX
    FX --> OUT["Audio Output"]
```

The voice count is set in the patch as an object argument, `poly~ granular 36`. The granular voice lives in `granular.maxpat`, a separate 41-object file.

> **On the perceptual language below.** Words like *hollowness*, *tension* and *urgency* describe what each mapping is intended to produce and what two listeners heard on the road. They are design rationale, without psychoacoustic measurement or user testing (see [Scope and limits](#scope-and-limits)). The measured claims in this document are limited to [timing and CPU](#real-time-engineering).

### Earlier approaches

FM synthesis was tried first and set aside on timbre. It drifted easily into inharmonic, metallic sounds, and its results were predictable yet hard to steer. The project needed an organic, slightly rustic character, and FM was hard to shape in that direction.

Physical modelling was prototyped and dropped. It was expensive, but the deciding factor was robustness. A physical model stays stable while its inputs remain in the range it was tuned for, and this input is a polled stream with 1959 RPM jumps between frames and occasional hard zeros. With input known to misbehave, a method that odd values can push into unstable states was a poor fit.

Wavetable and granular synthesis degrade more gracefully: a bad value gives a wrong sound and the engine stays stable. The telemetry measurements led directly to this choice.

### Wavetable module

Wavetable synthesis builds chordal material efficiently and exposes two independent parameters: chord pitch, driven by RPM, and brightness, driven by engine load through the scan position in the table. Speed and effort move on separate perceptual axes.

Two engines run on separate lookup tables, interpolated in real time:

- **Engine A (dyad).** At low speed, a stable anchor on a major third. As speed rises the interval opens to a perfect fifth, an emptier sound meant to hold back resolution during acceleration.
- **Engine B (tetrad).** A spectrally richer table set as a major seventh. Above 100 km/h the chord becomes a minor seventh, meant to add inner tension and urgency.

Each engine is a detuned stereo pair. Each wavetable runs twice, the copies panned slightly left and right of centre and detuned against each other. Engine load drives the detune, so the beating between the pair carries most of the sense of effort: the patch maps it as `scale 0. 100. 1. 8`, and load from idle to full moves the sound from about 1 Hz of slow shimmer to 8 Hz of agitation. Effort is heard through beat rate, brightness and the widening stereo image as the pair drifts apart.

The signal path is stereo from the wavetable and granular modules through the FX chain to `dac~`.

Telemetry mapping:

- **RPM** drives the wavetable read position, the fundamental frequency, and the balance of upper partials against the fundamental. Low RPM favours f0 for a dark, warm timbre; high RPM brings in brilliance. The frequency mapping was tuned by ear so the wavetable and granular layers rise and fall together in pitch. No spectral measurement was taken to verify the alignment.
- **Engine load** sets the detune between the two copies of each wavetable, and with it the beat rate (1 to 8 Hz), as well as the scan position (`scale 0. 100. 0. 0.6`) that governs brightness.
- **Speed** crossfades Engine A into Engine B. At low speed the dyad dominates; at high speed the denser, unresolved tetrad takes over.

### Granular module

The granular layer adds friction, mechanical breath and roughness, the slightly rustic quality of a combustion engine that a wavetable alone can't produce.

- **Voice allocation.** 36 parallel instances of a custom granular voice in `poly~`. 36 is the lowest count that produced the intended texture density, and more voices added nothing audible. The count was kept at that level on the assumption that voice count matters on the constrained hardware a production system would run on. [Desktop profiling](#cpu-cost) can't confirm or rule this out: on an M4 Pro the difference between 36 and 64 voices is about one percentage point. The saving on embedded targets remains an assumption. Voices are computed and unmuted only for the length of a grain's window and muted as soon as it ends. The vector-size result suggests this activation scheme matters, since it becomes less effective as the block grows.
- **Buffer mapping.** Grains are read from a 22-second stereo buffer (`Audio_files/granular.wav`) at 1 s ≡ 10 km/h, so timbre follows speed. The 22 seconds cover 220 km/h, sized for the target vehicle class; the test car peaked at 122 km/h.
  - *Low speed:* grains come from the early part of the buffer, harmonically rich, smooth and warm.
  - *High speed:* the read window moves to the later part, which is inharmonic, dense and rough.
- **Parameter windowing.** Each voice draws from a stochastic window updated by speed, so the micro-structure never repeats identically.
- **Stereo placement.** Each grain gets a random stereo position when triggered, mapped to no telemetry value. In the wavetable layer width carries information; here it decorrelates. 36 voices on a centred image would sum into a narrow point source, and scattering them keeps the texture wide and separate from the centre of the wavetable chord.
- **Telemetry mapping.** RPM controls grain playback speed and transposition, keeping the texture tuned to the wavetable core. Engine load sets trigger density and grain duration: low load gives sparse, long, overlapping grains and a smooth envelope; high load gives dense, very short grains and a sense of urgency.

### FX chain

The FX stage makes the two synthesis methods sound like one source. If the listener hears two separate voices, the car sounds like it has a soundtrack. For the same reason the wavetable and granular layers are locked to a constant frequency ratio: shared pitch motion is the first condition for perceptual fusion, and the FX chain handles the rest.

1. **Overdrive.** Two instances of Max's stock `overdrive~` saturate both engines identically, so the same added harmonics appear in both and give the ear a shared cue to group them. The patch comment reads: *"saturation to generate identical harmonics to both modules to glue them together."*
2. **Resonant filterbank.** A multi-channel filter array models the cavity resonances of a chassis. Both engines pass through the same static formant peaks and gain a shared structural signature.
3. **Early reflections.** A short stereo tapped-delay matrix places the result in a small, concrete space, so the sound belongs to the cabin.

---

## Validation

### Recorded scenarios

All drives were recorded to CSV before any tuning, to build a reproducible iteration loop. `play_data.py` replays telemetry to Max with its original timing, so a patch change can be judged against the same 4.6-second speed hold or the same load spike that exposed a problem, without booking a car, a driver and a road. The 18 runs total 35.8 minutes and cover calibration, dynamics, stress and environment cases.

### Findings from the recordings

**Reverse gear can't be detected.** In reverse, speed is reported as a positive number, and nothing in the three-parameter stream separates reversing from driving forward. A reverse sound would need a fourth PID, which costs 16% of the frame rate (see [Why three parameters](#why-three-parameters)), plus logic to infer gear state, which adds latency to each frame. The feature was dropped.

**Gear changes zero the telemetry.** On the combustion test vehicle the reported value falls to zero at each shift and the sound dives with it, as heard in the demo video. It is the most noticeable artefact in the system, and it was left as is because the target vehicle class has no gearbox.

**The dropouts in the recordings have a separate cause.** The zeros in the CSV corpus fall on a 128-frame grid, which sets them apart from the gear-change zeros. The timestamps in the recordings made this visible; from the driver's seat the two sound the same.

### Findings from the road

Two issues appeared only on the road, and both led to changes in the patch:

- **Sound at a standstill was tiring.** With the car stopped, the sound kept playing at full level, and over a session this tired both the developer and the driver. A level reduction at standstill was added.
- **The car's speakers changed the balance.** The vehicle's audio system flattened the band where engine effort was audible, and the load mapping that was clear on headphones barely registered in the cabin. The timbre was rebalanced brighter to compensate.

### Examination in the car

The project was submitted for a conservatory examination in electronic music. The panel, three faculty members of the electronic music department, were driven for 15 to 20 minutes of ordinary mixed driving with the system running live in the cabin.

The assessment was positive and specifically supported the informative intent: the panel reported that the sound conveyed speed and effort as designed.

The evaluation took place in the real deployment context, and it has limits. The panel members were passengers, so they didn't perform the driving task the feedback is meant to support. There were three of them, with no task and no control condition, and they were grading the work while judging it.

### Coverage

- **Speed range is limited by the motorway speed limit.** One of the 18 runs (`14_Highway_max_speed`) goes above 100 km/h, so the major-seventh to minor-seventh transition rests on a single recording: 31 seconds above the threshold, peaking at 122 km/h as reported by the ECU (130 km/h on the dashboard, the Italian motorway limit). The two figures agree, since speedometers are required to over-read. The ECU value is the true one and is what the synthesis engine receives. Public roads don't allow coverage beyond this.
- **One vehicle.** All 22,367 frames come from a single combustion test car. Frame rate, PID latency and value ranges will differ on other vehicles.
- **CPU was measured on one fast machine.** 1 to 3% of the audio deadline on an M4 Pro says little about an automotive head unit, where the same patch could plausibly cost an order of magnitude more. The voice-count headroom shown [above](#cpu-cost) applies to a laptop. On an embedded target the 36-voice limit may be the economic constraint it was first assumed to be. Nothing has been profiled on deployment-class hardware.
- **Perceptual judgements are not instrumented.** All timbral decisions were made by ear, by two listeners. End-to-end latency was not measured either. The road test video is unedited, so the delay between throttle input and sound response can be seen in real time, and it reads as immediate.
- **No user study.** The claim that this feedback helps a driver estimate speed and effort rests on first-hand report. The driver, Gabriele Piscanec, confirmed at the wheel that he could hear engine effort as intended, and the [examination panel](#examination-in-the-car) reported the same. There was no task, no control condition, and no participants beyond the people who built the system and the people grading it, so the premise remains untested.

---

## Scope and limits

These are deliberate choices, each with its reason:

- **Interior sound only.** The system is a driver-facing interior sound. Exterior pedestrian-warning sound (AVAS) is outside its scope, and no regulatory compliance is claimed.
- **No reverse sound.** Dropped for the bandwidth and latency reasons above.
- **The zero-value pitch artefact is left unpatched.** Its main cause is the gearbox of the combustion test car, and the target vehicles (single-speed EVs) have no gear change to produce it. This reasoning doesn't cover the rarer [128-frame periodic dropouts](#lost-frames), which come from the acquisition stack and occur on any vehicle. Those remain open and are documented here.
- **Mapping ranges are vehicle-specific.** RPM range, load reporting and speed resolution vary between vehicles, so the mappings need rescaling for each car. The test vehicle was the only one available.
- **Recorded and live rates differ.** `rec_data.py` sleeps a fixed 50 ms after its queries (period = `query + 50 ms` ≈ 96 ms); `live_data.py` sleeps the remainder of a 50 ms target (period = `max(query, 50 ms)` = 50 ms). Replay matches the recordings, while the live vehicle is driven at about twice that rate. A shared target period in both scripts would fix this in one line, but aligning to 50 ms would invalidate the 18 recordings, so the asymmetry was kept. It also has an upside: with about 4 ms of headroom the live loop drifts between 50 and 90+ ms, while the recorder holds 96 ms within 2.5 ms, and for a control signal whose ramp times follow the expected frame interval, a stable period works better than a fast one.

---

The rest of this document is operational reference: installation, usage, data format and troubleshooting.

## Prerequisites

- **Hardware:** a vehicle with OBD-II diagnostics and a vLinker serial adapter
- **Software:** Python 3.7 or later, Max 8 or later
- **Connectivity:** a free USB serial port (e.g. `COM8` on Windows, `/dev/ttyUSB0` on macOS/Linux)

## Installation

### macOS

```bash
bash setup/install_mac.sh
```

### Windows

```cmd
setup\install_windows.bat
```

The installer creates a Python virtual environment at `.venv/`, installs the dependencies from `setup/requirements.txt`, and removes macOS metadata files (`.DS_Store`).

## Project structure

Core files (root):

- `engineV1.maxpat`: main synthesis engine (wavetable layers and effects)
- `granular.maxpat`: granular voice used by `poly~`
- `live_data.py`: real-time OBD-II to OSC bridge
- `live_data_universal.py`: OBD-II to OSC bridge with automatic protocol and serial port detection
- `Wavetables/`: audio assets for the wavetable layers
- `Audio_files/`: granular source material

Setup (`setup/`):

- `requirements.txt`: Python dependencies
- `install_mac.sh`: macOS setup script
- `install_windows.bat`: Windows setup script

Data tools (`data-tools/`):

- `play_data.py`: CSV playback to OSC, for testing without a vehicle
- `rec_data.py`: OBD-II recording to CSV
- `analyze_telemetry.py`: timing, resolution and dropout analysis of the recordings
- `CSV_files/`: 18 recorded driving scenarios
- `Data Acquisition Protocol.pdf`: OBD-II protocol documentation and signal specifications

## Usage

### Live operation with a vehicle

For most vehicles, use `live_data_universal.py`, which detects both the serial port and the OBD protocol.

To use auto-detection, leave `PORT = None`:

```python
PORT = None                 # Automatic serial port detection
BAUD = 115200               # Standard baud rate for vLinker
```

If the script can't connect, it prints the detected serial ports and asks you to set `PORT` manually:

```python
PORT = "COM8"              # Serial port override (Windows)
# or
PORT = "/dev/ttyUSB0"      # Serial port override (macOS/Linux)
```

Then activate the environment and start the bridge:

```bash
source .venv/bin/activate
python live_data_universal.py
```

`live_data.py` is the original fixed-port version, with explicit `PORT`, `BAUD` and `PROTOCOL` settings.

The bridge connects to the vehicle and streams telemetry to Max MSP at `127.0.0.1:5005` via OSC.

### Testing with recorded data

Recorded datasets let you work on the Max patch without a vehicle.

1. Set the CSV file in `data-tools/play_data.py`:

```python
CSV_PATH = r"./CSV_files"           # Folder containing CSV files
FILENAME = "01_CAL_Pilot_Run_Check.csv"  # Choose any test dataset
```

2. Run the playback:

```bash
cd data-tools
python play_data.py
```

Telemetry is replayed with its original timing, including the jitter and the dropped frames.

### Recording new vehicle data

1. Set the port and save location in `data-tools/rec_data.py`:

```python
PORT = "COM8"              # Serial port (same as live_data.py)
SAVE_PATH = r"./CSV_files"  # Where to save recorded CSV
FILENAME = f"my_recording.csv"  # Unique filename
```

2. Start recording:

```bash
cd data-tools
python rec_data.py
```

Press `Ctrl+C` to stop. The CSV is saved in `SAVE_PATH` with timestamp, RPM, engine load and speed columns.

`rec_data.py` sleeps a fixed 50 ms after its queries, so recordings run at about 10.4 Hz while `live_data.py` targets 20 Hz. This is intentional (see [Scope and limits](#scope-and-limits)): leaving it unchanged keeps new recordings comparable with the existing 18 datasets.

### Analysing recorded telemetry

All telemetry figures in this README come from the CSV files in this repository and can be regenerated with:

```bash
cd data-tools
python analyze_telemetry.py
```

The script reports the effective frame rate and jitter per run, the cost of one OBD-II round-trip and the projected cost of additional PIDs, control-signal quantisation and per-frame movement, and the structure of dropped frames. It uses only the standard library, so it runs without the virtual environment.

## Data format

All CSV files use this structure:

```csv
timestamp,rpm,engine_load,speed
0.000,850,15.3,0
0.096,850,15.3,0
0.192,860,16.1,2
...
```

- **timestamp:** elapsed time in seconds (starts at 0.0, ~96 ms steps)
- **rpm:** engine RPM (0 to 4123 observed across the datasets)
- **engine_load:** engine load percentage (0 to 100%, ~0.39% resolution)
- **speed:** vehicle speed in km/h (integer resolution, 0 to 122 observed)

## Test datasets

`data-tools/CSV_files/` contains 18 recorded driving scenarios, 35.8 minutes of telemetry in total:

- **Calibration (CAL):** idle, steady cruising at 30/50/90 km/h, pilot run, power cycle
- **Dynamics (DYN):** acceleration at 25/50/100% throttle, coast-down, direction change, parking manoeuvres
- **Stress (STR):** uphill climb, downhill descent, traction load spikes
- **Environment (ENV):** city-centre and suburban driving, highway max speed

They include the two behaviours that shaped the engine: the multi-second speed holds at steady cruise (`03` to `05`, `14`) and the periodic dropped frames that appear only in sessions longer than about 4.5 minutes (`16`, `17`).

## Dependencies

- `python-obd>=0.7.1`: OBD-II communication with the vehicle ECU
- `python-osc>=1.8.0`: OSC client for Max MSP
- `pyserial>=3.5`: serial communication with the vLinker adapter
- `Max 8+`: audio synthesis (not installed by pip)

`analyze_telemetry.py` needs none of these.

## Troubleshooting

### "Unable to connect to the car"

- Check that the vLinker is powered and connected to the USB port
- Check that `PORT` matches your serial port (Device Manager on Windows, `ls /dev/tty*` on macOS/Linux)
- Make sure the vehicle is in the "on" or "ready" state

### "error: File not found" in play_data.py

- Check that `CSV_PATH` and `FILENAME` are correct and the file exists
- Try absolute paths if relative paths fail

### OSC messages not reaching Max MSP

- Check that the Max patch is listening on port `5005`
- Confirm `UDP_IP = "127.0.0.1"` in the Python script
- Check that the firewall allows UDP on port 5005

### The pitch drops to nothing for an instant

This is expected on the current build and has two causes. On a vehicle with a gearbox it happens at each shift; the target vehicle class is single-speed, so it is left as is. Separately, sessions longer than about 4.5 minutes show a single dropped frame roughly every 12.3 seconds, caused by the acquisition stack. Both are described in [Lost frames](#lost-frames).

## Development workflow

1. **Prototype:** iterate on the Max patch against recorded CSV data with `play_data.py`
2. **Analyse:** check what the data does with `analyze_telemetry.py` before looking for a problem in the patch
3. **Validate:** test with a live vehicle across different driving scenarios
4. **Record:** capture new cases with `rec_data.py`
5. **Refine:** return to step 1

## Notes

- `live_data.py` uses Protocol 7 (CAN 29-bit), hardcoded for vLinker compatibility; `live_data_universal.py` detects the protocol automatically
- The effective sampling rate is 10.4 Hz (96 ms median interval) for the recorded datasets and about 20 Hz for the live bridge, because the two scripts compute their sleep differently (see [Recording new vehicle data](#recording-new-vehicle-data))
- OSC messages go to the address `/car` with payload `[rpm, load, speed]`
- All Python scripts except `analyze_telemetry.py` need the virtual environment active: `source .venv/bin/activate`

## License

This project is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) (Attribution-NonCommercial-ShareAlike). You can use and modify it, including the code, patches and audio assets, as long as you credit Matteo Caruso Linardon, don't use it commercially, and release any derivative under the same license. See [LICENSE](LICENSE) for the full terms.
