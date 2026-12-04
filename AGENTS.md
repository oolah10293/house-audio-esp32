# Rules for AI assistants

John owns the house and the listening tests. He flashes devices and runs ESPHome on his Windows PC. The assistant writes and checks source, opens issues and pull requests, and stops there. This page is the short version. The long records are linked at the bottom. Do not copy them into a new document.

## Do

- Start from `main`. Use a `feature/`, `fix/`, or `release/` branch. A lot of work is source-only and should stay that way.
- When something is wrong or unfinished, write a GitHub issue that keeps three buckets separate: **proven in source or CI**, **flashed** (only after John reports the flash or OTA), and **owner-confirmed by listening** (only after John says what he heard). [Issue #3](https://github.com/oolah10293/house-audio-esp32/issues/3) and [issue #8](https://github.com/oolah10293/house-audio-esp32/issues/8) are the pattern.
- Open a pull request John can skim in a few minutes. Use the PR checklist. Plain words, small diff, say what is untested.
- Leave the PR open. John authorizes the merge. Do not merge it yourself.
- Stay compatible with [oolah10293/house-audio-server](https://github.com/oolah10293/house-audio-server). The ESP32 discovers that server and plays its Snapcast stream. It does not invent a second session or a private playlist.
- If a change would touch Snapcast or server discovery, or the Bose bus bytes, say so in the first lines of the issue and the PR before editing. Do not bury it.
- When John asks for a Windows command, give the command. He runs it. Record the result only after he pastes it.

## Do not

- Do not build a release, package a zip, publish firmware, or flash a device unless John gives an explicit yes for that exact step. A description of the problem, a documentation edit, or a merged pull request is not that yes.
- Do not let a pull request trigger a release. The Lite-On package/release workflow runs only for a `BUILD_AND_PACKAGE` marker commit or a manual run with that word. The Bose workflow is manual-only. Leave those files and their triggers alone.
- Do not claim a command ran on John's PC. Do not claim a device was updated, or that it sounds right in the room, unless he reported that.
- Do not change pins, protocol, or firmware behavior while doing docs, renames, or "cleanup."
- Do not restore or tidy the stereo node YAMLs (`firmware/nodes/`) or the Rio and Bose configs unless John asks. An unapproved Rio/Bose cleanup was reverted in `d815514`.
- Do not pad an answer with a speech about what you cannot do on his PC. Say the real limitation only when it changes the answer.

## Where the detail lives

- [README](README.md) — top section is what is actually running, with the evidence level on each line.
- [Main baseline, 2026-11-20](docs/MAIN_BASELINE_2026-11-20.md) — dated source checkpoint. Later install notes can supersede "what is on the device."
- [ESPHome handoff](docs/ESPHOME_LOCAL_SETUP_AND_UPGRADE_HANDOFF.md) — Windows setup, five speakers, Rio, Bose, and what John confirmed.
- [Five-node configuration](docs/ESPHOME_FIVE_NODE_FINAL_CONFIGURATION_2026-11-20.md) — speaker source settings. Do not normalize C6 and S3 differences.
- [Lite-On 3.6 install note](cd-arduino/docs/CD_PLAYER_3_6_INSTALL.md) — installed CD image. The [README](README.md) records the later owner report (2026-12-04): he listened to a CD on 3.6, so 3.6 is the last accepted listening version. [3.5](cd-arduino/docs/CD_PLAYER_3_5_INSTALL.md) is the previous accepted version and the rollback. [Delivery gate](cd-arduino/docs/DELIVERY_ACCEPTANCE_GATE.md) still has a 2026-11-20 line about 3.4; that line is old.
- [.github/workflows](.github/workflows) — release and package workflows stay locked. `safe-verification.yml` is the automatic test and compile check. It is not a release.
