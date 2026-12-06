# Local environment configuration

Vite loads local environment files at development/build time. `.env`, `.env.local` and environment variants are ignored; `.env.example` contains blank placeholders only. A previously revoked provider value was removed from the current tree. No replacement credential is supplied. This change does not remove historical copies and does not make provider integrations safe for production.

The unchanged source reads `VITE_DEEPGRAM_API_KEY` in `src/components/VoiceFeatures.jsx`, and `VITE_OPENAI_KEY` plus optional `VITE_OPENAI_MODEL` in `src/utils/ai.js`. The latter retains its existing source default when a model override is blank. Values prefixed `VITE_` are embedded in client code: do not put confidential provider credentials into these fields, even in ignored environment files. Leave provider values unset for the static/UI review; do not invoke provider paths. Missing-key handling and any provider-backed feature remain as implemented and are not newly certified here.

The source’s existing Firebase browser configuration is separate and unchanged. For isolated functional work use a separately authorised test project and reviewed database rules; do not authenticate, register users or call upload scripts against the current remote project. The current account implementation stores/compares passwords through custom Firestore services and browser-local state rather than Firebase Authentication. Its redesign is outside this configuration cleanup.

A server-side credential boundary and provider-error handling would require a separate application change and review. No such logic change, provider/database request, token replacement, production setting or upstream modification is included.
