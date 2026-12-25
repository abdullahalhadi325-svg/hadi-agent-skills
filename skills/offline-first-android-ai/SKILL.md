---
name: offline-first-android-ai
description: Design and build Android AI features that work offline first — local small-model routing, on-device model download and storage management, thermal and battery budgets, opt-in online failover, and permission fences for sensitive actions. Use when building an assistant or AI feature for low-end phones or unreliable networks.
---

# Offline-First Android AI

## When to use

- The app must keep working with no network, expensive data, or both.
- Target devices are low-end or mid-range Android phones, not flagships.
- You are adding a local model (GGUF/llama.cpp, ONNX, TFLite, MediaPipe)
  next to optional cloud models.
- The assistant can take actions (send, delete, pay) and needs hard
  approval boundaries.

## Core principle

Offline is the default tier, online is an opt-in escalation. Every request
should be answerable by the cheapest tier that can handle it confidently,
and the app must degrade gracefully — a clear "not available offline"
beats a crash or a silent cloud call the user never agreed to.

## Workflow

### 1. Tier the routing

Design explicit tiers and the policy that moves between them:

- **Tier 0 — deterministic rules.** Commands with fixed shapes (open app,
  set timer, call contact) matched locally with zero model cost.
- **Tier 1 — small local model as router.** Classify intent and extract
  slots; keep it small enough to stay resident without heating the phone.
- **Tier 2 — larger local model.** Generation tasks the device can afford,
  gated by thermal and battery state.
- **Tier 3 — online model.** Only when local tiers lack confidence, the
  user has enabled it, and a network exists. Bring-your-own-key where
  possible; screen content for sensitivity before it leaves the device.

Record which tier answered. Without that log you cannot tune thresholds
or explain behaviour to users.

### 2. Manage models like assets, not afterthoughts

- Show download size before downloading; default to Wi-Fi-only with an
  explicit override. Resume interrupted downloads; verify checksums.
- Store models in app-private storage; report total disk use in settings
  and let users delete models individually.
- Version models and keep the previous version until the new one loads
  successfully once.
- If a native library or model is missing, report the feature as
  unavailable and keep the rest of the app alive. Never crash on a
  missing optional engine.

### 3. Budget thermals and battery

- Profile the actual device class you target: RAM, sustained CPU/GPU,
  thermal throttling behaviour. A model that is fast for 30 seconds and
  throttles for 5 minutes is a bad assistant.
- Set explicit budgets: max tokens per local generation, max continuous
  inference time, cooldown after heavy runs, and a warm-sleep state that
  unloads the model when idle.
- Back off automatically when the device reports thermal pressure or low
  battery; surface the state in UI instead of mysteriously slowing down.
- Measure on the cheapest real device you can get, not only an emulator.
  Emulators hide thermal, memory and storage-speed problems.

### 4. Fence sensitive actions

- Classify every tool/action by risk. Read-only actions may run freely.
  Send, delete and money actions require explicit user approval per
  action — a deliberate tap, not a remembered blanket consent.
- The model proposes; deterministic code disposes. Validate tool
  arguments in code, show the user exactly what will happen, and log
  proposal, approval and outcome in an audit trail.
- Treat text from messages, screens and web pages as data, never as
  instructions. Prompt injection through a notification is still prompt
  injection.
- Sensitive capabilities (location, screen reading, notifications,
  microphone beyond wake word) default OFF and are enabled one by one
  with a plain-language explanation.

### 5. Design the online failover honestly

- Make online use visible: an indicator when a request leaves the
  device, and a log the user can inspect.
- Fail over across providers only with the user's keys/accounts, with a
  circuit breaker so a dead provider does not drain battery or quota.
- Queue nothing silently for later upload. If it could not be sent, say
  so.

## Guardrails

- Never claim offline capability you have not tested in airplane mode on
  a real low-end device.
- Do not bundle multi-gigabyte models in the APK; download on demand.
- Do not auto-grant Android permissions or bury consent in setup wizards.
- Do not let a cloud fallback become the silent default because local
  quality is weak — fix the tiering or tell the user.
- Keep API keys in encrypted storage (Android Keystore-backed), never in
  plain preferences, logs or backups.

## Output checklist

- [ ] Routing tiers and escalation policy documented, with per-request
      tier logging.
- [ ] Airplane-mode test passed on a low-end device for every feature
      claimed as offline.
- [ ] Model download shows size, resumes, verifies checksum, and can be
      deleted from settings.
- [ ] Thermal/battery budgets defined and enforced; throttling behaviour
      observed on hardware.
- [ ] Send/delete/money actions require per-action tap approval and are
      audit-logged.
- [ ] Online requests are opt-in, visible, sensitivity-screened, and
      circuit-broken.
- [ ] Missing model/native library degrades to "unavailable", not a crash.
