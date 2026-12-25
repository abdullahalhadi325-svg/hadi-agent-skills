---
name: bangla-voice-assistant
description: Build voice assistants that actually work in Bangla — speech recognition and synthesis realities, natural Bangla/English code-switching, wake-word trade-offs, captions, and low-end Android constraints. Use when designing or debugging a Bangla (Bengali) voice interface.
---

# Bangla Voice Assistant

## When to use

- Adding Bangla speech input/output to an app or assistant.
- Users naturally mix Bangla and English in one sentence (code-switching).
- The target phone is low-end and recognition may need to run offline.
- A previous attempt "supports Bangla" on paper but fails real speakers.

## Realities to design around

- **Code-switching is the normal case, not an edge case.** A sentence like
  "আগামীকাল সকাল ৯টায় meeting-এর reminder দাও" mixes scripts, English
  nouns and Bangla grammar. A pipeline that forces one language per
  utterance will mangle exactly the sentences users say most.
- **Names and numbers break first.** Person names, place names, phone
  numbers and amounts are where recognition errors hurt. Design
  confirmation flows for these instead of pretending accuracy is uniform.
- **Dialect and register vary.** Standard Bangla, regional dialects, and
  informal spoken forms differ enough that testing with one speaker in a
  quiet room proves almost nothing.
- **Environments are noisy.** Rickshaws, fans, markets, shared rooms.
  Assume background noise and other voices; design push-to-talk as a
  first-class alternative to always-listening.

## Workflow

### 1. Choose the speech stack deliberately

- Compare offline engines (for example Sherpa-based pipelines or other
  on-device models) against cloud recognition on: Bangla accuracy with
  code-switching, model size, latency on a low-end phone, and privacy.
- Check synthesis separately from recognition. A recogniser can be good
  while the Bangla voice sounds robotic or mispronounces conjuncts;
  users judge the assistant by its voice.
- Keep the engine behind an interface so you can swap models as Bangla
  support improves, without rewriting conversation logic.

### 2. Handle mixed language end to end

- Let recognition output mixed script; normalise afterwards (digits,
  common English loanwords, name spellings) rather than forcing a single
  script early.
- Build a small domain vocabulary: the user's contacts, app names, and
  frequent places. Biasing recognition toward known names fixes the most
  painful errors.
- For synthesis, decide per-sentence language handling: English words
  inside Bangla sentences should be pronounced as users say them, not
  spelled out letter by letter.
- Keep prompts and error messages in natural spoken Bangla. Formal
  written register sounds like a textbook reading aloud; users stop
  trusting it.

### 3. Wake word and listening states

- Always-listening costs battery and trust. Offer push-to-talk and
  tap-to-talk prominently; make wake word opt-in with its battery cost
  stated plainly.
- Show listening state unmistakably (animation plus caption), and make
  stopping trivial — a tap, a stop word, or a timeout.
- Use partial recognition results to start routing early, but never
  execute actions on partial transcripts. Confirm anything irreversible
  with the final transcript on screen.

### 4. Captions are not optional

- Show live captions of what was heard and what the assistant says.
  Captions rescue noisy environments, help users correct names, and make
  the assistant usable silently.
- Render Bangla captions with a font that shapes conjuncts correctly,
  generous line-height, and no letter-spacing (tracking breaks Bangla
  conjuncts and matras).
- Let users tap a mis-heard word/name to correct it; feed corrections
  into the domain vocabulary.

### 5. Test like your users live

- Test with multiple speakers, dialects, ages and genders — not only the
  developer's voice.
- Test in noise, at arm's length, with the phone in a pocket for wake
  word, and on the cheapest target device for latency and heat.
- Build a fixed phrase set (commands, names, numbers, code-switched
  sentences) and re-run it on every model/engine change. Track word
  error rate on that set, separately for names and numbers.

## Guardrails

- Never claim Bangla support based on a language list in a model's
  README; claim it based on your phrase-set results with real speakers.
- Do not send voice recordings to a cloud service without explicit,
  revocable consent and a visible indicator.
- Do not execute send/delete/money actions from voice alone; require an
  on-screen confirmation tap with the exact action spelled out.
- Avoid letter-spacing/tracking on any Bangla text in the UI.

## Output checklist

- [ ] Recognition and synthesis evaluated separately, with code-switched
      test phrases.
- [ ] Domain vocabulary (contacts, apps, places) biases recognition.
- [ ] Names/numbers get confirmation UI; actions never run on partial
      transcripts.
- [ ] Push-to-talk exists; wake word is opt-in with battery cost stated.
- [ ] Live captions for both directions, correctly shaped Bangla, no
      letter-spacing.
- [ ] Tested with several speakers/dialects, in noise, on a low-end
      device; phrase-set error rates recorded.
- [ ] Cloud voice processing, if any, is consented, indicated, revocable.
