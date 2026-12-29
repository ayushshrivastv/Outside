<p align="center">
  <a href="https://github.com/ayushshrivastv/Outside">
    <img src="https://raw.githubusercontent.com/ayushshrivastv/Outside/52463ee1eaa9760fab9eae843b62878451d9bda3/.github/assets/outside.svg" width="92" alt="OutSide" />
  </a>
</p>
<p align="center"><strong>OutSide</strong> is a computer vision engine that turns ordinary football footage into tracked replays and detailed tactical reports, revealing the player movements, passing patterns, and team dynamics behind the game.</p>
<p align="center">
  <a href="https://github.com/ayushshrivastv/Outside/blob/main/LICENSE"><img alt="AGPL-3.0-only license" src="https://img.shields.io/badge/license-AGPL--3.0-0E54C6?style=flat-square" /></a>
  <a href="https://github.com/ayushshrivastv/Outside/blob/main/package.json"><img alt="Node.js 22 or newer" src="https://img.shields.io/badge/Node.js-22%2B-0E54C6?style=flat-square" /></a>
  <a href="#installation"><img alt="macOS and Linux" src="https://img.shields.io/badge/platform-macOS%20%7C%20Linux-0E54C6?style=flat-square" /></a>
  <a href="#how-outside-uses-virtax"><img alt="Virtax runtime" src="https://img.shields.io/badge/runtime-Virtax-0E54C6?style=flat-square" /></a>
  <a href="https://github.com/ayushshrivastv/Outside/blob/main/requirements.txt"><img alt="Python 3.13" src="https://img.shields.io/badge/Python-3.13-0E54C6?style=flat-square" /></a>
  <a href="https://www.npmjs.com/package/@ayushshrivastv/outside-cli"><img alt="OutSide CLI on npm" src="https://img.shields.io/npm/v/@ayushshrivastv/outside-cli?style=flat-square&amp;color=0E54C6" /></a>
</p>
<p align="center">
  <a href="#installation">Installation</a> ·
  <a href="#first-run">First run</a> ·
  <a href="#match-analysis">Match analysis</a> ·
  <a href="#how-outside-uses-virtax">How OutSide uses Virtax</a> ·
  <a href="#run-on-virtax">Run on Virtax</a>
</p>

[![OutSide analyses a reviewed football clip on Virtax and verifies all 25 output files in the terminal](https://raw.githubusercontent.com/ayushshrivastv/Outside/52463ee1eaa9760fab9eae843b62878451d9bda3/.github/assets/outside-terminal.webp)](https://github.com/ayushshrivastv/Outside/raw/52463ee1eaa9760fab9eae843b62878451d9bda3/.github/assets/outside-terminal.mp4)

<p align="center">
  <a href="https://github.com/ayushshrivastv/Outside/raw/52463ee1eaa9760fab9eae843b62878451d9bda3/.github/assets/outside-terminal.mp4">Watch the 30-second demo with sound</a><br />
  <a href="https://www.npmjs.com/package/@ayushshrivastv/outside-cli">https://www.npmjs.com/package/@ayushshrivastv/outside-cli</a>
</p>
<p align="center">Built for the <a href="https://virtax.dev/hackathon/"><strong>Virtax Holiday Hackathon</strong></a></p>

---

### Installation

Install [Node.js](https://nodejs.org/) 22 or later, npm and [uv](https://docs.astral.sh/uv/) on macOS or Linux. OutSide uses uv to set up Python 3.13. To export a replay, install [FFmpeg](https://ffmpeg.org/download.html) with libx264 and AAC support.

Install [OutSide from npm](https://www.npmjs.com/package/@ayushshrivastv/outside-cli).

```sh
npm install --global @ayushshrivastv/outside-cli
outside --version
```

<details>
<summary>Build and install from source</summary>

```sh
git clone https://github.com/ayushshrivastv/Outside.git
cd Outside
npm ci
npm install --global "$(npm pack --silent)"
outside --version
cd ..
```

To run from the checkout, use `node bin/outside.mjs` in place of `outside` after `npm ci`.

</details>

By default, OutSide runs each analysis in a fresh [Virtax](https://virtax.dev/) machine. Use `--local` to try the same Python worker on your computer without a cluster or API key.

### First run

Start with Argentina’s second goal in the 2022 World Cup final. The sample includes reviewed player tracks, ball positions and pitch landmarks. On the first run, OutSide downloads the matching [StatsBomb Open Data](https://github.com/statsbomb/open-data) and caches it. You can follow the play without downloading the broadcast or the detection models.

```sh
outside setup --lite
outside sample --local --out sample
outside verify sample
```

Open `sample/report.pdf` and turn to **page 3**.

> After Alexis Mac Allister passes to Messi, how does he get the ball back in time to set up Di María?

Follow number 20. He keeps running while Messi plays the ball to Álvarez. Álvarez finds Mac Allister beyond the defence, and Mac Allister squares it to Di María. Five passes take Argentina from the recovery to the shot in 9.76 seconds.

**Page 4** shows which frames support the replay. **Page 9** compares how the two teams pressed. Use the index on page 2 to jump to a player map, then check the underlying passes in `sample/data/passes.csv`.

### Match analysis

For your own footage, run the full setup once. It downloads three models and checks their file hashes. Start with a wide view of the pitch in a constant-frame-rate MP4 with even dimensions. Choose a new output folder for each run.

```sh
outside setup
outside analyze match.mp4 --local --out training
outside verify training
```

- **Players** get thin white or blue outlines. The tabs show reviewed shirt numbers where available. Numbers from 101 upwards identify temporary tracks. A camera cut can give the same player a new track.
- **The ball** has a green ring and a short trail. OutSide fills short gaps and stops the trail at camera cuts. Open `data/ball.csv` to see which positions came from the model, a review or interpolation.
- **Pitch landmarks** let OutSide estimate where each player’s feet meet the pitch. It checks the fit against landmarks held out of the calculation and skips unreliable views.
- **Match events** add passing networks, pressing, turnovers, player maps and team shape. Video alone gives you tracking coverage, visible spacing and possible passes or changes of possession to review.

In the demo, OutSide marks the ball in 780 of 1,200 frames. That includes 280 detections, 46 reviewed positions and 454 interpolated positions. The 1,263 pass attempts come from the full match event feed.

<details>
<summary>Use an event feed with your footage</summary>

Match the recording to the correct game, period and start time. This example starts at 34:44 in the first half of Argentina v France. It runs the detectors on your copy of the play.

```sh
outside analyze passage.mp4 --local --statsbomb 3869685 --period 1 --start 2084 --out analysis
```

For your own feed, replace `--statsbomb 3869685` with `--events DIR`. Supply `events.json`, `lineups.json` and, if available, `three-sixty.json` in StatsBomb format. The 360 snapshots support estimates of defensive lines and line breaks.

Use match-clock seconds for `--start`. The second half begins at `--period 2 --start 2700`. Check the alignment after replays or edits. For a single period, add `--attack-right A` or `--attack-right B` once you have checked the direction of play.

</details>

### How OutSide uses Virtax

A coach can review two clubs’ matches on the same server. Both jobs start with the same analysis code, and each gets its own machine and writable disk. OutSide uses the [Virtax TypeScript SDK](https://docs.virtax.dev/reference/typescript-sdk) to manage that lifecycle from the CLI.

**Prepare once.** `outside prepare` boots Python 3.13 on Alpine Linux with one vCPU, 512 MiB of memory and no network interface. OutSide copies in the [analysis worker](https://github.com/ayushshrivastv/Outside/blob/main/outside/worker.py), waits for it to signal readiness and captures a [Virtax point](https://docs.virtax.dev/concepts/points). The terminal says `Python ready · no match data` because the snapshot is taken before the first match arrives. OutSide then removes the setup machine and its boot disk.

**Start a match.** `outside analyze` and `outside sample` check the worker version, copy the point’s boot disk and boot a new machine from that copy. OutSide refuses to run if the guest has a network interface or contains an earlier request. A second match starts from the clean point again.

**Send the observations.** The three vision models run on your computer. OutSide uses the Virtax filesystem API to write tracks, camera projections, review edits and optional event records into the guest. The footage stays on your computer. The guest never receives your API key. The worker applies corrections, calculates positions and team shape, and builds the match tables.

**Check the result.** OutSide compares the returned archive with the SHA-256 digest calculated inside the guest. It checks that the receipt belongs to this request and verifies each table before rendering the PDF and replay locally. The [Virtax runtime](https://github.com/ayushshrivastv/Outside/blob/main/runtime/virtax.mjs) removes the job machine and its private boot disk on success or failure. The point stays available until you retire it.

In the recorded run, OutSide sent **1.75 MiB** of observations and events. The private machine started in **10.254 seconds**. After the job, `outside status` showed zero OutSide machines, zero labelled disks and one reusable point. The 30-second demo condenses a 75-second run and abbreviates the resource IDs.

| In OutSide | What you can inspect |
| --- | --- |
| `outside status` | Active OutSide machines, labelled disks and the saved point ID |
| `runtime.json` | Execution engine, point, machine, worker build, boot time and network device count for a Virtax run |
| `receipt.json` | Input fingerprint and checksums for the tables, report and replay |
| `outside verify DIR` | Whether the saved files still match the receipt |

### Run on Virtax

Use an existing cluster or follow the [single-server installation guide](https://docs.virtax.dev/setup/install/one-server) on a Linux host with KVM. The example below assumes you ran `outside setup --lite` and opened a private tunnel to the cluster API.

<details>
<summary>Connect through SSH or HTTPS</summary>

In a separate terminal, replace `API_HOST` with the address of the Virtax API as seen from the SSH server. Replace `USER@SERVER` with your SSH destination. Leave the tunnel open while you work.

```sh
ssh -NT -L 127.0.0.1:7400:API_HOST:7400 USER@SERVER
```

If your cluster exposes a verified HTTPS endpoint, skip the tunnel and use `--endpoint https://cluster.example.org` with your own hostname.

`outside login` checks the cluster’s node list and saves the endpoint and key file path in `~/.config/outside/session.json`. Restrict the key file to your account. If you already export both `VIRTAX_API` and `VIRTAX_API_KEY`, you can skip login as in the demo. A saved endpoint takes precedence.

</details>

Replace the key path with your own. The first preparation can take a few minutes while Virtax imports the Python image.

```sh
outside login --endpoint 127.0.0.1 --key-file /path/to/virtax/api-key
outside prepare
outside sample --out isolated-sample
outside verify isolated-sample
outside status
```

To run your own match on the same point, complete `outside setup` and run `outside analyze match.mp4 --out final`. OutSide reports a missing point or a failed job. It only runs the worker locally when you pass `--local`.

<details>
<summary>Reproduce the reviewed play from the demo</summary>

The demo uses cached observations tied to the exact SHA-256 of the original excerpt. If you have that file, run these commands instead of the fresh analysis above. The repository and npm package exclude broadcast footage.

```sh
outside analyze Argentina-France-40s.mp4 --example --out final
outside verify final
outside focus Argentina-France-40s.mp4 --from final --player A32 --out run.mp4
```

Track `A32` is Mac Allister in this review. For another recording, omit `--example` and choose an ID from that run’s `data/tracks.csv`.

</details>

When you have finished with the point, remove it and check the cluster.

```sh
outside retire
outside status
outside logout
```

> [!TIP]
> Keep the point between matches to reuse the prepared worker. After a worker update, run `outside retire` and `outside prepare` again. If a run is interrupted, check `outside status` and the cluster console for resources that need cleanup. Retiring a point leaves the underlying server running.

### Review the match

Open `training/marked.mp4` beside `training/report.pdf`. To follow a single player, take a track ID from the first column of `training/data/tracks.csv`. Replace `TRACK_ID` with that value.

```sh
outside focus match.mp4 --from training --player TRACK_ID --out player.mp4
```

The focus replay uses the original video and saved tracks. It works offline, even after you retire the Virtax point. For a temporary number on screen, subtract 100 to find the corresponding one-based data row in `tracks.csv`.

### Documentation

[Methods and limitations](https://github.com/ayushshrivastv/Outside/blob/main/METHODS.md) · [Virtax runtime](https://github.com/ayushshrivastv/Outside/blob/main/runtime/virtax.mjs) · [Analysis worker](https://github.com/ayushshrivastv/Outside/blob/main/outside/worker.py) · [Example checks](https://github.com/ayushshrivastv/Outside/blob/main/tools/check_example.py) · [License](https://github.com/ayushshrivastv/Outside/blob/main/LICENSE)

To contribute, run `npm ci` and `npm test` from the repository. After `outside setup --lite`, run `PATH="$HOME/.config/outside/env/bin:$PATH" npm run test:vision` to check tracking, calibration and the replay overlays.

<details>
<summary>What we built during the hackathon</summary>

We built the CLI, Virtax point and job lifecycle, observation and receipt formats, player association, kit assignment, camera checks, review tools, match analytics, replay overlays, PDF layouts, tests and demo for the [Virtax Holiday Hackathon](https://virtax.dev/hackathon/).

The detectors use pretrained [Roboflow Sports](https://github.com/roboflow/sports/tree/main/examples/soccer) models through [Ultralytics](https://github.com/ultralytics/ultralytics). [StatsBomb Open Data](https://github.com/statsbomb/open-data) supplies the events, lineups and 360 snapshots for match 3869685. The reviewed play comes from [FIFA’s recording of Argentina v France](https://www.youtube.com/watch?v=RgqKdplLIk4&t=2180s).

OutSide’s source is licensed under AGPL-3.0-only. [Manrope](https://github.com/ayushshrivastv/Outside/blob/main/assets/Manrope-OFL.txt) and [Liberation Serif](https://github.com/ayushshrivastv/Outside/blob/main/assets/LiberationSerif-OFL.txt) include their font licenses. The models, data, logos and broadcast footage have their own terms.

</details>
