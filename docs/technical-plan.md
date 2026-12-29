# Vikram Daddy AI — Technical Plan

*Draft, 29 December 2026. To be refined as prototypes prove what works.*

## 1. Technology

**App (Android + iOS, one codebase): Flutter**
One codebase for both platforms, good performance, strong support for video, audio, camera and animations. The app shell, screens, parent controls and scene switching live here.

**Daddy character: two layers**
- *Now (prototype):* realistic AI-generated video of Vikram — moving, talking, changing background and outfit by scene. Fast to create, proves look, voice and mood.
- *Real app:* a proper real-time 3D Vikram built from photo/video capture (face, body, expressions, gestures), rendered in the app with a 3D engine (Unity embedded in Flutter, or native 3D), driven by animation for walking, sitting, gesturing, lip-sync and expressions. Outfits and South Indian backgrounds are swappable scene assets, changed daily, by mood and by topic.

**Brain: AI language model with Daddy's memory**
A large language model, guided by a carefully built "Daddy profile": Vikram's values, stories, phrases, South Indian slang, rules for each age stage, and separate memory for Sasti Kutti and Sanu Kutti. Safety filters and age gates sit in front of every reply.

**Voice: Vikram's own voice**
Voice cloning from Father Capture recordings, speaking English, Telugu, Tamil and Hindi in his South Indian accent and slang. Speech recognition listens to the girls in the same four languages.

**Backend: small cloud server**
Accounts (parents first, daughters as they grow), memory storage, scene/outfit delivery, safety logging for parents, and sync between Android and iOS. Data encrypted, exportable, backed up — built for 40 years, not 40 days.

## 2. Standalone or online?

**Hybrid — this is the right answer for this app.**

- *Works offline (standalone):* Daddy's character, core scenes and outfits, recorded stories and messages, favourite songs/games, and basic interactions. If there is no internet, Daddy is still there.
- *Needs internet (online):* open-ended AI conversation, understanding new questions in four languages, voice generation for new sentences, memory sync across devices, and updates to scenes, outfits and age stages.
- *Why not fully standalone?* A phone cannot run a father-level AI brain and realistic voice in four languages fully offline today, and a 40-year app must be updatable as the girls grow and technology improves.
- *Why not fully online?* Daddy must never disappear because Wi-Fi dropped, and family data must not depend entirely on someone else's server. Offline core + online intelligence is the safest design.

## 3. Payments and subscriptions

**Creating it**
- Building the prototype and first version with Muse: no separate payment from Vikram for my work.
- If Vikram later hires developers, designers or a 3D artist, that is a separate cost he chooses.

**Publishing it (only when ready for the stores)**
- Apple Developer Program: about ₹8,700 per year in India ($99/year).
- Google Play Console: $25 once (about ₹2,300), no yearly fee.
- For family-only testing first, we can use test distribution and delay store fees until the app is ready.

**Maintaining it (running costs, monthly, usage-based)**
- AI conversation and voice: pay-per-use API costs, roughly proportional to how much the girls talk to Daddy. For one family, this should be modest — comparable to a streaming subscription, not a salary — and we will measure real usage in the prototype before committing.
- Cloud server and storage: small monthly cost for backend, memory, scenes and backups.
- Domain and miscellaneous services: small yearly cost.
- No subscription is required from Sasti Kutti or Sanu Kutti. If this ever becomes a product for other families, that is a separate decision with its own pricing.

**Long-term rule:** keep running costs low, data exportable, and the offline core working even if a paid service is stopped. A 40-year promise must not depend on one company's subscription.

## Update — family only, no stores (29 December 2026)

Vikram does not want to publish on Apple App Store or Google Play. Vikram Daddy AI is only for Sasti Kutti and Sanu Kutti.

That means:
- No Apple Developer fee and no Google Play fee.
- Private distribution: Android can install directly from a private file/link. On iOS, a private web app added to the home screen works without the App Store; a native iOS install outside the store is restricted by Apple and would need a developer account, so the family-first route is web/PWA for iOS plus direct Android install, both from the same Flutter codebase.
- Access is private: only family devices, protected by login. No public listing, no strangers, no ads, no data selling.
- Running costs remain only the small AI/cloud usage costs, which we will measure and keep low.
