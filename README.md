# OutSide

Follow the run after the pass. OutSide is an npm command-line tool for football coaches and analysts. It turns a video into a tracked replay, a printable report and the data behind both. By default, a disposable [Virtax](https://virtax.dev/) machine computes each analysis. The input video stays on the workstation.

In the example, Alexis Mac Allister gives the ball to Messi, runs beyond the line, receives the return from Álvarez and sets up Di María. Five passes take Argentina from the recovery to the shot in 9.757 seconds on the event clock.

## Run the example without broadcast footage

Use macOS or Linux, Node.js 22 or later, npm and [uv](https://docs.astral.sh/uv/). The setup command creates a Python 3.13 environment. FFmpeg with libx264 and AAC is required for video export. Allow the first setup to download dependencies.

```sh
npm install --global @ayushshrivastv/outside-cli
outside setup --lite
outside sample --local --out sample
outside verify sample
```

For a one-off run, replace `outside` in each command with `npx @ayushshrivastv/outside-cli`. From a source checkout, run `npm ci` and use `node bin/outside.mjs` or run `npm link` to use the local version globally.

Open `sample/report.pdf` and inspect `sample/data/passes.csv`. This route reprocesses the bundled reviewed coordinates and camera detections. It uses the same analytics worker locally. It needs no account, GPU, match video or Virtax resources. The first sample run fetches [StatsBomb Open Data](https://github.com/statsbomb/open-data) for match 3869685 from GitHub and caches it. For disconnected use, supply `--events DIR` with the matching data files. Choose a new output path each time.

## Reading the replay

At 1080p, the white and blue outlines are one pixel wide. White follows Argentina and blue follows France in the example. Small tabs show reviewed shirt numbers or a temporary track number of 101 or higher. To look up a temporary number, subtract 100 and find that one-based data row in `tracks.csv`. Use the first column for `outside focus`. The green ring and trail follow the ball.

## Run it on Virtax

1. Start an existing cluster or follow the [Virtax single-server guide](https://docs.virtax.dev/). A Linux host with KVM is required. Keep the cluster API and keys private.
2. Use a private SSH forward to the cluster's ingress on port 7400. For example, run `ssh -NT -L 127.0.0.1:7400:INGRESS_IP:7400 USER@HOST` in a separate terminal, substituting your actual ingress address and server. For a cluster with a verified HTTPS endpoint use `--endpoint https://cluster.example.org` in place of the loopback address.
3. Point the CLI at an API key file that only you can read. Alternatively, set `VIRTAX_API_KEY` in your environment and omit `--key-file`. Login validates the node list and stores the endpoint and optional file path. The token is never saved in the OutSide session or sent to the analysis guest.

```sh
outside login --endpoint 127.0.0.1 --key-file /path/to/virtax/api-key
outside prepare
outside sample --out isolated-sample
outside verify isolated-sample
outside status
outside retire
outside status
outside logout
```

If you already set both `VIRTAX_API` and `VIRTAX_API_KEY` in your environment, you can skip the login command and start with `outside prepare` as shown in the demo. Existing session settings take priority. The demo uses a local npm archive named `outside.tgz` with the local npm bin folder on PATH.

Prepare once per worker build. It can take several minutes to pull the Python base image. Reuse the prepared point for multiple jobs and retire it when finished. Re-run `prepare` after retiring. If interrupted, use `outside status` and the cluster console to inspect labelled resources before removing anything. Stop any separately provisioned compute host when finished. OutSide does not create a cloud host or manage its billing. Use `--local` explicitly to avoid all Virtax calls during development. The CLI never falls back silently.

### Why this runs on Virtax

- `prepare` resolves the worker architecture, imports a Python Alpine image, boots a networkless 1-vCPU, 512-MiB guest, writes a small standard-library worker, checks readiness and captures a clean point before match data enters it.
- `analyze` and `sample` copy that point's boot disk and start a fresh guest. This uses a cold boot from the disk copy so it also works on hosts where resuming a nested VM's memory is unreliable. The client refuses a network interface or stale worker build.
- The Virtax filesystem API transfers a compressed request with tracks, field transforms and optional event records. The guest applies corrections, interpolates tracks, projects positions, computes team shape and event tables, and returns an archive and SHA-256 digest. A local check compares that digest and verifies the input and file hashes. Hashes detect mismatches with a trusted receipt. They cannot authenticate a malicious host.
- The job machine and its private boot disk are removed in a cleanup block. FFmpeg and ReportLab run locally after the result has been checked. The prepared point is independent of any match and survives until `retire`.

## Analyse a match

If you have the exact Argentina v France clip used in the demo, run the following after preparing a worker. Add `--local` to the first line to work without Virtax. The `--example` flag checks the file's SHA-256 because the reviewed observations belong to those exact frames. For any other recording, including a re-encode, follow the new recording instructions below. The video is excluded from the package.

```sh
outside analyze Argentina-France-40s.mp4 --example --out final
outside verify final
outside focus Argentina-France-40s.mp4 --from final --player A32 --out run.mp4
```

For a new recording, run full setup once. It installs Ultralytics and downloads the three model weights, checking each digest. Use a constant-frame-rate, even-sized MP4 with a wide view of the pitch. Start with one short sequence. There is no hard 40-second limit, but long videos require substantially more time, RAM, disk and worker capacity. GPU acceleration is automatic where supported. Set `--device cpu`, `--device mps` or `--device cuda` to choose.

```sh
outside setup
outside analyze "training match.mp4" --local --out training
```

The video-only report gives tracking coverage, projected positions, visible spacing, observations to review and track IDs. The lighter kit is usually A, the darker kit B. After confirming direction, use `--attack-right A` or `--attack-right B` within a single period for line estimates. Open `data/tracks.csv` for IDs to use with `focus`. No event feed means no reliable player names, full pass ledger or PPDA. Similar kits, changing views, camera cuts and occlusion can break tracks. Review the footage before using metrics for coaching.

For all five tactical sections, supply event records that match the recording. Provide a match ID from StatsBomb Open Data, or a directory containing `events.json`, `lineups.json` and optionally `three-sixty.json` in the same format. The event clock is seconds since the nominal start of the match, including each period's standard offset. For example, a second half starting at 45:00 uses `--period 2 --start 2700`. The example below assumes your own copy of this sequence. It runs fresh inference.

```sh
outside analyze passage.mp4 --statsbomb 3869685 --period 1 --start 2084 --out analysis
```

The supplied match feed determines the full report. The video interval determines the excerpt. Missing 360 views limit shape and line-break estimates. A clip with replays or omitted passages needs a separate alignment check. Do not point at an unrelated feed.

## Read the result

The World Cup example produces a 32-page A4 report. Open the index on page 2 to jump to the analysis, the player maps or the tables. The five-pass move is on page 3, the camera audit on page 4, pressing on page 9 and the methods on page 31. Click **Back to index** to return. Page counts vary with the teams, evidence and length of the match.

When you provide a video, the local report renderer takes its cover and section photographs directly from that video. Those frames never enter the Virtax job or the npm distribution. The footage-free sample uses a pitch illustration. The charts come from the same verified event and tracking data in both cases.

| File | What it contains |
| --- | --- |
| `marked.mp4` | Native dimensions, local audio, colour-coded player markers, estimated ball trail and gaps in coverage. Available for video inputs. |
| `report.pdf` | Video observations plus tactical pages when a matching event feed is present. |
| `data/vision.json`, `data/tracking.json` | Coverage, actual observations, corrections and playback inputs. |
| `data/field.csv`, `data/ball.csv` | Accepted foot projections and visible ball frames with provenance, when available. |
| `data/minutes.csv`, `shape.csv`, `observed.json` | Minute bins, individual accepted shapes and supporting points. |
| `data/passes.csv`, `network.csv` | Attempts, destinations, intended recipients, results, fitted line crossings and directed connections. |
| `data/pressure.csv`, `actions.csv`, `turnovers.csv` | Pressures, PPDA actions, inferred transitions and subsequent events. |
| `data/positions.csv`, `players.csv`, `contacts.csv` | Phase-specific action locations, mean positions and recorded contact proxies. |
| `runtime.json`, `receipt.json` | Execution details, input and output fingerprints. |

The event tables depend on available observations. Empty optional tables may be absent. See [Methods and limitations](https://github.com/ayushshrivastv/Outside/blob/main/METHODS.md) for definitions.

## Development and tests

```sh
npm ci
npm test
node bin/outside.mjs setup --lite
PATH="$HOME/.config/outside/env/bin:$PATH" npm run test:vision
python3 tools/check_example.py sample "$HOME/.config/outside/matches/3869685"
```

`OUTSIDE_HOME` overrides the default ~/.config/outside directory. `OUTSIDE_PYTHON` and `OUTSIDE_MODELS` override the interpreter and weights folder. `VIRTAX_API` supplies a default login endpoint. Do not commit API keys, job folders, videos or cluster state. Do not share a session directory between concurrent setup or retirement commands.

## What was built during the hackathon

The OutSide CLI, job and receipt format, Virtax point preparation and isolated execution, motion-assisted track association, kit assignment, camera QA, review format, football metrics, replay renderer, PDF templates, test cases and edited demo were built for this entry. The project uses pretrained models and existing open data. It does not claim to have trained a football detector or reconstructed a full match from a short broadcast.

## Credits and distribution

The source is provided under [AGPL-3.0-only](https://github.com/ayushshrivastv/Outside/blob/main/LICENSE). Dependencies, weights, logos, fonts, data and broadcast footage have their own terms. [Roboflow Sports](https://github.com/roboflow/sports/tree/main/examples/soccer) provides the model references. [Ultralytics](https://github.com/ultralytics/ultralytics) runs inference. [StatsBomb Open Data](https://github.com/statsbomb/open-data) provides the events, lineups and 360 snapshots. The StatsBomb logo identifies that source. The bundled [Manrope](https://github.com/ayushshrivastv/Outside/blob/main/assets/Manrope-OFL.txt) and [Liberation Serif](https://github.com/ayushshrivastv/Outside/blob/main/assets/LiberationSerif-OFL.txt) typefaces include their SIL Open Font Licenses.

The reference is [FIFA's Argentina v France broadcast](https://www.youtube.com/watch?v=RgqKdplLIk4) from 36:20 to 37:00 of the recording. The repository excludes the video, weights, raw event datasets and secrets. Confirm permission for any footage, example data and branding before public release or commercial use.
