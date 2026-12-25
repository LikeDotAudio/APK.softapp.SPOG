# Manual — SPOG

← [Wiki home](../README.md)

This manual uses ASD-STE100 Simplified Technical English.

## Purpose

SPOG (Single Pane Of Glass) is one operator console for a production facility. You connect sources to destinations. A connection point is a **twist**. A twist opens a control surface for its job.

## Before you start

- Use a current browser.
- For your own copy, install Node.js.
- A message broker is optional. Without a broker, the console works on your computer only.
- The simulator is on by default. Its devices are not real hardware.

## Start

1. Run `npm install`.
2. Run `npm run dev`.
3. Open `/index.next.html` on the address that the command prints.

The deployed console is at <https://spog.like.audio/>.

The first screen shows a quick start with five steps. Click **START** to close it.

![The quick start panel over the console](../%F0%9F%93%B8Shots/quick-start.png)

## The screen

| Area | Content |
|---|---|
| Right side | Captain's Log, menu, log out, source filter and the source groups |
| Bottom | Destination tabs, chat, voice, clocks and the MQTT lamp |
| Centre | The selected room, with its twists and fixtures |

![Control Room, Production 1, with the lens bar, twist groups and room fixtures](../%F0%9F%93%B8Shots/control-room.png)

Each room has four fixtures: **Monitor**, **Clock**, **Dual Counter** and **Chat Log**.

## Operate

### Connect a source

1. Select a room from the tabs at the bottom.
2. Open a source group at the right side.
3. Drag a source onto a twist.
4. Press and hold a stage box to split it into its channels.

CAUTION: With a broker connected, other consoles see your change.

### Open a control surface

1. Click a twist.
2. Use the controls.
3. Press Esc, or click the top bar, to go back.

![The vision mixer: program, preview, transitions, keyers, buses and T-bar](../%F0%9F%93%B8Shots/vision-mixer.png)

### Undo a change

1. Click **Captain's Log**.
2. Select the entries.
3. Click **Reverse Course**.

The console refuses an undo that it cannot do completely.

### Change your role

1. Click **LOG OUT**.
2. Select a role. The role hides the controls that it cannot use.

The roles are a view filter in the browser. They are not a security barrier.

### Use a broker

1. Serve a `spog-config.js` file with `broker` and, if you want encryption, `busKey`.
2. As an alternative, add `?mqtt=host:port` to the address.
3. Add `?mqtt=off` to run without a broker.

WARNING: Do not commit a bus key to the repository. The key protects the messages of your facility.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| Meters move with no real signal | The simulator is on | Add `?sim=off` to the address |
| **ACCESS DENIED** in an editor | Your role lacks the capability | Change your role |
| The MQTT lamp stays yellow | The broker does not answer | Check the broker address |
| Other consoles do not follow | No broker, or a different bus key | Set the same broker and key on each console |
| An older console cannot read messages | It does not know the compact wire | Add `?wire=v2` |
| The **SICK BAY** page shows red cards | Sources or rooms report a fault status | Read the status on each card |

## Limits

- SPOG controls and shows a model. A simulated control does not move real hardware.
- Editor panels can overlap on a small window. Use **Screen Layout** in the vision mixer to move them.
- The development server API (`npm run server`) is not deployed.
- A few files are larger than the 200-line rule. `npm run sizecheck` lists them.
