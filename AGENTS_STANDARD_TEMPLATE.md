# Universal AGENTS.md Standard Blueprint
## High-Performance Operational Constitution for AI Coding Agents

> **Usage Note**: Copy this file as `AGENTS.md` into the root directory of any new project (React, Next.js, Vue, Node.js, Python, Full-stack, Mobile PWA). Fill in the placeholder fields in **Section 7** to customize it for the project in under 3 minutes.
> 
> **Format Rule**: Written in **Telegraphic Imperative English** to maximize instruction adherence, minimize token overhead, and prevent prompt dilution across AI coding agents (Antigravity, Cursor, Claude Code, Windsurf, Devin, Codex).

---

# [PROJECT_NAME] — Architecture & AI Coding Conventions

> ⛔ **INVIOLABLE RULE**: Never delete, disable, or degrade existing business logic, UI/UX behaviors, features, or data flows unless explicitly instructed. All modifications must be strictly additive, optimizations, or surgical bug fixes.
> ⚡ **CONSTITUTION INTEGRITY**: Write and maintain this document strictly in **Telegraphic Imperative English** to minimize token consumption and maximize LLM attention density.

---

## 0. Core Operating Mindset for AI Agents

1. **Think Before Coding & Clarify Ambiguity**:
   - Always inspect the SSoT contracts (`src/types/` or `src/api-contracts.ts`) and directory architecture before modifying code.
   - Assess blast radius across dependent modules, storage keys, and state slices.
   - **If any requirement, data contract, edge case, or user intent is ambiguous, STOP and ask the user to clarify before writing code.** Never make destructive assumptions.
2. **Surgical, Non-Destructive Modifications**:
   - Touch ONLY the exact file, component, or function required.
   - Never rewrite entire modules from scratch when editing a few lines.
   - Preserve all existing comments, docstrings, type annotations, and adjacent business logic.
3. **Simplicity First & Reuse Existing Primitives**:
   - Always search `src/lib/`, `src/utils/`, and `src/hooks/` before creating new helper functions. Avoid code duplication.
   - Never add third-party npm packages without explicit user approval or architectural necessity.
4. **Strict Line Ceiling (< 500 Lines / File)**:
   - Every file must remain strictly under `500` lines.
   - If a file approaches ~450 lines, proactively split sub-components or business helpers into a `*Parts/` subfolder or dedicated service files.
   - Tab or page orchestrators (`<PageName>.tsx`) should remain lean (`< 300–400` lines) acting solely as orchestrators.
5. **Autonomous Verification Loop (Definition of Done)**:
   - Implement -> Type-Check (`tsc --noEmit`) -> Build (`npm run build`) -> Lint/Test.
   - Never declare a task complete until zero syntax errors, zero type errors, and zero build warnings remain.

---

## 1. Single Source of Truth (SSoT) & 3-Step Workflow

### SSoT Lookup Order
1. **`ARCHITECTURE.md`**: Folder structure, module taxonomy, and service catalog. Never introduce non-conforming folders or arbitrary root directories.
2. **`src/types/` or `src/api-contracts.ts`**: Canonical definitions for entities, domain models, enums, API payloads, and state action signatures. Always read types here; never invent property names.
3. **`src/lib/storage/` or `src/lib/sync/`**: SSoT for data persistence, serialization schemas, cache keys, and remote sync protocols.

### 3-Step Execution Workflow
1. **Analyze Contracts**: Read target interface signatures and verify data shapes against SSoT before editing.
2. **Surgical Implementation**: Apply changes respecting the `< 500` lines ceiling, strict TypeScript (zero `any`), atomic state selectors, and decoupled UI components.
3. **Verify & Validate**: Run automated typecheck and build commands. Verify both mobile and desktop responsiveness.

---

## 2. Directory Architecture & Modular Splitting

```
src/
├── api-contracts.ts       # Canonical SSoT for API & Store interfaces
├── types/                 # Shared domain entity models
├── store/                 # State management (Zustand / Redux slices)
│   ├── useAppStore.ts     # Combined store hook
│   └── slices/            # Modular state slices
├── components/            # UI components grouped by feature domain
│   ├── <FeatureName>/     # Feature container / tab orchestrator
│   │   ├── <Feature>.tsx  # Lean orchestrator (< 300 lines)
│   │   └── <Feature>Parts/# Modular sub-components & sub-hooks (< 450 lines)
│   └── common/            # Reusable atomic UI primitives (Button, Modal, Input)
├── hooks/                 # Reusable React custom hooks
├── lib/                   # Pure business logic, calculation engines, storage services
└── assets/                # Static assets, SVG icons, fonts
```

- **Modular Sub-Folder Standard (`*Parts/`)**:
  - When a feature component grows complex, decompose it into `<FeatureName>Parts/`.
  - Sub-components must receive primitive or specific props; avoid passing monolithic store objects down deep component trees.
- **Lazy Loading (JIT Code Splitting)**:
  - Mount heavy modals, dialogs, canvas widgets, and charting tools just-in-time (`{isOpen && <Modal />}`).
  - Wrap non-critical routes/modals with `React.lazy` / `lazyWithRetry` and `<Suspense fallback={null}>`.
  - Dynamically load heavy external libraries (`xlsx`, `pdfjs`, `jspdf`, `konva`, `chart.js`) via `await import(...)` inside event handlers to keep the initial bundle light.

---

## 3. State Management & Reactive UI Lifecycle

1. **Atomic Selectors & Shallow Subscriptions**:
   - Always extract minimal state slices (e.g., `useAppStore(s => s.activeId)` or `useShallow(...)`).
   - Never call `const store = useAppStore()` without selectors, as it triggers re-renders on every unrelated state update.
2. **0ms Optimistic UI & Reversible Mutex**:
   - Update in-memory state instantly on user input (clicks, drags, keystrokes) to deliver native 60 FPS responsiveness.
   - Enqueue remote network sync in the background with automatic rollback and error notification on network failure.
3. **Active Gesture Performance**:
   - Fast-typing text fields and sliders must use local state with debounced persistence (300ms–500ms) to prevent freezing the UI.
   - Interactive buttons must include tactile feedback classes (`active:scale-95 transition-transform touch-manipulation`).

---

## 4. Storage, Synchronization & Offline Resilience

1. **Local-First Tiered Storage Hierarchy**:
   - **Tier 1 (0ms - Memory)**: Zustand / React State for immediate UI consumption.
   - **Tier 2 (< 15ms - Disk Cache)**: IndexedDB (via Dexie) or `localStorage` for instant offline boot and session hydration.
   - **Tier 3 (Background - Remote Cloud)**: Cloudflare R2, S3, Firebase, or REST/GraphQL backend for durable multi-device synchronization.
2. **Change-Gated Sync (Fingerprinting)**:
   - Compute deterministic hashes or fingerprints of local data payloads before dispatching network uploads.
   - **Strictly eliminate unnecessary auto-saves**: Never trigger cloud writes when reading, switching tabs, filtering, or viewing data.
3. **App Lifecycle Event Handlers**:
   - **On App Open (Boot)**: Hydrate instantly from local disk cache, then fetch remote diffs asynchronously in the background.
   - **On App Exit / Switch**: Bind `beforeunload`, `pagehide`, and `visibilitychange (hidden)` to flush pending edits safely if and only if `hasUnsavedEdits === true`.
   - **On Reconnect**: Listen to `online` and `focus` events to reconcile stale state with the server.

---

## 5. UI/UX, Design Consistency & Accessibility

1. **Consistent Visual Language**:
   - Follow clean Tailwind CSS utility classes; avoid hardcoded magic numbers in inline styles.
   - Ensure high-contrast readability across both Light and Dark modes (`text-slate-800 dark:text-slate-100`).
   - Tables with many columns must use `min-w-full w-max text-left border-collapse` inside horizontal scroll containers to prevent column squeezing or truncated text.
2. **Defensive Layout Design**:
   - All text containers must accommodate variable-length content gracefully (`truncate`, `line-clamp`, or explicit `min-w-[...]`).
   - Numeric inputs must suppress disruptive browser up/down steppers via `[appearance:textfield] [&::-webkit-outer-spin-button]:appearance-none [&::-webkit-inner-spin-button]:appearance-none`.
3. **Keyboard & Touch Accessibility**:
   - Every modal and drawer must be dismissible via the `Escape` key and background overlay clicks.
   - Ensure clean unmounting of global event listeners (`window.removeEventListener`) to prevent memory leaks.

---

## 6. Code Quality, Type Safety & Security Guardrails

1. **Strict TypeScript Standards**:
   - Zero tolerance for `any` or loose type assertions (`as unknown as T`) in business-critical code.
   - Enforce explicit return types on services, calculation engines, and exported utilities.
   - Normalize string comparisons defensively (`String(val || '').toLowerCase().trim()`).
2. **Security & Data Privacy**:
   - Never commit API secrets, private keys, auth tokens, or passwords to git.
   - Validate and sanitize all user imports (Excel, CSV, JSON) before writing to state or disk.
3. **Safety & Destructive Command Boundaries**:
   - Never execute destructive shell operations (`rm -rf /`, `git reset --hard`, `git push --force`) without explicit confirmation.
   - Never bypass sandbox controls, proxies, or authentication mechanisms.

---

## 7. Definition of Done (DoD) Verification Checklist

Before reporting completion of any task to the user, the AI Agent must self-audit against this checklist:

- [ ] **Contract Integrity**: All modified functions match `src/api-contracts.ts` / `src/types/`.
- [ ] **Line Count Audit**: Every touched file is strictly `< 500` lines (`wc -l <file>`).
- [ ] **Zero Regression**: No existing features, buttons, tabs, or data flows were disabled or broken.
- [ ] **Type-Check Verification**: Ran `npx tsc --noEmit` and resolved all type errors (0 errors).
- [ ] **Production Build**: Ran `npm run build` and verified the build succeeds cleanly.
- [ ] **Clean Git State**: Only relevant files modified; no stray temp files or debug logs left behind.
- [ ] **User Communication**: Concise explanation in polite Vietnamese/English with clickable file links.

---

## 8. Project Quick-Config Matrix (Customization Template)

| Configuration Item | Project Value | Description |
| :--- | :--- | :--- |
| **Project Name** | `[YOUR_APP_NAME]` | Name of the web/mobile app |
| **Primary Framework** | `React 19 / Vite` | UI Framework & Bundler (e.g. Next.js 15, Vite React) |
| **State Management** | `Zustand` | Client state library (e.g. Zustand, Redux Toolkit) |
| **Client Storage** | `Dexie (IndexedDB) + localStorage` | Tier 2 Offline cache |
| **Cloud Storage / Backend** | `Cloudflare R2 / REST API` | Remote durable storage (R2, S3, Firebase, Supabase) |
| **SSoT Contract File** | `src/api-contracts.ts` | Single Source of Truth file for interfaces |
| **Verification Command** | `npx tsc --noEmit && npm run build` | Mandatory validation check |
| **Deploy Target** | `Cloudflare Pages / Vercel` | Hosting target environment |
