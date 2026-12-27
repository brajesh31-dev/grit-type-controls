# API
All modules register a unique custom element. Use the standalone file directly with a module script or import after installation.
 
| Tag | Properties | Events |
|---|---|---|
| `grit-clack-switch` | `checked` / `value` boolean; `disabled` / initial `checked` attributes; `soundEnabled` | change |
| `grit-rip-range` | `value` integer 0–100; `disabled` / initial `value` attributes; `soundEnabled` | input, change |
| `grit-thud-button` | `value` press count; `disabled`, `soundEnabled` | activate (detail.count), change |
| `grit-tik-check` | `checked`/`value` boolean, `required`, `disabled`, `soundEnabled` | change |
| `grit-tap-field` | `value` up to 48 code units, `required`, `disabled`, `soundEnabled` | input, change, commit (detail.value) |
| `grit-rumble-progress` | `value` integer 0–100, `disabled`, `soundEnabled` | input, change |
| `grit-swish-inbox` | `items` array {id,sender,text}; `value` archived IDs; `soundEnabled` | change, archive, restore |
| `grit-pop-toast` | `show(message)`, `dismiss()`, `value` current message, `soundEnabled` | change, show, dismiss |
| `grit-whirr-status` | `value` one of eight supported caller-set states | change |
| `grit-twaang-range` | `value` [minimum,maximum] integers constrained to 0–100 and at least 5 apart; `soundEnabled` | input, change |
| `grit-grrr-approve` | `value` approved boolean; `position` preview percentage; `soundEnabled` | approve, change |
| `grit-zip-tabs` | `value` day/week/month; `soundEnabled` | change |
| `grit-kachunk-stepper` | `value` integer 0–20; `disabled`, `soundEnabled` | input, change |
| `grit-spark-rating` | `value` integer 0–5; `soundEnabled` | change |
| `grit-doki-like` | `value` / `checked` boolean; `disabled`, `soundEnabled` | change |
| `grit-flap-dropdown` | `value` paper/ink/plate/proof, `open`, `soundEnabled` | change |
| `grit-vrrrm-dial` | `value` integer 0–100, `disabled`, `soundEnabled` | input, change |
| `grit-murmur-mic` | `value` {mode,level}, `level`, `active`; `start()`, `stop()` | input, change |
| `grit-whoosh-send` | `value` local message text array; `soundEnabled` | message, undo, change |
| `grit-krak-delete` | `value` local deletion boolean; `item` caller text; `soundEnabled` | delete, undo, change |
| `grit-thump-files` | `value` local metadata array; `files` actual local File objects; `soundEnabled` | files, change |
| `grit-tick-countdown` | `value` {seconds,running,complete}, `duration` 1–90 seconds; `play()`, `pause()`, `soundEnabled` | input, change, complete |
| `grit-tunk-keypad` | `value` local numeric string 0–4 digits, `count`, `required`, `disabled`, `soundEnabled` | input, change, complete (length only) |
| `grit-ring-bell` | `count` / `value` integer 0–999; `soundEnabled` | change |
| `grit-clip-copy` | `text` caller reference, `value` copied text or empty, `copy()`, `soundEnabled` | copied, change |
| `grit-peel-password` | `value` local text, `visible`, `required`, `disabled`, `soundEnabled` | input, change, visibility |
| `grit-scan-search` | `value` query, `items` caller list, `matches`, `soundEnabled` | input, change, results |
| `grit-whack-radio` | `value` proof/matte/gloss, form reset | change |
| `grit-fold-group` | `value` array of selected layers, form reset | change |
| `grit-flip-theme` | `value` light/dark, form reset | change |
| `grit-echo-email` | `value`, `valid`, required/disabled, soundEnabled | input, change |
| `grit-date-stamp` | `value` ISO date, soundEnabled, form reset | input, change |
| `grit-knot-tags` | `value` unique string array, soundEnabled, form reset | change |
| `grit-clamp-pick` | `value` array of up to two choices, soundEnabled | change |
| `grit-shuff-order` | `value` permutation, soundEnabled, native form reset | change |
| `grit-step-proof` | `value` current step, `completed` boolean array, soundEnabled | change |
| `grit-crack-accordion` | `value` stock/press/dry/empty, soundEnabled | change |
| `grit-peek-tooltip` | `value` current visibility, soundEnabled | visibility |
| `grit-popover-seal` | `value` draft/color/final, `open`, soundEnabled | visibility, change |
| `grit-trace-path` | `value` slash-separated local path, `path` array, soundEnabled | change |
| `grit-turn-pages` | `value` integer page, `items` list, `visibleItems`, soundEnabled | change |
| `grit-mark-calendar` | `value` ISO date or empty, soundEnabled, form reset | change |
| `grit-clock-time` | `value` HH:MM, soundEnabled | input, change |
| `grit-loop-weekdays` | `value` canonical selected weekday array, soundEnabled | change |
| `grit-type-number` | `value` {amount,locale}, `formatted`, soundEnabled | change |
| `grit-ink-contrast` | `value` {foreground,background}, `ratio`, soundEnabled | change |
| `grit-bold-scale` | `value` 12–48px bounded step 2, soundEnabled | input, change |
| `grit-align-type` | `value` left/center/right, soundEnabled | change |
| `grit-lift-leading` | `value` line-height 1–2.5 step .1, soundEnabled | input, change |
| `grit-space-tracking` | `value` letter spacing -1 to 5px step .5, soundEnabled | input, change |
| `grit-swap-direction` | `value` ltr/rtl, soundEnabled | change |
| `grit-fade-opacity` | `value` integer opacity 0–100, soundEnabled | input, change |
| `grit-twist-angle` | `value` -180 to 180 degrees, soundEnabled | input, change |
| `grit-trim-inset` | `value` symmetric inset 0–40%, `retainedArea`, soundEnabled | input, change |
| `grit-ship-export` | `value` csv/json, `records`, `content`, soundEnabled | change, export-request |
| `grit-rew-history` | `value` current proof label, `history`, `position`, soundEnabled | change |
| `grit-more-text` | `value` expanded boolean, `text`, soundEnabled | visibility |
| `grit-tally-budget` | `value` {ink,paper,used,limit}, soundEnabled | change |
| `grit-split-allocation` | `value` {left,right} sum=12, soundEnabled | input, change |
| `grit-seal-review` | `value` confirmed snapshot or null, `reviewed`, soundEnabled | change |
| `grit-rank-sort` | `value` original/priority/name, `records`, `sorted`, soundEnabled | change |
| `grit-edit-record` | `value` current saved record, `records`, soundEnabled | change |
| `grit-count-note` | `value` max80 UTF-16 code units, `count`, soundEnabled | input, change |
| `grit-zone-clock` | `value` {instant,zone}, `projected`, soundEnabled | change |
| `grit-sift-priority` | `value` all/high/medium/low, `records`, `matches`, soundEnabled | change |
| `grit-keep-preference` | `value` paper/ink/grain, `saved`, storage-key, soundEnabled | change |
| `grit-span-timeline` | `value` {start,end}, `records`, `matches`, soundEnabled | input, change |
| `grit-meas-units` | `value` {millimetres,unit}, `displayValue`, soundEnabled | change |
| `grit-hush-snooze` | `value` active/snoozed, `remaining` seconds, soundEnabled | change |
| `grit-row-select` | `value` selected IDs, `records`, soundEnabled | change |
| `grit-chord-shortcut` | `value` modified letter/digit or empty, soundEnabled | change |
| `grit-pin-record` | `value` pinned ID array, `ordered`, soundEnabled | change |
| `grit-find-replace` | `value` actual text, `matches` count, soundEnabled | change |
| `grit-pack-density` | `value` compact/comfortable/cozy, soundEnabled | change |
| `grit-do-command` | `value` local text, `command`, soundEnabled | change |
| `grit-branch-tree` | `value` selected leaf, soundEnabled | change |
| `grit-bind-pair` | `value` {first,second}, soundEnabled | change |
| `grit-slide-position` | `value` {x,y} 0–100, soundEnabled | input, change |
| `grit-frame-ratio` | `value` 1:1/3:2/16:9, soundEnabled | change |
| `grit-level-threshold` | `value` 0–100, `data`, `matches`, soundEnabled | input, change |
| `grit-zoom-proof` | `value` 50–200 step 10, soundEnabled | input, change |
| `grit-checklist-chain` | `value` ordered completed steps, `count`, soundEnabled | change |
| `grit-line-decoration` | `value` active text-decoration array, soundEnabled | change |
| `grit-ping-channels` | `value` enabled channel list, `visible`, soundEnabled | change |
| `grit-margin-proof` | `value` 0–40px step2, soundEnabled | input, change |
| `grit-snap-guides` | `value` {raw,position,snap}, soundEnabled | input, change |
| `grit-grid-columns` | `value` integer 1/2/3, soundEnabled | change |
| `grit-mix-ink` | `value` 0–100 ratio, `color` result, soundEnabled | input, change |
| `grit-blend-stop` | `value` 0–100 stop, `gradient` CSS value, soundEnabled | input, change |
| `grit-edge-stroke` | `value` 0–8px step .5, soundEnabled | input, change |
| `grit-date-range` | `value` {start,end}, `days`, soundEnabled | change |
| `grit-scroll-proof` | `value` position percent, soundEnabled | input, change |
| `grit-pose-scrub` | `value` frame index 0–5, `playing`, soundEnabled | change |
| `grit-slug-field` | `value` slug, `pageTitle`, `automatic`, soundEnabled | input, change |
| `grit-log-scale` | `value` 1–10000, `exponent`, soundEnabled | input, change |
| `grit-divide-pane` | `value` 20–80, soundEnabled | input, change |

| `grit-open-dialog` | `value` boolean, `isOpen`, soundEnabled | change |
| `grit-query-builder` | `value` encoded query, `parameters` {q,view,marked}, soundEnabled | input, change |
| `grit-final-proof` | `value` approved snapshot or null, `reviewed`, soundEnabled | change |

Tunk Keypad is a masked local input, not authentication. The demo redacts the form value and prevents native form submission; it never stores, logs or sends PIN contents. A developer embedding the control may read the actual local form value, just as with a password input.
 
Murmur Mic requests microphone permission only when explicitly started. It processes the local amplitude with an analyser node, never connects audio to output and never records or uploads samples; stop/disconnect closes tracks and the audio context. Manual preview is explicitly labelled and does not open a microphone. Automated tests verify preview and deterministic permission-denial behavior, not a real microphone recording.
 
All are form-associated and support reset. Programmatic setters do not dispatch user-change events. See individual source for exact behavior.
