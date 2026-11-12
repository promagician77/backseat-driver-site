# Backseat Driver steering lab

A working model of the hardest part of Backseat Driver: reading a phone that turns with the BoltWheel
inside a moving car, and keeping the game level while the screen turns up to ±90°.

- **Desktop:** drag the teal wheel (or hold ← →, or use the "Wheel angle" slider). Set the car to
  *Roundabouts* and switch filters to see what cornering does to each one.
- **Phone:** tap *Drive with this phone*. Turn rotation lock on, hold the phone in landscape, keep it
  straight for 1.5 s while it calibrates, then turn it like a wheel. iPhone asks for Motion & Orientation
  access; this needs the https link (Vercel provides it).
- Both games are playable: **Beginner** (three lanes, the wheel picks the lane, stars, three hearts,
  game over, one-tap restart) and **Advanced** (3D course, analogue steering, gas and brake, coins,
  traffic, cones, laps, race complete). The four BoltWheel buttons are simulated on screen, on the
  keyboard and on any gamepad, and can be remapped.

## Measured

All numbers are produced by scripts in this repo and can be re-run (see "Run it").

**Sensor filter, simulated drives** (`npx tsx tools/bench.ts` → `public/data/bench.json`)

Settings for every filter were tuned on drives 1–10 (5 min each); scores are from 30 different drives
of 10 min (5.0 h of Beginner lane play, 5.0 h of analogue steering), 100 Hz.

| Filter | p95 error | Worst | Wrong lane | Unwanted lane changes / h | Advanced p95 |
|---|---|---|---|---|---|
| Accelerometer tilt | 18.5° | 83.8° | 6.82% | 164.3 | 18.5° |
| Gyro only | 97.1° | 243.3° | 51.71% | 185.2 | 67.7° |
| Complementary | 4.9° | 17.4° | 0.47% | 11.4 | 4.6° |
| **Gated fusion (used)** | **1.5°** | **6.1°** | **0.20%** | **4.2** | **1.6°** |

- Wheel held straight on a steady 0.3 g curve: accelerometer tilt is 17.9° off (atan(0.3) = 16.7°
  plus about 1.2° of body roll); gated fusion 1.3°.
- Change one thing at a time (10 drives each): gated p95 stays between 1.47° and 1.72° for 60 Hz
  sensors, no gyro bias, vertical screen, 25° mount tilt, opposite mount tilt, 0.45 g cornering,
  doubled bumps. The complementary filter ranges from 4.6° to 21.6° across the same set.
- Ablation: without removing the car's yaw from the gyro, p95 is 84.5°; without the gates, 15.9°;
  without bias learning, 2.0°.
- Cost: about 150–175 ns per sensor sample in TypeScript on Node, 99 ns in C#.

**Unity C#** (`node tools/unity-check.mjs` → `public/data/csharp.json`)

- `Scripts/Core` compiled with dotnet 8.0.133 (C# 9, warnings as errors): 15 of 15 tests pass.
- Parity with the TypeScript filter on two exported drives (77,680 samples, 100 Hz and 60 Hz):
  largest difference 7.8e-16 rad; lane decisions identical.
- `Scripts/Runtime` type-checks against hand-written stand-ins for the Unity APIs it calls, once with
  `ENABLE_INPUT_SYSTEM` and once for the legacy input path.

**Web page** (`npm test`, `npm run qa` → `qa/qa-results.json`)

- 17 of 17 unit tests (roll maths, filters in a moving car, 60 Hz, gyro sign detection, lane hysteresis,
  steering curve, safe circle, OS auto-rotation, button mapping).
- 25 of 25 browser checks in headless Chromium on the production build, including:
  - world stays level at −90, −45, 0, 30, 60 and 90°: worst net rotation under 0.2° across runs;
  - live roundabouts with the wheel held straight: accelerometer tilt about 18° off, gated fusion within 1.5°;
  - phone path fed synthetic DeviceMotion events (Android sign and iOS's inverted sign): calibrates in
    1.5 s, follows +45°, −60°, +80° within 1.3°, locks the gyro sign on the first turn, HUD and menus
    counter-rotate to within 0.04° of the estimate;
  - Confirm walks home → car → map → how to play → game; Advanced 3D loads and renders;
  - axe-core (WCAG 2 A/AA + best practice): 0 violations; no horizontal overflow at 390, 1024 and
    1440 px; no console errors.

**Screen geometry** (in `bench.json`): on a 19.5:9 phone the circle that is visible at every angle is
36% of the screen; at 90° only 46% of the landscape frame is visible; zooming to fit at 60° shrinks
everything to 42%. That is why lanes, car, HUD and menus are designed inside the circle.

## Not measured

- Nothing here was recorded in a real car or on a real phone. The simulator models cornering, body
  roll, bumps, potholes, engine vibration, sensor noise, gyro bias, a tilted mount and the sensor sitting
  off the hub axis, but real data will differ; the filter needs a short retune from logged drives.
- The phone QA used synthetic events in headless Chrome, not a device. iOS Safari and Android Chrome
  sensor rates, axis signs and permission prompts still need a check on hardware.
- The Unity runtime scripts have not been run inside Unity.
- No USB button board was tested. The USB notes come from Apple, Google and Unity documentation and
  Apple developer forum answers.
- Frame rate on phones was not measured; the headless renderer is software GL.
- Car body roll (~1° at 0.3 g) is indistinguishable from steering for any phone-only method.

## Run it

```bash
npm install
npm run dev            # local site
npm test               # unit tests
npx tsx tools/bench.ts # tuning + held-out benchmark -> public/data/bench.json
node tools/unity-check.mjs   # C# tests, parity, stub type-checks, unity-scripts.zip
npm run build          # -> dist/
npx tsx tools/motion-trace.ts && npm run qa   # browser QA on the build
```

## Deploy

The `site/` folder in the kit (or `dist/` after a build) is static. Upload it to Vercel as-is:
`vercel.json` sets no framework, no build, output `.`, and sends `X-Robots-Tag: noindex, nofollow`.

## Layout

- `src/core/` steering filter, steering maps, screen geometry, button mapping, drive simulator, scoring
- `src/app/` page, games (Beginner canvas, Advanced three.js), menus, sensors, charts
- `unity/Assets/BackseatDriver/Scripts/` C# for Unity (`Core/` tested, `Runtime/` type-checked)
- `unity-tests/`, `unity-stubcheck/` C# test runner and stand-in type check
- `tools/` benchmark, parity export, motion trace, QA, PDF
