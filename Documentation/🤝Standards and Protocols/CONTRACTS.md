# Contracts — SPOG

← [Wiki home](../README.md)

Paths are relative to the repository root.

## MQTT: connection

| Item | Value | Kept at |
|---|---|---|
| Transport | MQTT over WebSocket; `wss` on an https page | `resolveBrokerUrl`, `src/platform/mqtt/config.ts` |
| Default port | 8081 when a host has no port or path | `src/platform/mqtt/config.ts:9` |
| Root | `SPOG/`; the console subscribes to `SPOG/#` | `src/platform/mqtt/client.ts:29` |
| Last will | `SPOG/system/presence/<origin>` = `{active:false, full_id}`, retained | `client.ts` connect |
| Heartbeat | Same topic, `{active:true, full_id, ts}`, 1 Hz | `client.ts` |
| Rate | `SPOG/system/rate/<origin>` `{messagesPerMinute, ts, full_id}`, not retained, 60 s | `client.ts` |
| Self-echo | A message whose `full_id` origin is this console is dropped | `client.ts` |

`<origin>` is the first part of the session id (8 hex digits).

## MQTT: topics below `SPOG/`

| Topic | Payload | Kept at |
|---|---|---|
| `destinations/<room…>/twists/<twist>/config` | `ConfigMsg` `{kind, name, params[], full_id}` | `src/app/editor-services.ts:63` |
| `destinations/<room…>/twists/<twist>/params/<param>` | `ValueMsg` `{value, ts, full_id, seat?, label?}` | `editor-services.ts` `publishParam` |
| `destinations/<room…>/twists/<twist>/crosspoints` | The sources on the twist | `src/ui/console/matrix-place.ts:23` |
| `destinations/<id>/counters`, `…/counters_timer` | Counter state; timers are `{A,B:{running, valueFrames, fps, unix, direction, overtime}}` | `src/ui/console/dest-fixtures-counters.ts`, `src/editors/timer/index.ts:144` |
| `routes/sources/…` | Source advertisements | `sourceTopic`, `src/platform/mqtt/topics.ts` |
| `productions/<id>/gfx/on-air` | On-air graphics, retained | `src/platform/gfx-monitor.ts:118` |
| `log/<origin>/<voyage>/<entry>` | `LogMsg` | `src/platform/mqtt/log-bridge.ts:38` |
| `chat/dest/<id>/msg/<session>-<n>`, `chat/#` | Room chat | `src/ui/console/dest-fixtures-chat.ts:69` |
| `seats/<seat>/prefs` | Seat preferences | `src/platform/seat-sync.ts:38` |
| `devices/<id>/manifest`, `devices/<id>/<io>` | `DeviceManifest`, live values | `src/platform/device/receiver.ts:14` |
| `system/role` | `{id, name, tier}` | `src/app/shell.ts:191` |
| `system/build` | Build stamp, published by the deploy | `SETUP/deploy/mqtt_stamp.py:33` |
| `system/time/ping`, `system/time/pong/<client>` | `{t1, client}` / `{t1, t2, t3}` | `src/platform/time-sync.ts:18` |
| `spog/command/<key>` | Voice command value | `src/ui/console/voice-dock.ts:240` |

### Editor parameters (`…/params/<name>`)

| Editor | Names |
|---|---|
| Audio Mixer | `ch<n>_gain`, `ch<n>_mute`, `ch<n>_solo`, `layer`, `master_gain` |
| Audio Monitor | `dim`, `downmix`, `mute`, `volume` |
| Audio Positioner | `ch<n>_azimuth`, `_depth`, `_height`, `_level` |
| Camera | `camera`, `preset`, and the axes in `src/editors/camera-control/mqtt-axes.ts` |
| Vision Mixer | `pgm`, `pvw`, `tbar`, `transition`, `tally.program`, `panel.delegate`, `gfx.take`, `scene.recall`, `scene.store` |
| Meter Input | `loudness`, `rms_l`, `rms_r`, `peak_l`, `peak_r`, `avg_luma`, `edits`, `edit_tempo` |
| ISO Recorder | `mark_poi`, `replay_angle`, `replay_play`, `replay_position`, `replay_speed`, `to_air` |
| Prompter | `script`, `position`, `play`, `speed`, `size`, `lineHeight`, `lines`, `mirror`, `uppercase`, `stripCues`, `textColor`, `bgColor`, `gpo` |
| Others | Lighting `cue`, `scene`; Signaling `mode`; TSG `pattern`; Encoder `destination`, `drm`, `failover`, `egress_mbps` |

## MQTT: topics outside `SPOG/`

| Topic | Use | Kept at |
|---|---|---|
| `APK.audio/System/Gui/Panels/+` | Touch panels that devices present | `src/ui/console/discovered-gui-match.ts:37` |
| `APK.audio/Discovery/_engine/setup/+` | Discovery Engine setup rows | `src/ui/console/discovered-layer.ts:20` |
| `…/Read`, `…/Write` of an instrument | Data logger readings and queries; plain text, not retained | `publishExternal`, `client.ts` |
| Recorder agent row | When it says online, a `…/Write` goes through its one-exchange-per-unit gate (ROAD-3558) | `src/platform/mqtt/unit-gate.ts`, `vendor/apk-contracts` |

## Message encoding

With a bus key, payloads are AES-GCM encrypted protobuf (`src/platform/mqtt/schema.proto`, `crypto.ts`). Without a key, they are plain JSON. The compact v3 wire is the default. `?wire=v2` or `spog.wire=v2` writes v2 (`src/platform/mqtt/wire.ts`). `npm run proto:check` checks the generated code.

## Runtime config

`window.SPOG_CONFIG = { broker?, busKey? }` from `spog-config.js` (`src/platform/runtime-config.ts`). `broker` is `host[:port][/path]`, a `ws(s)://` URL, or `same-origin`.

Broker order: `?mqtt=`, `localStorage.twistMqtt`, `SPOG_CONFIG.broker`, then `/mqtt` on a bench-address origin, else none.

## URL switches

| Switch | Effect |
|---|---|
| `?mqtt=<host>` or `off` | Broker |
| `?wire=v2` | Old wire |
| `?sim=on` or `off` | Simulator |
| `?glyphs=on` or `off` | State glyphs |
| `?automv=1` or `0` | Auto graphics on the multiviewer |
| `?preroute=matrix` or `list` | Graphics pre-route view |
| `?tone=0`, `?timergfx=off` | Line-up tone, timer graphic |
| `?mergelog=keep` | Keep merge events |
| `?clocks=1` | Open the floating clocks |
| `?panelrunner=<url>`, `?os=` | Front-panel runner |
| `#/<production>/<twist>` | Deep link to an editor |

## Browser storage

`twistMqtt`, `twistMqttPort`, `twistMqttUser`, `twistMqttPass`, `twistMqttEnabled`, `twistMqttPlaintext`, `spog.obs.<key>`, `spog.sim`, `spog.wire`, `spog_jwt`. IndexedDB `spog`, version 2 (`src/platform/store-idb.ts:8`).

## HTTP the console reads

| Route | From |
|---|---|
| `Routes/**/index.json` (else autoindex HTML) | `src/platform/discovery.ts` |
| `/api/instruments` | WEB.OsApi |
| `/api/bim/instances`, `/api/bim/parts` | DATABASE.server.BIM |
| `/discovery/api/setup` | Discovery Engine |
| `ws://localhost:4455` | OBS Studio, obs-websocket v5 (`src/editors/obs-recorder/obs.ts:10`) |

## Development API (not deployed)

`npm run server`, `server/index.ts`: `POST /api/v1/auth/login`, `GET /api/v1/changelog`, `GET /api/v1/routes/*`. Env: `JWT_SECRET`, `SPOG_DEV_ROLES`, `PORT` (3000), `HOST` (127.0.0.1).

## Routes data format

`Routes/Sources/**` and `Routes/Destinations/**` are JSON. A source has `id`, `name`, `prefix` + `count` or `items`, `status`, and optional `wire`, `format`, `serial`, `asset_tag`, `mac`. A destination has `id`, `name`, `color`, `twists[]` with `name`, `accepts`, `inputs`, `maxVideo`, `maxAudio`. Every id is unique on its side (`test/routes-tree.test.ts`).

## Editor plugin

`EditorPlugin { id, match(name), title, blurb?, order?, requiredCaps?, voiceCommands?, render(host, ctx) }`, default export of `src/editors/<name>/index.ts` (`src/editors/types.ts`, `registry.ts:14`).

## Build and deploy

| Item | Contract |
|---|---|
| `npm run build:image` | Gates, then `dist/` with `index.htm`, `assets/`, `Routes/`, `sw.js`, `build-id.json`, `spog-config.js` (`SETUP/build-image.mjs`) |
| `Docker/dist.Dockerfile` | Stage `dist` is the served tree |
| Deploy env | `FTP_HOST`, `FTP_USER`, `FTP_PASS`, `FTP_PORT`, `TWIST_MQTT_HOST`, `TWIST_MQTT_PORT`, `TWIST_MQTT_USER`, `TWIST_MQTT_PASS`, `SPOG_BROKER`, `SPOG_BUS_KEY` (`SETUP/deploy/env.py`) |
| `display.json` | OS tile `SPOG`, app `SPOG/index.htm` |

## Bench instrument topics (editor `instrument`)

| Item | Contract | Direction | Kept at |
|---|---|---|---|
| `APK.audio/System/Protocols/<protocol>/Device/<family>/<model>/<Dev>` | the device prefix of a twist (`instrument.prefix`); the recorder key is `<protocol>/<family>/<model>/<Dev>` | | `src/model/destinations.ts:16`, `src/editors/instrument/data.ts:43` |
| `<prefix>/Reading/#` | one row for each message that has a `value`; `unit` is optional | subscribe | `src/editors/instrument/data.ts:55` |
| `APK.audio/System/Captures/Rig/<device>` | retained traces `{device, ts, rig: {…}}` | subscribe | `src/editors/instrument/data.ts:50` |

A subscription filter whose first level has a dot (`APK.audio`) goes to the broker as written. Other filters are below `SPOG/` (`src/platform/mqtt/external-subs.ts`).

## Public web services

| Request | Use | Kept at |
|---|---|---|
| `https://geocoding-api.open-meteo.com/v1/search` | find a place for the weather view | `src/ui/weather/net.ts:10` |
| `https://api.open-meteo.com/v1/forecast` | the forecast | `src/ui/weather/net.ts:11` |

## Deploy and smoke test options

| Item | Effect | Kept at |
|---|---|---|
| `SETUP/deploy.py --all` (`-a`, `full`) | send all Routes files | `SETUP/deploy.py:79` |
| `--fresh`, `--force-upload`, `--no-build`, `--no-clean` | mirror, send again, skip the build, keep old files | `SETUP/deploy.py:80-86` |
| `--next` | publish to `index.next.html`; keep the live page | `SETUP/deploy.py:90` |
| `DEPLOY_DIFF_BASE`, `DEPLOY_DIFF_HEAD` | upload only the Routes files that changed in this range; head default `HEAD` | `SETUP/deploy.py:115` |
| `SPOG_SMOKE_URLS` | comma list of sites for `npm run smoke`; default `https://spog.like.audio/` | `SETUP/smoke.mjs:13` |
| `.apk.deploy.ini` | the `SPOG_*` slots of the secrets file that give the FTP, stamp and runtime values | `.apk.deploy.ini` |

## Names in the source that are not contracts

The source holds these names. Each one is not a contract, for the reason given.

| Name | File and line | Why |
|---|---|---|
| `APK.audio/System/Protocols/visa/Device/DMM/34401A/DevttyUSB0` | `src/editors/instrument/data.ts:41` | comment only: example in a doc comment; instance of pattern `APK.audio/System/Protocols/<protocol>/Device/<family>/<model>/<Dev>` |

## More browser storage keys

| Key | Holds | Kept at |
|---|---|---|
| `spog.prefs.v1` | console preferences; replaces `twist.chirality`, `twist.colour`, `twist:authoring:on`, which are read once and removed | `src/platform/prefs.ts:40`, `:68` |
| `spog.counters.v1` | counters | `src/platform/prefs.ts:45` |
| `spog.session.role`, `spog.session.operator` (sessionStorage) | role and operator of the tab | `src/platform/auth.ts:27`, `:37` |
| `spog.merge.cfg` | merge settings | `src/platform/merge/manager.ts:25` |
| `spog.clockFloat.v1` | floating clocks | `src/ui/console/clock-float.ts:19` |
| `spog.gfx.onair.<production>` | on-air graphics | `src/platform/gfx-monitor.ts:52` |
| `spog.prompter.<twist slug>` | prompter script | `src/editors/prompter/prompter-controller.ts:16` |
| `twistBusKey` | bus key for payload encryption | `src/platform/mqtt/crypto.ts:16` |
| `twist:routes:draft:<url>` | unsaved route edits | `src/platform/routes-store.ts:15` |
| `twist.vm.state.<twist>`, `twist.vm.layout.<twist>`, `twist.vm.layout_presets`, `twist.vm.scenes.<twist>`, `twist.vm.prefs`, `twist.vm.preroute.view`, `twist.vm.mvAutoGfx`, `twist.vm.mvAutoGfxReserve` | vision mixer and multiviewer | `src/editors/vision-mixer/`, `src/editors/multi-viewer/auto-gfx.ts:22` |
| `tsg:<production>:<twist>` | test signal generator | `src/domain/tsg/index.ts:16` |
| `twistClockLayouts`, `twistTimerWallClock` | clock layouts, timer wall clock | `src/editors/clock/layouts.ts:54`, `src/editors/timer/wall-clock.ts:43` |
| `twist-tutorial-dismissed` | tutorial closed | `src/ui/console/academy-content.ts:8` |

A seat export is `{kind: "spog-seat", exportedAt, keys}`; the type also names the older `twist-seat`. A preference change sends the DOM event `prefs-change` with the preferences as `detail`. It takes only keys that match `SEAT_KEY_PREFIXES`, and an import writes only those (`src/platform/prefs.ts:44`, `:135`).

## Frame host

When the console runs in a frame, it uses `window.parent.mqtt` if the parent is on the same origin (`src/platform/mqtt/mqtt-load.ts:31`).

`twist-mqtt-tree.html` is a separate broker tree page. It reads `?mqtt=` and `twistMqtt`, `twistMqttPort` (default 9001), `twistMqttUser`, `twistMqttPass` (`twist-mqtt-tree.html:59`).

## Audit coverage

This repository has more than 500 first-party TypeScript files. This audit did **not** read them line by line.

Checked by pattern search over `src/**/*.ts` (tests, vendored code and the `clock-faces` submodule excluded): browser storage keys, `postMessage` and message handlers, `fetch` and WebSocket targets, URL and hash parameters, and the lines in `src/platform/prefs.ts` and `mqtt-load.ts` named above.

Not read: the bodies of all other files in `src/`, `server/`, `SETUP/`, `scripts/`, `test/`, `Docker/` and `Routes/` data. Entries above that section come from earlier passes and were not checked again.
