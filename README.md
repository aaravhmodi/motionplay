<div align="center">

<img src="docs/logo.svg" width="76" alt="">

# MotionPlay AI

**Your phone is the controller.**

Swing it to bowl on your laptop, then get coached by Gemini<br>on what your motion actually did. No app to install.

![JavaScript](https://img.shields.io/badge/JavaScript-ES_modules-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-3D_lane-000000?style=flat-square&logo=threedotjs&logoColor=white)
![cannon-es](https://img.shields.io/badge/cannon--es-pin_physics-5A5A5A?style=flat-square)
![Gemini](https://img.shields.io/badge/Gemini-coach_+_Live_voice-4285F4?style=flat-square&logo=googlegemini&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Pose-0097A7?style=flat-square)
![Vitest](https://img.shields.io/badge/Vitest-tested-6E9F18?style=flat-square&logo=vitest&logoColor=white)

[What it does](#what-it-does) · [Set it up](#set-it-up) · [Play](#play) · [Architecture](#architecture) · [Limits](#limits)

<img src="docs/demo.webp" width="880" alt="Demo video of motionplay">

<p><a href="docs/demo.mp4?raw=true">Download the 35-second demo as MP4</a></p>

<sub>The laptop screen: scan the code with your phone to pair it. The look is inspired by console sports menus; no Nintendo hardware or Wii SDK is used.</sub>

</div>

## Architecture diagram

[![Architecture diagram of aaravhmodi/motionplay](https://gitdiagram.com/aaravhmodi/motionplay/diagram.png)](https://gitdiagram.com/aaravhmodi/motionplay)

Drawn from the code by [GitDiagram](https://gitdiagram.com/aaravhmodi/motionplay). Click the picture to explore it.

## What it does

A hackathon project for the Google DeepMind challenge: turn a phone into a motion controller, and make the feedback about your swing measurable instead of vague.

<table>
<tr>
<td width="50%" valign="top">

**Swing to bowl**

Scan the QR code, hold the screen, swing, release. A 3D lane with real pin physics and ten-frame scoring.

</td>
<td width="50%" valign="top">

**Coaching after each throw**

One insight, one tip and a consistency score over your last 20 throws. Ask for gentler movements and the controls adapt.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Phone replay**

A small figure repeats your swing from the phone's own rotation data.

<img src="docs/replay.png" alt="A 3D figure replaying the swing">

</td>
<td width="50%" valign="top">

**Swing Lab**

Your measured rotation speed through the swing, laid over your best throw.

<img src="docs/coach.png" alt="The Swing Lab motion profile chart">

</td>
</tr>
</table>

Optional extras: a voice coach you can talk to while bowling (Gemini Live), and camera feedback from your laptop webcam (MediaPipe Pose).

## Set it up

You need a [Gemini API key](https://aistudio.google.com/apikey) and either Docker or Node 22.12+. Phones only share motion sensors over **HTTPS**, so a real phone needs step 2.

**1. Start it.**

```sh
git clone https://github.com/aaravhmodi/motionplay && cd motionplay
cp .env.example .env          # add your Gemini API key
docker compose up -d --build  # http://127.0.0.1:8099
```

Without Docker: `npm install && npm run build && GEMINI_API_KEY=your-key npm start`.

**2. Put HTTPS in front of it**, one of:

- **Tailscale** (private, both devices signed in): `tailscale serve --bg --https=8445 http://127.0.0.1:8099`
- **Public and temporary**: `docker compose --profile tunnel up -d`. Anyone with the address can use your Gemini key.
- Your own Caddy or nginx with a domain.

## Play

1. Open the HTTPS address on your laptop.
2. Scan the QR code with your phone, tap **Enable motion** and allow the sensor prompt.
3. Hold the screen, swing, and release to let go of the ball. Keep a firm grip on the phone.
4. Look at **Replay** and **Coach** on the laptop. A game has ten frames; **New game** restarts.

No phone handy? **Simulated throw** plays without one.

## Architecture

| Part | Where | What it does |
|---|---|---|
| Pairing and transport | `server/relay.js`, `src/net.js`, `src/controller/` | In-memory rooms over HTTP long-polling, so phone and laptop need not share a network. QR pairing, sensor permission, haptics on release |
| Motion | `src/motion/` | Sample validation, feature extraction, and the adjustable mapping to throw parameters |
| Game | `src/game/` | Three.js lane, cannon-es physics (12 solver iterations, sleeping bodies), ten-frame scoring, audio |
| Swing Lab and replay | `src/ui/swinglab.js`, `src/ui/twin.js` | Measured profile over the best throw; a small 3D figure that repeats the swing from gyro rates alone |
| Coach | `api/coach.js`, `src/coach/` | Gemini via `@google/genai`, JSON schema output, labeled local fallback if unavailable |
| Adapt and plan | `api/adapt.js`, `api/plan.js`, `src/ui/` | Control adaptation and practice plans, each with tests |
| Voice | `api/live-token.js`, `src/coach/live.js` | Gemini Live session with function calls into the game |
| Camera | `src/camera/` | MediaPipe Pose landmarks (33 per sample), joint angles scaled by frame aspect, replay |
| Shared contract | `src/shared/contract.js` | `Sample`, `Features`, `ThrowParams`, `ThrowResult`, `CoachReply`, written first so parallel work fit together |

### How a throw works

```mermaid
flowchart LR
  P[Phone browser<br/>touch + DeviceMotion] -->|samples| R[Node relay<br/>HTTP long-poll rooms]
  R --> L[Laptop browser]
  L --> F[Deterministic features<br/>duration · peak accel · peak rotation<br/>twist · twist timing · smoothness]
  F --> M[Control mapping<br/>speed · angle · hook]
  M --> G[Three.js + cannon-es<br/>pins · scoring]
  G --> C[Gemini coach<br/>structured JSON]
  F --> C
  C --> S[Swing Lab · tips · plan]
```

1. Hold the phone screen to record. Recording only while held makes swing detection trivial.
2. Release to let go of the ball. The phone sends one validated batch of **3 to 360** samples
   (`t`, acceleration, rotation rate on three axes); the laptop rejects anything non-finite,
   out of order or implausibly large.
3. The laptop computes swing features **locally and deterministically**: duration, peak
   acceleration, peak rotation speed, wrist twist and when in the swing it happened, smoothness.
4. Features map to ball speed, direction and hook. **Physics decides the pins**, not the model.
5. Features, result and the last 20 throws go to the coach; the reply is validated against a
   schema before anything is shown.

## Where Gemini is used, and where it is not

Gemini **explains and adapts**; it never decides what the pins do.

- **Not in the loop:** feature extraction, control mapping, physics, scoring. All deterministic and
  unit-tested.
- **In the loop:** coaching text, control adaptation, practice plans, voice, and multimodal feedback
  when the camera is on. Every structured reply is parsed and validated, and the request body is
  size-capped on the server.
- **Key handling:** `GEMINI_API_KEY` lives only in `.env.local` and the server environment, never in
  a `VITE_` variable or client source.

## Develop

```text
npm install
echo GEMINI_API_KEY=your-key > .env.local   # git-ignored
npm run dev
npm test
node scripts/verify-coach.mjs   # one real Gemini check with synthetic measurements
```

## Limits

Stated plainly, because the demo is easy to over-read:

- A phone gives true **rotation**, not true **arm position**. The replay draws a rigid arm at an
  assumed length and is labeled a motion profile, not a 3D reconstruction.
- It is **not** multiplayer, a native app, calibrated motion capture, a trained model, a medical
  product, or a proven bowling trainer. Accessibility and skill-improvement benefits are design goals,
  not validated claims.
- Automated tests cover the logic. Check real-phone sensors, the microphone, the webcam and live
  Gemini calls on your own hardware.
- Swing Lab shows measured angular velocities, not a reconstructed arm path. Coaching falls back to a
  labeled local response when Gemini is unavailable.
