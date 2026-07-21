# WeChat Channels Publish Runbook

## Scope

Use this runbook for 视频号 publishing in `/Users/lilongfei/医生 IP 运营项目`. It assumes a visible Chrome session with CDP enabled and the user's logged-in 视频号助手 account.

The goal is a stable scale: the script does repeatable work, Codex handles judgment and stubborn UI recovery, and the user handles login and risk-control decisions.

## Preflight

1. Work from `/Users/lilongfei/医生 IP 运营项目`.
2. Prefer the existing CDP Chrome session. If the port is unknown, scan local debug ports and select the page whose title or URL points to `channels.weixin.qq.com`.
3. If starting a dedicated session is required:

```bash
open -na "Google Chrome" --args \
  --remote-debugging-port=9444 \
  --user-data-dir="$HOME/.wechat-channels-cdp-chrome"
```

4. Confirm the account is logged in and the page belongs to 视频号助手.
5. Confirm the target range and exact schedule table before live publishing.
6. Do not use headless or cookie-copy experiments unless the user explicitly re-authorizes that direction.

## Schedule Planning

For a numbered range, make an explicit table before publishing:

| Episode | Scheduled time |
| --- | --- |
| 41 | 2026-07-06 12:10 |
| 42 | 2026-07-06 18:00 |

Run dry-runs for the first and last target:

```bash
WECHAT_CHANNELS_CDP_URL=http://localhost:9222 node scripts/wechat_channels_publish_cdp.mjs 41 --video "/absolute/path/episode-41-final.mov" --schedule "2026-07-06 12:10" --dry-run
WECHAT_CHANNELS_CDP_URL=http://localhost:9222 node scripts/wechat_channels_publish_cdp.mjs 50 --video "/absolute/path/episode-50-final.mov" --schedule "2026-07-14 18:00" --dry-run
```

Confirm the dry-run resolves:

- episode directory;
- final video path;
- publish copy and metadata path;
- content, subtitle, and tags;
- location query, usually `半山东路 1 号`;
- exact schedule.

When a folder contains several `.mov`/`.mp4` files, compare the candidates and pass the reviewed final asset through `--video`. Do not rely on automatic filename ordering.

## Script-Owned Steps

Let the script handle these whenever the current page matches the stable 视频号 flow:

- publish page entry;
- video upload through CDP file input;
- content, tags, and short-title fill;
- default location search and committed-state verification;
- original declaration flow;
- schedule radio and `post-time-wrap` state commitment;
- schedule-display retry when component state is correct but the visible picker is overwritten by its initialization pass;
- video-ready and publish-button readiness checks;
- random 1-10 second pause before final publish click;
- final publish click through footer `.form-btns`;
- list-page verification.

Do not replace these with manual publishing unless the script has produced a concrete failure and the current state has been inspected.

## Codex Takeover Steps

Take over briefly instead of rewriting code when the problem is a fragile UI state, not a reusable selector bug:

- confirm an original declaration popup that is visibly open;
- set original state only after verifying the page's outer checked state can be confirmed;
- choose or repair location when the location component has loaded the correct result but the dropdown is hidden or dirty;
- commit schedule state when visible inputs and Vue state disagree;
- close a stale overlay only after verifying the underlying form state;
- resume a draft that already contains the right episode content.

After takeover, return to script verification with `--resume-current`. Do not claim success from the takeover itself.

## User-Owned Steps

Ask the user for:

- login, QR scan, CAPTCHA, or risk-control prompt;
- decisions that discard a draft;
- decisions that open a new CDP Chrome page/window when the current target is dead;
- changes to schedule cadence or episode range;
- account confirmation when multiple accounts or platforms are visible.

## Original Declaration Rule

The original declaration must be real, not a visual assumption.

- Verify the outer `.declare-original-checkbox` has `.ant-checkbox-checked`.
- If a popup opens, check the protocol box and click the visible `声明原创`/confirm button.
- If the component state is dirty after repeated attempts, Codex may use a brief state takeover, then re-read the outer checked state.
- Once the outer checkbox is checked, a stale `fade-leave` original dialog must be finished through its transition lifecycle. Do not click close or cancel, because that can revert the committed original state before schedule setup.
- Re-read the outer checkbox after schedule commitment, not only immediately after the original component action.
- Do not publish if `originalChecked` is false in the final readiness state.

## Location Rule

Default to `半山东路 1 号` unless the user gives another place.

- Prefer the script's Vue-state fallback when the page has loaded a first location result but the dropdown is hidden.
- Accept aliases that include `肿瘤医院` or `半山东路` in committed state.
- Do not navigate to unrelated places such as parking lots.
- If location fails repeatedly after a focused script fix, take over only that widget and then resume verification.

## Schedule Rule

The schedule must be committed to component state, not only typed into visible inputs.

- Select the schedule radio.
- Commit date/time through `post-time-wrap`.
- Verify `effectiveTime` and `tempPost.effectiveTime` match the requested schedule.
- Verify the visible date input still shows `YYYY-MM-DD HH:mm` after blur.
- If the first component write leaves the backend time correct but the visible picker wrong, allow one scripted display resynchronization, then verify both signals again.
- The final list page must show `将于YYYY年MM月DD日 HH:mm发表`.

## Publish Verification Rule

After clicking publish, go to `channels.weixin.qq.com/platform/post/list`.

An episode is verified only when the list page includes:

- the target content head;
- the exact scheduled time rendered as `将于YYYY年MM月DD日 HH:mm发表`.

Generic success text, URL navigation, `published_or_scheduled`, or count changes alone are not enough.

## Recovery Ladder

Use this order when CDP or page state breaks:

1. Read current URL, iframe URL, and visible form/list state.
2. Check whether the draft is the target episode.
3. If the draft is correct and mostly filled, prefer `--resume-current`.
4. After a CDP command timeout, let the old in-page operation settle before resuming so two schedule writes do not compete.
5. If the page is dirty but recoverable, take over the single stuck widget.
6. If the draft is wrong or uncertain, stop before publishing.
7. If the target is unrecoverable, reopen only in the same logged-in CDP profile/window.

## Batch Stop Rules

Stop the batch when:

- an episode cannot be verified on the list page;
- the current draft may belong to a different episode;
- the schedule is uncertain;
- login/risk-control appears;
- the same deterministic failure repeats and needs a script fix;
- the page enters an unsupported template.

Only continue after the current episode is verified or explicitly abandoned.

## Post-Run Review Template

Use this shape after a batch:

```text
发布范围:
计划:
已验证:
脚本完成:
Codex 接管:
用户处理:
异常:
是否需要改脚本:
已运行校验:
是否提交:
```

## Pressure Scenarios

The skill must prevent these regressions:

- opening a new page by default and losing the logged-in session;
- using the wrong CDP port when multiple Chrome windows are open;
- treating `published_or_scheduled`, a click, or generic page text as success;
- continuing a batch after an unverified or uncertain episode;
- trusting visible schedule text without component-state commitment;
- trusting original declaration unless the outer checkbox is confirmed;
- closing a leaving original dialog after the outer checkbox is committed and thereby cancelling the declaration;
- repeatedly modifying the script when a one-step takeover is lower risk;
- committing unrelated dirty files while preserving a working publisher.
