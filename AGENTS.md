# Project Guidance

## User Preferences

- Modern environmental theme: forest green, light green, white and subtle earthy tones.
- Use React Router for all navigation and make sure every navigation link works.
- Responsive layouts with reusable components, modern cards and buttons, generous spacing, clean typography and hover effects.
- Keep the frontend organized and maintainable; do not create unnecessary files.
- Frontend UI only for this module: no backend functionality, no authentication, and no fake actions that claim a feature is complete.
- Preserve the existing green OKLCH theme, Fraunces/Figtree typography and reusable components in src/frontend/src/components/common.
- Keep the existing Home, About, Login and Registration pages and the shared PublicLayout intact when adding features.
- Never store plaintext passwords and never expose secrets in frontend code.
- Tree and growth records must always come from the backend; never use static sample data as application data.
- Growth monitoring updates are append-only: each update is a separate record and previous updates are never overwritten.
- Users manage only the tree records they are authorized to access: owners manage their own trees and admins manage any tree.

## Accepted Requirements

[Filled after each deployed build — what the user asked for and the build delivered]

## Verified Commands

- **typecheck**: `pnpm typecheck`
- **fix**: `pnpm fix`
- **build**: `pnpm build`

## Learnings

- Frontend commands run from src/frontend: pnpm typecheck, pnpm fix, pnpm build.
- Public pages share PublicLayout (Navbar + Footer); all navigation uses React Router Link/NavLink, never raw anchors.
- UI-only auth forms validate client-side and show an explicit 'UI preview only' notice on submit so they never imply a signed-in state.
- Hero sections use a background image plus a green gradient overlay so they stay readable if the asset fails to load.
- Biome useExhaustiveDependencies rejects a pathname dep whose effect only calls setters; reset state during render on path change instead.
- Backend auth lives in src/backend/lib/auth.mo (salted iterated SHA-256, self-contained) with types in src/backend/types/auth.mo and the public API in src/backend/mixins/auth-api.mo; main.mo wires the users/emailIndex maps, the auth mixin, api-doc and the OQL User entity.
- mo:core/Array has no init or tabulateVar; build mutable arrays with VarArray.repeat(0, n).
- Motoko imports must be at file top level, never inside a module {} or mixin {} block.
- Frontend auth state comes from src/frontend/src/context/AuthContext.tsx (useAuth); gate forms on useAuth().isSignedIn, never a locally captured identity, so they re-render after Internet Identity sign-in.
- useActor(createActor) from @caffeineai/core-infrastructure reads the canister id from env.json; no manual actor wiring is needed.
- AuthProvider must sit inside InternetIdentityProvider and QueryClientProvider in main.tsx.
- Protected routes use src/frontend/src/components/auth/ProtectedRoute.tsx, which passes state.from so Login can return the visitor to the intended path.
- Tree and growth backend lives in src/backend/lib/trees.mo and src/backend/lib/growth.mo with public APIs in mixins/tree-api.mo and mixins/growth-api.mo; main.mo declares trees, nextTreeId, growthRecords, growthByTree, nextGrowthId and includes both mixins.
- Owner/admin authorization is enforced in the backend (AccessControl.isAdmin plus record.owner == caller), not only hidden in the UI.
- Growth records are append-only: there is no update or delete method; addGrowthRecord appends a new id to the per-tree index and listGrowthRecords sorts chronologically.
- New stable state requires a pending migration under src/backend/migrations that preserves accessControlState, users and emailIndex; mops check verifies stable compatibility against it.
- Frontend tree/growth data hooks live in src/frontend/src/lib/trees.ts and src/frontend/src/lib/growth.ts (React Query over useBackendActor); shared UI in src/frontend/src/components/trees.
- AuthContext auto-provisions a profile for a freshly connected Internet Identity identity so protected routes work after II sign-in; guard with a per-principal attempted set so a failed register never loops.
- HealthStatus must be a value import from @/backend; a type-only import breaks enum member access.
- TreeRecord.owner is a Principal: compare via owner.toText() against the signed-in principal's toText().
- Biome useSemanticElements rejects role="status" on a div; use <output> for success and status banners.
