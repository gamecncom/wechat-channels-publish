---
name: wechat-channels-publish
description: Use when scheduling, publishing, verifying, debugging, or resuming 视频号/WeChat Channels creator videos in the doctor IP project, especially numbered episodes, CDP Chrome sessions, original declaration, location selection, schedule commitment, mixed script plus manual fallback, or list-page proof requirements.
---

# WeChat Channels Publish

## Overview

Use the script as the deterministic engine and use Codex takeover only for stateful UI failures that are faster and safer to handle directly. Success is not a click, toast, or `published_or_scheduled` result; success is the target content plus exact scheduled time on the 视频号 list page.

Project root: `/Users/lilongfei/医生 IP 运营项目`

Primary script:

```bash
WECHAT_CHANNELS_CDP_URL=http://localhost:9222 node scripts/wechat_channels_publish_cdp.mjs 41 --video "/absolute/path/final.mov" --schedule "2026-07-06 12:10" --publish
```

Dry-run before live publishing:

```bash
WECHAT_CHANNELS_CDP_URL=http://localhost:9222 node scripts/wechat_channels_publish_cdp.mjs 41 --schedule "2026-07-06 12:10" --dry-run
```

Default fallback CDP profile if no logged-in target is already open:

```bash
open -na "Google Chrome" --args \
  --remote-debugging-port=9444 \
  --user-data-dir="$HOME/.wechat-channels-cdp-chrome"
```

## Decision Rules

| Situation | Action |
| --- | --- |
| User gives an episode range and schedule | Build the schedule table, dry-run first/last episode, then publish one episode at a time. |
| A logged-in 视频号 CDP tab is already open | Reuse that page and port; do not open a new page by default. |
| CDP port is uncertain | Scan likely local ports and choose the logged-in `channels.weixin.qq.com` page. |
| Page matches the stable 视频号 creator flow | Let the script handle upload, copy, tags, subtitle, location, original, schedule, final pause, publish, and list verification. |
| Location, original declaration, schedule picker, or a modal gets stuck | Inspect current state; if the same widget resists 2-3 focused attempts, use Codex takeover for that widget and return to script verification. |
| Original is checked but a leaving dialog remains | Complete the dialog's leave lifecycle; never click its close/cancel control after the outer original checkbox is committed. |
| Login, QR scan, CAPTCHA, or risk-control appears | Stop and ask the user. |
| Current draft may be for the wrong episode | Stop; do not publish until the content and episode are verified. |
| An episode folder has multiple `.mov`/`.mp4` outputs | Pass the reviewed final asset with `--video`; do not let filename ordering choose it. |
| Publish appears successful | Verify `channels.weixin.qq.com/platform/post/list` contains the target content and exact schedule text. |
| A stable failure repeats across episodes | Patch the script narrowly and add or extend tests before continuing the batch. |

## Workflow

1. Confirm the user authorized the exact publish range and final click.
2. Confirm the working directory is `/Users/lilongfei/医生 IP 运营项目`.
3. Confirm the correct CDP Chrome page is logged in; prefer the existing page.
4. Run dry-run for the first and last target episode, and verify the exact `videoPath`; use `--video` whenever multiple outputs exist.
5. Publish a single episode with the CDP script.
6. If the script fails, classify the failure before acting:
   - deterministic selector/state bug: patch script and test;
   - fragile UI widget: Codex takeover for that step;
   - login/risk-control: ask the user;
   - dirty draft/wrong episode: stop and inspect.
7. Verify the episode on the 视频号 list page.
8. Continue only after the previous episode is verified.
9. After the batch, summarize script-completed steps, Codex takeover steps, user steps, failures, tests, and whether code was committed.

## Resume Commands

Use resume only after inspecting the current draft state:

```bash
WECHAT_CHANNELS_CDP_URL=http://localhost:9222 node scripts/wechat_channels_publish_cdp.mjs 41 --video "/absolute/path/final.mov" --schedule "2026-07-06 12:10" --publish --resume-current
```

If the logged-in page is on another CDP port, replace `http://localhost:9222` with the discovered port.

## Verification

Before claiming completion:

- Run `node --check scripts/wechat_channels_publish_cdp.mjs`.
- Run `node --test scripts/wechat_channels_publish_cdp.test.mjs`.
- For live publish, collect list-page evidence for every episode: target content head plus exact text such as `将于2026年07月14日 18:00发表`.
- Check the script state includes `uploaded`, `contentFilled`, `tagsFilled`, `subtitleFilled`, `locationSelected`, `originalChecked`, `scheduleSelected`, and `publishButtonEnabled`.
- Re-check `originalChecked` after schedule commitment so stale-dialog cleanup cannot silently cancel the declaration.
- If script code changed, stage only intended files and inspect the staged diff before committing.

## More Detail

Read `references/runbook.md` when doing a real batch, recovering a draft, deciding whether Codex should take over a blocked widget, or writing the post-run review.
