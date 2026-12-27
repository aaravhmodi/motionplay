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

<!-- architecture-diagram -->
### Architecture diagram

```mermaid
flowchart TD

subgraph group_phone_controller["Phone controller"]
  node_controller_app["Controller app<br/>[main.js]"]
  node_motion_capture["Motion capture<br/>[capture.js]"]
  node_haptics["Haptics<br/>[haptics.js]"]
  node_relay_client["Relay client<br/>[net.js]"]
end

subgraph group_relay["Relay"]
  node_websocket_relay["WebSocket relay<br/>[relay.js]"]
end

subgraph group_laptop_game["Laptop game"]
  node_game_bootstrap["Game bootstrap<br/>[main.js]"]
  node_camera_and_pose["Camera and pose<br/>[index.js]"]
  node_replay["Replay<br/>[replay.js]"]
  node_bowling_game["Bowling game<br/>[index.js]"]
  node_pin_physics["Pin physics<br/>[physics.js]"]
  node_scoring["Scoring<br/>[scoring.js]"]
  node_game_audio["Game audio<br/>[audio.js]"]
end

subgraph group_coaching["Coaching"]
  node_motion_features["Motion features<br/>[features.js]"]
  node_coach_client["Coach client<br/>[index.js]"]
  node_coach_schema["Coach schema<br/>[schema.js]"]
  node_coach_api["Coach API<br/>[coach.js]"]
  node_plan_api["Plan API<br/>[plan.js]"]
  node_adapt_api["Adapt API<br/>[adapt.js]"]
end

node_gemini{{"Gemini"}}

node_controller_app -->|"captures motion"| node_motion_capture
node_controller_app -->|"gives feedback"| node_haptics
node_controller_app -->|"streams pose"| node_relay_client
node_relay_client -.->|"relays pose"| node_websocket_relay
node_websocket_relay -.->|"delivers swing"| node_game_bootstrap
node_game_bootstrap -->|"replays swing"| node_replay
node_game_bootstrap -->|"tracks pose"| node_camera_and_pose
node_game_bootstrap -->|"runs lane"| node_bowling_game
node_bowling_game -->|"simulates pins"| node_pin_physics
node_bowling_game -->|"scores frames"| node_scoring
node_bowling_game -->|"plays sound"| node_game_audio
node_game_bootstrap -->|"extracts features"| node_motion_features
node_motion_features -.->|"requests coaching"| node_coach_client
node_coach_client -.->|"analyzes swing"| node_coach_api
node_coach_api -->|"generates feedback"| node_gemini
node_coach_client -->|"validates response"| node_coach_schema
node_adapt_api -.->|"builds practice plan"| node_plan_api
node_plan_api -->|"plans drills"| node_gemini

click node_controller_app "https://github.com/aaravhmodi/motionplay/blob/main/src/controller/main.js"
click node_motion_capture "https://github.com/aaravhmodi/motionplay/blob/main/src/controller/capture.js"
click node_haptics "https://github.com/aaravhmodi/motionplay/blob/main/src/controller/haptics.js"
click node_relay_client "https://github.com/aaravhmodi/motionplay/blob/main/src/net.js"
click node_websocket_relay "https://github.com/aaravhmodi/motionplay/blob/main/server/relay.js"
click node_game_bootstrap "https://github.com/aaravhmodi/motionplay/blob/main/src/main.js"
click node_camera_and_pose "https://github.com/aaravhmodi/motionplay/blob/main/src/camera/index.js"
click node_replay "https://github.com/aaravhmodi/motionplay/blob/main/src/camera/replay.js"
click node_bowling_game "https://github.com/aaravhmodi/motionplay/blob/main/src/game/index.js"
click node_pin_physics "https://github.com/aaravhmodi/motionplay/blob/main/src/game/physics.js"
click node_scoring "https://github.com/aaravhmodi/motionplay/blob/main/src/game/scoring.js"
click node_game_audio "https://github.com/aaravhmodi/motionplay/blob/main/src/game/audio.js"
click node_motion_features "https://github.com/aaravhmodi/motionplay/blob/main/src/motion/features.js"
click node_coach_client "https://github.com/aaravhmodi/motionplay/blob/main/src/coach/index.js"
click node_coach_schema "https://github.com/aaravhmodi/motionplay/blob/main/src/coach/schema.js"
click node_coach_api "https://github.com/aaravhmodi/motionplay/blob/main/api/coach.js"
click node_plan_api "https://github.com/aaravhmodi/motionplay/blob/main/api/plan.js"
click node_adapt_api "https://github.com/aaravhmodi/motionplay/blob/main/api/adapt.js"

classDef toneNeutral fill:#f8fafc,stroke:#334155,stroke-width:1.5px,color:#0f172a
classDef toneBlue fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#172554
classDef toneAmber fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
classDef toneMint fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#14532d
classDef toneRose fill:#ffe4e6,stroke:#e11d48,stroke-width:1.5px,color:#881337
classDef toneIndigo fill:#e0e7ff,stroke:#4f46e5,stroke-width:1.5px,color:#312e81
classDef toneTeal fill:#ccfbf1,stroke:#0f766e,stroke-width:1.5px,color:#134e4a
class node_controller_app,node_motion_capture,node_haptics,node_relay_client toneBlue
class node_websocket_relay toneAmber
class node_game_bootstrap,node_camera_and_pose,node_replay,node_bowling_game,node_pin_physics,node_scoring,node_game_audio toneMint
class node_motion_features,node_coach_client,node_coach_schema,node_coach_api,node_plan_api,node_adapt_api toneRose
class node_gemini toneIndigo
```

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
