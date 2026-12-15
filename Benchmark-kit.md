The benchmark kit is a single directory of terminal tools for repeatable Swiftlight measurements on your own Mac. You prepare it once from source checkouts, copy it to the Mac you want to measure, and run it there with only Python: no source checkout, Xcode, Swift toolchain or agent tooling. The kit adds no decoder, renderer or scoring logic of its own. It packages, verifies, runs and archives Swiftlight's existing measurement tools.

It covers three separate experiments:

| Experiment | What it measures | How the data is collected |
| --- | --- | --- |
| **Offscreen PyroWave decode** | How long the production decoder takes to decode fixed compressed frames on this Mac's GPU, with nothing on screen | The kit runs the probe itself |
| **Display pacing** | How evenly frames reach a real Mac, iPad or iPhone display during a stream | You stream with a capture build, then import its capture file |
| **Live streaming** | End-to-end behavior with a real host, network and display | By hand; the kit helps you keep the records together |

Keep the three apart. A fast offscreen decode is not a smoother stream, and a clean pacing capture on one display says nothing about another. Correct tools and a passing smoke run say nothing about speed, live-stream loss, VRR, scanout, HDR or input-to-photon latency.

> **Status: draft tools.** The kit exists only on draft branches. There is no release, no download and no agreed performance target. Commands on this page follow the draft source linked under [Source](#source). No real device, display or capture-cost results have been measured yet.

## Quick start (offscreen PyroWave, your own fixture)

This measures decode time for one compressed PyroWave file you supply. It compares two builds you prepared, without checking any named target. The named profiles need reference fixtures that aren't published (see [Offscreen PyroWave decode](#offscreen-pyrowave-decode)).

1. In the **toolkit checkout** (see [What you need](#what-you-need)), prepare a kit with your fixture and a short note of where it came from:

   ```sh
   python3 scripts/prepare-benchmark-kit.py --output ../kits/swiftlight-kit-2026-12 --lane optimized \
     --variant baseline=/path/to/baseline/.build/release \
     --variant candidate=.build/release \
     --fixture mine=/path/to/my-fixture.bin \
     --fixture-provenance mine=/path/to/my-fixture.provenance.json
   ```

2. Copy the `swiftlight-kit-2026-12` directory to the measurement Mac, for example with `ditto`. Keep the kit on your own Macs. To share results, share an [export](#results-archive), not the kit.

3. On the measurement Mac, create a folder for your results outside the kit, `~/bench`, and save these labels in it as `~/bench/conditions.json`. They're recorded with every run (see [Before every measurement](#before-every-measurement)):

   ```json
   {"power_source": "AC", "quiet_window": "yes", "scene": "offscreen fixture", "notes": "no other apps open"}
   ```

4. Inside the kit directory, check the kit, then compare the two builds with the workload described in full. Use your fixture's real frame rate and output depth:

   ```sh
   ./swiftlight-kit verify
   ./swiftlight-kit pyrowave compare --campaign ~/bench/mine-abba --baseline baseline --candidate candidate \
     --fixture mine --fps 60 --depth 8 --frames 2400 --warmup 120 --repetitions 3 --conditions ~/bench/conditions.json
   ./swiftlight-kit report --campaign ~/bench/mine-abba
   ./swiftlight-kit export --campaign ~/bench/mine-abba --output ~/bench/mine-abba-results.zip
   ```

The sections below explain each step.

## What you need

There are two draft branches, and each prepares a different part. Check out each one separately:

| Checkout | Branch and commit | Prepares |
| --- | --- | --- |
| **Toolkit checkout** | `codex/portable-benchmark-kit` at `47ce8825` | the kit itself, and the offscreen PyroWave probes |
| **Capture checkout** | `codex/vrr-benchmark-capture` at `498f7c5d` | the pacing capture app and the pacing analyzer (only for display pacing) |

**To prepare a kit**, in the toolkit checkout:

- Xcode with the macOS SDK.
- Dependencies from `scripts/bootstrap-dependencies.sh --platform macos`.
- An optimized build of each variant you want to compare:

  ```sh
  swift build -c release --build-system native --product swiftlight-replay
  ```

  For a baseline/candidate comparison, keep each variant's build directory, together with the source and pins it was built from.
- The fixture files you want to run. The reference fixtures for the named profiles are not published with the source. Without them, use your own fixture and describe the workload yourself, as in the quick start.

**To run a kit** (the measurement Mac):

- An Apple silicon Mac whose macOS is at least the build target shown by `./swiftlight-kit info`. The probes are built for macOS 14, but no run on macOS 14 has been tested.
- `python3` 3.9 or newer on your `PATH`, from python.org, Homebrew or the Command Line Tools. Nothing else.

## Prepare a kit

In the toolkit checkout, `prepare-benchmark-kit.py` compiles the probes, copies everything into `<output>.partial`, writes `kit.json` and a `SHA256SUMS` checksum list, and renames the directory to `<output>` only when every step has succeeded. It never overwrites an existing kit. A kit with one 1080p fixture is about 4 MB.

**Lanes:**

- `--lane optimized` accepts only optimized production builds without sanitizers, and every variant must use the same compiler, harness source and harness flags. Only this lane can produce runs eligible for a performance comparison.
- `--lane correctness` accepts Debug or sanitized builds. Every report from such a kit says its timings are not performance evidence.

**Fixtures:** each `--fixture NAME=FILE` needs a `--fixture-provenance NAME=FILE` record describing how the bytes were produced (encoder, source revision, content). Add `--fixture-notice NAME=FILE` for any license that applies. The kit decides which named profiles a fixture can serve from its exact checksum and size, not its file name. A generated smoke fixture never qualifies a named profile.

**Pacing analyzer:** `--pacing-analyzer <dir>` adds the analyzer you prepared in the capture checkout. Without it, the kit's pacing commands report that the analyzer is unavailable. See [Prepare the capture app and the analyzer](#prepare-the-capture-app-and-the-analyzer).

The prepared kit looks like this:

```text
swiftlight-kit-2026-12/
  swiftlight-kit                 entry point
  kit.json                       lane, variants, fixtures, analyzer, prerequisites, tool checksums
  SHA256SUMS                     checksums of every other file
  bin/pyrowave/<variant>-build/  decode probe, its build manifest and compile logs
  fixtures/                      fixture bytes, provenance and license notices
  pacing-analyzer/               only when supplied
  tools/                         the kit's Python tools and profiles
  licenses/                      Swiftlight, PyroWave and decoder licenses
```

Don't edit anything inside the kit. Any changed, missing or added file makes it fail verification.

**Keep the kit private.** The probe build manifests in `bin/` record the full local paths of the checkout that built them, which can include your user name. Copy a kit only between your own Macs. To share results, use `./swiftlight-kit export`.

## Before every measurement

```sh
./swiftlight-kit verify       # every file against SHA256SUMS
./swiftlight-kit info         # lane, variants, fixtures, qualified profiles, analyzer
./swiftlight-kit environment  # what will be recorded about this Mac
```

Each measurement goes into a new **campaign** directory outside the kit. A campaign is never reused or overwritten. Every campaign records the kit's identity and your declared conditions, and when it closes it writes `status.json` and an `inventory.json` of every file it produced. Don't add your own files to a campaign directory; export refuses files the kit didn't write.

What else is recorded depends on the experiment:

- **Offscreen PyroWave:** the measuring Mac, observed before and after the runs: macOS version, hardware model, CPU, memory, load, power source, Low Power Mode, thermal limits and connected displays. No host name, user name, serial number or file path.
- **Display pacing:** no observation of the Mac running the kit, because that Mac only imports the captures, so a pacing campaign has no `environment-before.json` or `environment-after.json`. What's known about the device and display that recorded each trial comes from the capture itself and the machine and display names you give on import. Anything neither records stays unavailable.

Write your **declared conditions** to a JSON file outside the kit, such as `~/bench/conditions.json`, and pass its path with `--conditions`. A relative path is read from the folder you run the command in, which is usually the kit itself, so give the full path. Don't save the file inside the kit: any added file makes `verify` fail, and no campaign can start. Use the same file for every trial you intend to compare. The allowed keys are `power_source`, `low_power_mode`, `scene`, `host_encoder`, `client_settings`, `display_mode`, `network`, `quiet_window` and `notes`. Values are short labels; anything that looks like an address, link or account is rejected.

Set `"quiet_window": "yes"` only when nothing else ran during the campaign. For timing runs, quit other builds, streams and GPU work, keep the Mac on power in the same power mode, and leave it alone for the whole campaign.

## Offscreen PyroWave decode

```sh
# Repeated runs of one variant, workload described in full
./swiftlight-kit pyrowave run --campaign ~/bench/mine-run --variant candidate --fixture mine \
  --fps 60 --depth 8 --frames 2400 --warmup 120 --repetitions 3 --conditions ~/bench/conditions.json

# Matched A-B-B-A comparison of two variants against a named profile (needs its reference fixture)
./swiftlight-kit pyrowave compare --campaign ~/bench/t3-abba --baseline baseline --candidate candidate \
  --fixture t3 --profile t3-fhd4208-60 --repetitions 3 --conditions ~/bench/conditions.json
```

Without `--profile`, you describe the workload with `--fps`, `--depth`, `--frames` and `--warmup`. That run is descriptive and isn't checked against any budget.

A named profile fixes the workload, the frame rate, the output depth, 120 warmup frames and 2,400 measured frames. It only accepts its exact reference fixture, which isn't published with the source. Its budget is a provisional number from earlier investigation, **not an agreed target**, and applies to offscreen decode only.

| Profile | Workload | Provisional p95 budget (admission to callback) |
| --- | --- | --- |
| `t1-uw44410-165` | 3440×1440, 4:4:4, 10-bit output, 165 FPS | 3.0 ms |
| `t2-uhd44410-120` | 3840×2160, 4:4:4, 10-bit output, 120 FPS | 4.17 ms |
| `t3-fhd4208-60` | 1920×1080, 4:2:0, 8-bit output, 60 FPS | 8.3 ms |

`compare` runs the two prebuilt variants in A–B–B–A order, repeated. Nothing is compiled or encoded between runs. A failed or invalid run stops the campaign and marks it failed, and every attempt's command, exit code, logs and raw report are kept.

## Display pacing

Pacing capture is **off by default**. It needs both a specially prepared capture build and a switch at launch. An ordinary Release build can't record it, whatever you set. Capturing doesn't change how Swiftlight paces or presents frames, and its own cost while streaming hasn't been measured yet.

> **What to expect from real captures today.** A trial can only count if its cadence reference was established independently, before the trial. This version has no procedure for establishing one. So real captures are expected to end in **Defer**, however long you record. For a valid capture whose source and display are in range, the trial's analysis reports `unavailableReference`, zero eligible seconds and an incomplete window. Its below-target cadence and coverage reasons follow from that missing evidence; they aren't a measured failure. (A capture known to be out of range reports `outOfRange` instead.) Once the campaign's other requirements are met, its comparison then reports `incompatibleRuns`, because no trial has eligible seconds to compare. Missing labels or mismatched conditions give other campaign reasons first. That's the honest result, not a failure of your setup. These trials still test collection, identities, accounting and import. Don't set `SWIFTLIGHT_PACING_REFERENCE_FEASIBLE=1` to make a trial pass; it's an attestation that you hold separate evidence, not a measurement.

### Plan the campaign

Use **one campaign per device, per display and per source rate**. A campaign holds each pacing setting and repetition once, and every trial in it must share the same source frame period. Captures at 60 and 120 FPS, or from two displays, can't be compared in one campaign.

For one campaign, record both existing pacing settings, three repetitions each, alternating their order:

| Trial | Pacing setting in the app | `--mode` on import | `SWIFTLIGHT_PACING_REPETITION` and `--repetition` |
| --- | --- | --- | --- |
| 1 | On decoded frame | `immediate` | 1 |
| 2 | Display paced | `displayLink` | 1 |
| 3 | Display paced | `displayLink` | 2 |
| 4 | On decoded frame | `immediate` | 2 |
| 5 | On decoded frame | `immediate` | 3 |
| 6 | Display paced | `displayLink` | 3 |

### Prepare the capture app and the analyzer

In the **capture checkout**, into new directories:

```sh
python3 scripts/prepare-pacing-capture.py --output artifacts/capture-mac-01 --sdk macosx
python3 scripts/prepare-pacing-capture.py --output artifacts/capture-device-01 --sdk iphoneos
python3 scripts/prepare-pacing-analyzer.py --output artifacts/pacing-analyzer
```

- The capture build is an optimized, **unsigned** app, so it's only a compile check. These preparation commands have been run for Mac, iPhone/iPad and the simulator. No signed install, live capture or capture-cost measurement has been run yet. You still sign and install it yourself, as for any build you make (see [Getting started on Mac](https://github.com/NickMagic25/swiftlight/wiki/Getting-started-on-Mac) and [iPhone and iPad MVP](https://github.com/NickMagic25/swiftlight/wiki/iPhone-and-iPad-MVP)).
- Signing changes the app's bytes. After signing, take the SHA-256 of the app executable you actually run and use that as the app's identity, not the unsigned one.
- When you [prepare the kit](#prepare-a-kit) in the toolkit checkout, add the analyzer with `--pacing-analyzer`, giving the full path to the capture checkout's `artifacts/pacing-analyzer`. The analyzer runs on the measurement Mac with no Python, Swift or Xcode.

### Record one trial

Set the complete block below on the capture app before **each trial**. On a Mac, use your Xcode scheme or launch the app's executable from Terminal. On iPhone or iPad, set it in the Run scheme in Xcode. Use your actual display case, change the repetition before each launch, and keep everything else the same within a campaign. The pacing setting itself is chosen in the app; there is no environment variable for it.

```text
SWIFTLIGHT_PACING_CAPTURE=1
SWIFTLIGHT_PACING_PROFILE=benchmark240-v1
SWIFTLIGHT_PACING_DISPLAY_CASE=macBookProMotion
SWIFTLIGHT_PACING_REPETITION=1
SWIFTLIGHT_PACING_RUN_KIND=steady
SWIFTLIGHT_PACING_REFERENCE=unavailable
SWIFTLIGHT_PACING_REFERENCE_FEASIBLE=0
SWIFTLIGHT_PACING_REFERENCE_INFERRED=0
```

Make sure `SWIFTLIGHT_PACING_SLOT_SECONDS` is **not** set for these trials. On a Mac launched from Terminal, you can clear it with `env -u SWIFTLIGHT_PACING_SLOT_SECONDS` in front of the other variables.

- **`SWIFTLIGHT_PACING_DISPLAY_CASE`**: `externalAdaptiveSyncMac`, `macBookProMotion`, `iPadPro` or `iPhoneProMotion`. A missing or misspelled value silently becomes `unclassified`, and such a trial can never count.
- **`SWIFTLIGHT_PACING_REPETITION`**: `1`, `2` or `3`. A missing or out-of-range value silently becomes `1`, which makes later trials duplicates.
- **`SWIFTLIGHT_PACING_RUN_KIND`**: `steady` for the trials above. `transition` and `variableSource` are separate experiments, recorded in their own campaigns.
- **The reference variables** stay unavailable and not feasible, as above, unless you already have independent evidence for this exact device, display route, source rate and cadence, established before and outside the trials being compared. The display's advertised refresh rate, the requested FPS, or intervals measured from the same recording don't count. Only with such evidence would you declare `continuous` or `quantized` (with a slot period) and set `SWIFTLIGHT_PACING_REFERENCE_FEASIBLE=1`; the [app capture guide](#source) explains the rules.

Then:

1. Stream with the same host, scene, codec, resolution, bitrate, HDR setting, network route and power source for every trial. Keep Low Power Mode off and the device cool. On a Mac, stream in full screen. Turn performance overlays off.
2. Choose the pacing setting for this trial and keep it for the whole trial.
3. Allow 120 seconds of warmup, then at least 300 seconds that count. Settling and excluded periods add time.
4. Disconnect normally so the capture is written. Don't force-quit while it's still saving.
5. Copy the capture file off the device right away, as a new file. Don't edit or join captures.
   - **Mac:** use **Stream → Export Last Stream Diagnostics…**, or copy the newest file from the app's temporary `SwiftlightLatency` folder.
   - **iPhone or iPad:** in Xcode's **Devices and Simulators** window, download the app's container and copy only the newest `Library/Application Support/SwiftlightLatency/mobile-…-1.json`. The app keeps only the newest 32 files there, so retrieve each trial before it ages out. The `-1` at the end of the name isn't the repetition; name your copy after the trial yourself.

A simulator capture is not a real iPhone or iPad result.

### Import, analyze and compare

First write one conditions file for the campaign, outside the kit, describing the host, scene, network and power you kept for every trial (here `~/bench/pacing-conditions.json`; see [Before every measurement](#before-every-measurement)). Record the source rate in its `client_settings` label, for example `"client_settings": "120fps fixed codec resolution bitrate HDR"`. Keep the pacing setting and repetition out of it; they go on the import command. Then import each trial with exactly the labels it was recorded with:

```sh
./swiftlight-kit pacing import --campaign ~/bench/mbp-60fps --capture ~/trials/mbp-60fps-immediate-r1.json \
  --mode immediate --repetition 1 --display-case macBookProMotion \
  --machine-token my_mbp --display-token builtin \
  --app-executable-sha256 <sha256 of the signed app executable> \
  --app-source-sha256 <source_manifest_sha256 from capture.json> --conditions ~/bench/pacing-conditions.json
# ...repeat for the other five trials, then:
./swiftlight-kit pacing analyze --campaign ~/bench/mbp-60fps
./swiftlight-kit pacing compare --campaign ~/bench/mbp-60fps --attest-matched-conditions
```

- **`--mode`** is the pacing setting the capture recorded: `immediate` for **On decoded frame**, or `displayLink` for **Display paced**.
- **`--display-case` and `--repetition`** must equal the `SWIFTLIGHT_PACING_DISPLAY_CASE` and `SWIFTLIGHT_PACING_REPETITION` the trial was recorded with. If any label differs from the capture, the comparison is rejected, and that uses up the campaign's one comparison.
- **App identity:** `--app-executable-sha256` is the SHA-256 of the signed executable you actually ran. `--app-source-sha256` is the `source_manifest_sha256` from the capture build's `capture.json`. An identity left `unavailable` gives Defer.
- **Tokens** are names you choose for the machine and display: 1–64 letters, digits, `_` or `-`. Don't use hardware IDs or network names.
- **Import** checks every argument before it writes anything. A rejected import changes nothing, so fix the flag and run the same command again. An accepted import copies the capture byte for byte, marks it read-only and records its checksum. A trial is never replaced.
- **An interrupted import:** only a force-quit or power loss during the copy can leave a `captures/.<trial>.partial` file; a normal failure or Ctrl-C cleans up after itself. The kit then refuses to import that trial again, and export stops. Start a new campaign for the same set of trials, and keep the interrupted one as it is, as evidence. Don't delete the `.partial` file to make the campaign usable again.
- **Analyze** gives each capture a descriptive analysis. A single capture is always Defer, because a result needs a whole campaign. It also saves a filtered copy of each capture in the campaign, for your own inspection; an [export](#results-archive) makes its own copies instead.
- **Compare** runs once per campaign, and then closes it: further imports and analyses are refused, so import all six trials first. Use `--attest-matched-conditions` only if you really kept host, scene, network and power matched; recorded contradictions still force Defer.

### What Defer, Drop and Build mean

| Result | Meaning | Reachable today? |
| --- | --- | --- |
| **Defer** | The evidence isn't enough for a decision. The report lists the campaign's reasons, such as `incompatibleRuns`, `unmatchedConditions`, missing repetitions, a mismatched machine or display, a missing app identity, or `experimentalEvidenceMissing`. Each trial's analysis lists its own reasons, such as `unavailableReference` or a too-short or truncated window. Low Power Mode, a raised thermal state, or a Mac trial not in full screen also force Defer, even when every trial matches. | Yes. Expected for real captures today. |
| **Drop** | One existing pacing setting met the cadence target in all three complete repetitions, so a new pacing mode isn't needed for this device, display and rate. | Only with independent reference evidence, which this version has no procedure to establish. |
| **Build** | Both existing settings failed while an experimental source-paced mode passed three complete repetitions. | No. The app has no experimental source-paced setting, so it can't record those trials. |

None of the three changes any app setting or default, and none shows physical VRR, scanout or HDR quality.

### Capacity limits

With `benchmark240-v1`, one capture holds up to 262,144 frames and 900 seconds. A full trial of 120 s warmup plus 300 s scored needs 50,400 frames at 120 FPS and 100,800 at 240 FPS, so both fit. Without the profile, the older limits apply (65,536 frames, 1,200 seconds), and a 240 FPS trial doesn't fit.

A capture never overwrites earlier frames. At a limit, recording stops and the capture is marked truncated. That trial can't pass; record it again rather than shortening it or joining separately warmed pieces. A full 240 FPS trial file is around 100 MB, and the analyzer accepts files up to 1 GiB.

## Live streaming

The kit doesn't drive a live stream. Record each session's host and client versions, display mode, network route, power and thermal state, and keep its [diagnostics export](https://github.com/NickMagic25/swiftlight/wiki/Stream-diagnostic-exports). Use the same condition labels you'd use for the other experiments. A live result belongs only to the host, network, client and display it was recorded on.

## Reports and what they mean

```sh
./swiftlight-kit report --campaign ~/bench/mine-abba
```

`report` writes a Markdown and a JSON report into the campaign's `reports/` folder. These saved reports are a snapshot for you to read locally: a later edit or a newer finding isn't reflected in them, so they're never exported. An export builds its own current report (see [Results archive](#results-archive)). For PyroWave campaigns it lists, per run: the sample count, missing samples, mean, p95, p99, maximum, deadline misses and the budget status, followed by the run-to-run ranges and, for a comparison, each variant's median run mean and the difference between them.

Each report says whether the campaign is **eligible for a descriptive performance comparison**, and if not, why. For PyroWave, eligibility requires all of these:

- an optimized-lane kit that still verifies;
- a complete campaign in which every attempted run is valid;
- at least the profile's measured frames (2,400 by default) in every run;
- at least three valid runs per variant;
- a declared quiet window;
- no change in power source, Low Power Mode or thermal limits between the before and after observations.

The report recomputes every figure from the raw reports kept for each run, and checks the campaign against the inventory written when it closed. Any of these makes a campaign **not eligible**, and the report names the file:

- a raw report that differs from the checksum recorded when it ran;
- a run that was attempted but whose records are missing, or fewer valid runs than expected;
- an analysis that doesn't match its raw report;
- a file changed after the campaign closed.

That check is a local consistency record written by the kit. It isn't signed, and it's not a tamper-proof attestation or proof of performance.

Eligible only means the data is complete enough to compare. It is never a speedup, equivalence or no-regression verdict. A short smoke run is reported as not eligible, with the reasons.

For pacing campaigns, the report lists each imported trial and whether its analysis succeeded, then the analyzer's comparison: its result, its reasons, and for each trial whether it was complete, its cadence score and its eligible seconds, exactly as the analyzer reported them. The kit adds no score of its own. A pacing campaign is eligible only when every capture was analyzed and the analyzer returned Drop or Build. A Defer is shown with its reasons and is never upgraded.

When you read results:

- **Look at the whole distribution.** Read p50, p95, p99 and the run-to-run range together, not one number.
- **Keep failures in.** Failed, missing, truncated and repeated runs stay in the campaign and the export; none is dropped to improve a figure.
- **Keep results per machine and display.** A result applies only to the Mac or device, display and settings it was recorded on.
- **Treat Defer as an answer.** If the pacing analyzer lacks complete, matched evidence, it reports Defer rather than a guess.

## Results archive

```sh
./swiftlight-kit export --campaign ~/bench/mine-abba --output ~/bench/mine-abba-results.zip
```

The export is the part you can share. Everything in the ZIP sits under a `campaign/` folder, and it contains only the campaign's own records:

- for both experiments: `campaign.json`, `status.json`, `inventory.json`, the kit's `kit.json`, a current report as `REPORT.json` and `REPORT.md`, and `EXPORT-MANIFEST.json` with the checksum of every file before and after export;
- for PyroWave: the before and after observations of the measuring Mac, and for every run its command and exit record, stdout and stderr, the untouched raw report and the analyzed report, plus the A–B–B–A comparison and its logs;
- for pacing: each trial's import record, its analysis and logs, the campaign file given to the analyzer, and the analyzer's comparison and logs.

**The report is rebuilt at export.** Export runs the same checks as `report` on the campaign's evidence as it is at that moment, and writes the result as `REPORT.json` and `REPORT.md`, marked as generated by export. Reports saved earlier in `reports/` are never included, because one could be out of date or edited. They stay on your Mac unchanged, and the manifest lists them by name and checksum under `local_reports_not_exported`.

**Pacing captures are never exported as you imported them.** At export, the kit checks each imported capture against the checksum recorded at import, then has the analyzer make a fresh filtered copy that keeps only the pacing measurement fields the app defines. Only that fresh copy goes in the ZIP. Copies saved earlier by analyze are never exported, and the original captures stay unchanged in your campaign directory. A trial's capture is left out, with the reason in the manifest, if the imported capture is missing or changed since import, if the analyzer can't make the copy, or if the kit's analyzer can't make filtered copies at all. For each trial, the manifest records:

- `original_sha256`: the capture as imported, which stays on your Mac;
- `shared_sha256`: the copy in the ZIP, or empty if it was left out;
- `local_copy_sha256` and `local_copy_matches_export`: the copy analyze saved earlier, and whether it matches the exported one;
- `shared`: how the copy was made, or why it was left out.

The number of files depends on the campaign; for example, one A–B–B–A cycle exports 33 files.

Local paths, including where the campaign was when it ran, are replaced with `<CAMPAIGN>`, `<KIT>`, `<HOME>` and `<USER>`, so a moved campaign still exports. Export stops if any other local path remains, or if the campaign directory holds files the kit didn't write, including a `.partial` file left by an interrupted import. If the evidence doesn't reconcile, the export still completes but warns, and both the manifest's `integrity_problems` and the exported report list the problems. Fixtures, binaries and probe build manifests are never included. Export never overwrites an existing ZIP and doesn't change the campaign directory.

These checks are not a general privacy review. Read the archive before you share it.

## How long a full run takes

Times exclude preparation and quiet time between experiments.

| Experiment | Time |
| --- | --- |
| One offscreen run (120 + 2,400 frames) | about 16 s at 165 FPS, 21 s at 120 FPS, 42 s at 60 FPS, plus process start |
| Offscreen A–B–B–A, 3 repetitions (12 runs) | about 4 minutes at 165 FPS, about 9 minutes at 60 FPS |
| One pacing trial | at least 7 minutes of streaming, usually more, because settling and excluded periods extend it |
| One pacing campaign: two settings × three repetitions | roughly 45–60 minutes |
| One display at 60, 120 and an off-divisor rate (three campaigns) | roughly 2½–3 hours, plus a variable-source run |

The pacing times are estimates from the trial lengths above, not measured sessions.

## Troubleshooting

| Message | What to do |
| --- | --- |
| `kit verification failed` | A kit file changed, is missing or was added. Copy the kit again; don't edit it. |
| `campaign directory already exists` | Choose a new campaign directory. Earlier results stay as they are. |
| `keep campaigns outside the kit directory` | Put the campaign anywhere outside the kit, so the kit keeps verifying. |
| `fixture does not qualify named profile` | The fixture isn't the reference for that profile. Supply the reference fixture, or describe the workload with `--fps`, `--depth`, `--frames` and `--warmup` instead of `--profile`. |
| `looks like an address, link or account` | Replace that condition value with a neutral label. |
| `No such file or directory: 'conditions.json'` | The conditions path is read from the folder you're in, usually the kit. Pass the full path, such as `~/bench/conditions.json`. |
| `unknown condition keys` | Use only the allowed condition keys listed above. |
| `refusing to overwrite` (export) | Choose a new ZIP name. |
| `export stopped: files the kit did not write are in the campaign` | Move your own notes or files out of the campaign directory, then export again. If the file is a `.partial` from an interrupted import, leave it: start a new campaign instead. |
| `export stopped: unsanitized local paths remain` | A file still holds a local path the kit can't replace. Don't share the campaign; report the named files. |
| `warning: this campaign's evidence does not reconcile` | The export completed, but run evidence is altered or missing. The manifest and the report list what's wrong, and the campaign isn't eligible. |
| `evidence integrity: …` in a report | A raw report, run record or analysis no longer matches what was recorded. The campaign isn't eligible; keep it as is and measure again in a new campaign. |
| `must be a lowercase SHA-256 or 'unavailable'` (import) | Give the checksum in lowercase. Nothing was imported, so rerun the same command. |
| `an earlier import was interrupted and left captures/.<trial>.partial` | The copy was cut off by a force-quit or power loss. Start a new campaign for this set of trials and keep this one unchanged as evidence; don't delete the `.partial` file. |
| `imports and analyses are closed` | This campaign's comparison already ran. Start a new campaign for a different set of trials. |
| `Python 3.9 or newer is required` | Install Python 3 and make it available as `python3`. |
| `prepared without a pacing analyzer` | Prepare a kit with `--pacing-analyzer`. |
| `not an optimized measurement build` (prepare) | Build with `swift build -c release --build-system native`, or use `--lane correctness` and accept that its timings aren't performance evidence. |
| `links non-system libraries and would not relocate` (prepare) | Rebuild from a clean native release build. |
| A comparison is rejected for a display-case or repetition mismatch | The import labels don't match how the trial was recorded. Check the trial's launch variables; the campaign's comparison is used up, so import the trials again into a new campaign. |
| The campaign is Defer with `incompatibleRuns`, and each trial shows `unavailableReference` with zero eligible seconds | Expected today for in-range captures: no reference was established before the trials, so no trial has eligible seconds to compare. See [Display pacing](#display-pacing). |
| No capture file after a stream | Check that you launched the prepared capture build, not an ordinary Release build, and that `SWIFTLIGHT_PACING_PROFILE` is spelled exactly `benchmark240-v1`. An unknown profile turns capture off and logs `unsupportedProfile`. On iPhone or iPad, check the trial hasn't aged out of the newest 32 files. |

## Source

The repository documents are the authoritative contract; this page shows how to use the tools.

Toolkit checkout:

- [Portable benchmark kit](https://github.com/NickMagic25/swiftlight/blob/47ce8825529d9379e75bdd614dcfb64df074b9b3/docs/dev/benchmark-kit.md): every kit command, the kit layout and the export contents
- [Benchmarking](https://github.com/NickMagic25/swiftlight/blob/47ce8825529d9379e75bdd614dcfb64df074b9b3/docs/dev/benchmarking.md): PyroWave probe details and the live baseline procedure

Capture checkout:

- [Pacing capture app](https://github.com/NickMagic25/swiftlight/blob/498f7c5d0fbfafff9ae54ae70927f9adc087cb46/docs/dev/pacing-capture-app.md): preparing the capture build, every launch variable, and copying captures off each device
- [Pacing analyzer interface](https://github.com/NickMagic25/swiftlight/blob/498f7c5d0fbfafff9ae54ae70927f9adc087cb46/docs/dev/pacing-analyzer-interface.md)
- [Pacing measurement](https://github.com/NickMagic25/swiftlight/blob/498f7c5d0fbfafff9ae54ae70927f9adc087cb46/docs/dev/pacing-measurement.md): what is measured and what must Defer

Also:

- [Diagnostic export privacy](https://github.com/NickMagic25/swiftlight/blob/d528f44b3d115a088b06162cb02ab8467a197474/docs/dev/diagnostic-exports-schema.md)
