![JannConnect original project banner](docs/assets/banner.svg)

# JannConnect

A civic-tech prototype that helps people discover welfare schemes, understand eligibility information and navigate to official application destinations.

![React](docs/assets/badges/react.svg) ![Vite](docs/assets/badges/vitejs.svg) ![Tailwind CSS](docs/assets/badges/tailwindcss.svg) ![Firestore](docs/assets/badges/firebase.svg)

## Discover, understand and connect

- Browse scheme categories and government/NGO-oriented routes, search results and scheme detail pages.
- Read benefits, eligibility, documents and application guidance, with official destination links where supplied by scheme records.
- Use English/Hindi controls, theme settings and accessibility preferences: text size, contrast, grayscale and reduced motion.
- Keep bookmarks in browser-local storage; complete a profile and view rule-based ranked scheme matches.
- Connect scheme/profile screens to Firestore through explicit service modules.

This is a team hackathon prototype, not an official government portal, verified eligibility decision or secure public account service. Accessibility controls exist in source; comprehensive accessibility compliance is not established.

![JannConnect source-based architecture](docs/assets/architecture.svg)

*Diagram reflects the current source, not proposed production infrastructure.*

## Source map and implemented boundaries

| Area | Actual implementation |
|---|---|
| `src/pages/`, `src/App.jsx` | React Router discovery, scheme details, onboarding, dashboard and support routes |
| `src/context/` | Language/theme/accessibility preferences, browser bookmarks and local user state |
| `src/services/schemesService.js` | Firestore scheme reads |
| `src/services/userService.js` | Custom Firestore user/profile lookup, creation and update |
| `src/pages/Dashboard.jsx` | Deterministic filtering/scoring using profile and eligibility fields |
| Voice/chat components | Provider-oriented code exists; runtime functionality is unverified and has known integration issues |

The account flow is **not Firebase Authentication**: `AuthContext` persists a local user object and `userService.js` stores/compares passwords directly in Firestore. Do not use real credentials or personal profiles. Database authorization rules and account security need a separate review; UI route/state checks do not enforce server permissions.

## Setup and usage

Use Node.js **20.19+ or 22.12+** compatible with the locked Vite package.

```sh
git clone https://github.com/ShreySharma15/JannConnect.git
cd JannConnect
npm ci
npm run dev
```

Vite normally prints a URL on port 5173. `npm run build`, `npm run preview` and `npm run lint` are the existing scripts; no automated test script is defined. Setup commands are instructions, not new passing checks.

The existing Firebase web configuration is in `src/services/firebase.js`. Configure a separate test project and reviewed rules before any account/profile interaction. No emulator/mocked-data mode is supplied in this snapshot. The frontend can contact production services as configured; a documentation-only clone is not an isolated database fixture. Do not run `uploadSchemes.js` against a live project for documentation.

Provider-related `VITE_*` values are browser-exposed. Do not put secret provider credentials into client environment variables. The previously revoked tracked value has been removed from the current tree; local environment files are ignored and `.env.example` contains blank placeholders only. See [local environment configuration](docs/ENVIRONMENT.md). Leave provider credentials unset; this configuration cleanup does not redesign provider or account flows. Application logic and Firebase settings are unchanged. Genuine app screenshots were deferred because an installed isolated frontend/database fixture is unavailable; no mock UI is presented as a screenshot.

## Proposed work

Broader AI recommendations, real-time government API ingestion and a mobile app remain proposed where not implemented. Current dashboard ranking is rule-based, not trained machine learning. Voice/chat code presence does not establish a working deployed integration.

## Team and personal contributions

Original project credit: **Team Cookies Of the Dark Web**, HackElite Hackathon. Shrey Sharma confirms contributions to **UI/UX, database work and integrations**. Retain the contributions of Atharv-start, ShreySharma15, Prisha5718 and AdityaG346; see [upstream JannConnect](https://github.com/Atharv-start/JannConnect) and [contributors](https://github.com/Atharv-start/JannConnect/graphs/contributors). The fork is not claimed as sole-authored. No upstream changes or pull requests were made. The original hackathon purpose statement is retained as context, not a software licence.


## Attribution and verification

Application logic, dependencies, existing assets and licensing are preserved. The separate current-tree configuration cleanup is documented above. No new build, model training, dependency installation or provider/database test is claimed by this documentation refresh. [Technology icon notices](docs/assets/badges/THIRD_PARTY_NOTICES.md). No project software licence was added.
