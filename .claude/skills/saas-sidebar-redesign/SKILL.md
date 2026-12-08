---
name: saas-sidebar-redesign
description: Redesigns a Vue 3 app's navigation shell from a top nav bar into a modern SaaS-style vertical left sidebar, backed by a real CSS custom-property design-token system (color, spacing, radius, type). Produces the token set and layout spec, then delegates all .vue/CSS edits to the vue-expert subagent. Use this skill when asked to modernize or restyle a Vue app's UI, convert a top nav to a sidebar, add design tokens/CSS variables, fix inconsistent spacing/border-radius, or give the app a more polished/professional look.
---

# SaaS Sidebar & Design-Token Redesign

Redesign a Vue 3 app's navigation shell into a modern SaaS-style vertical sidebar with a consistent, token-driven spacing/color/radius system. This skill **never edits `.vue` files itself** — it decides the design, then hands a concrete spec to the `vue-expert` subagent (via the Task tool) to implement, then verifies the result visually.

## When this runs on this repo (`client/`) specifically

The current shell is `client/src/App.vue`: `.app` (flex-column) → `.top-nav` (sticky, `.nav-container{height:70px}`) with logo + 6 `.nav-tabs` + `LanguageSwitcher` + `ProfileMenu` → `FilterBar` (global, `position:sticky; top:70px`, hardcoded to the nav's height) → `.main-content` (router-view, `max-width:1600px`). App.vue's single unscoped `<style>` block is the de facto global stylesheet (`.page-header`, `.stats-grid`/`.stat-card`, `.card`/`.card-header`, tables, `.badge`), and several views re-declare pieces of it in their own scoped `<style>`. Zero CSS custom properties exist anywhere in `client/src` despite `client/CLAUDE.md` documenting `--primary-color`/`--danger-color` as intended best practice. Treat Sections 1-4 below as the concrete target state for this app; treat Section 5 as the process to get there on *any* Vue 3 app.

## 1. Design tokens

Do not invent a new palette. Reconcile what already exists in the app (slate neutrals, the two blues, green/blue/yellow/red status colors, 6/8/10px radii, 0.75–2.25rem type scale) into one `:root` block. Put it in the file that's the project's current "global stylesheet" — on this repo that's the top of `App.vue`'s `<style>` block (or a dedicated `src/styles/tokens.css` imported once, if `vue-expert` prefers extracting it).

```css
:root {
  /* Neutrals (slate) */
  --color-ink: #0f172a;            /* headings, high-emphasis text */
  --color-body: #334155;           /* body/table text */
  --color-muted: #64748b;          /* secondary text, labels */
  --color-subtle: #94a3b8;         /* placeholders, disabled */
  --color-border: #e2e8f0;         /* default borders */
  --color-border-strong: #cbd5e1;  /* hover borders */
  --color-surface: #ffffff;        /* cards, sidebar, topbar */
  --color-surface-muted: #f8fafc;  /* page background, table head */
  --color-surface-sunken: #f1f5f9; /* hover chips, sunken rows */

  /* Primary (reconciles #2563eb and #3b82f6 into one scale) */
  --color-primary-50:  #eff6ff;    /* active-item background */
  --color-primary-500: #3b82f6;    /* hover accents, focus rings */
  --color-primary-600: #2563eb;    /* default solid: buttons, active nav, links */
  --color-primary-700: #1d4ed8;    /* pressed state */

  /* Status */
  --color-success-bg: #d1fae5; --color-success-fg: #065f46; --color-success-solid: #059669;
  --color-warning-bg: #fed7aa; --color-warning-fg: #92400e; --color-warning-solid: #ea580c;
  --color-danger-bg:  #fecaca; --color-danger-fg:  #991b1b; --color-danger-solid: #dc2626;
  --color-info-bg:    #dbeafe; --color-info-fg:    #1e40af;

  /* Spacing (4px base grid) */
  --space-1: 0.25rem;  /* 4px  */
  --space-2: 0.5rem;   /* 8px  */
  --space-3: 0.75rem;  /* 12px */
  --space-4: 1rem;     /* 16px */
  --space-6: 1.5rem;   /* 24px */
  --space-8: 2rem;     /* 32px */

  /* Radius: 3 tiers replace the ad hoc 6/8/10px */
  --radius-sm: 6px;   /* badges, inputs, small buttons, chips */
  --radius-md: 8px;   /* buttons, selects, nav items */
  --radius-lg: 12px;  /* cards, modals, sidebar panel, page sections */

  /* Type scale (matches sizes already observed in the app) */
  --font-xs: 0.75rem;     /* table headers, badges */
  --font-sm: 0.8125rem;   /* filter selects, dense UI */
  --font-base: 0.9375rem; /* nav items, body copy */
  --font-lg: 1.125rem;    /* card titles */
  --font-xl: 1.5rem;      /* section headings */
  --font-2xl: 1.875rem;   /* page-header h2 */
  --font-3xl: 2.25rem;    /* stat-card values */

  /* Elevation */
  --shadow-sm: 0 1px 2px rgba(15, 23, 42, 0.04);
  --shadow-md: 0 4px 12px rgba(15, 23, 42, 0.06);
  --shadow-lg: 0 12px 24px rgba(15, 23, 42, 0.10);

  /* Shell layout */
  --sidebar-width: 248px;
  --sidebar-width-collapsed: 72px;
  --topbar-height: 60px;
}
```

**Reconciliation rule:** `#2563eb` becomes `--color-primary-600` (solid buttons, active nav state, links). `#3b82f6` becomes `--color-primary-500` (hover accents, focus rings) — both already existed in the app for subtly different purposes, so keep that distinction instead of collapsing to one value.

## 2. Sidebar shell layout

Replace `.app` / `.top-nav` / `.main-content` with a sidebar-plus-column layout. The sidebar owns branding, primary nav, and the account/locale controls that used to live in the top bar; the main column keeps a slim topbar for page context and houses `FilterBar` directly below it (no more hardcoded offset).

```html
<div class="app-shell">
  <aside class="sidebar" :class="{ collapsed: isCollapsed, open: isMobileOpen }">
    <div class="sidebar-brand">
      <!-- logo mark; collapses to mark-only at --sidebar-width-collapsed -->
      <span class="brand-mark">...</span>
      <span class="brand-text">{{ t('nav.companyName') }}</span>
    </div>

    <nav class="sidebar-nav">
      <router-link
        v-for="item in navItems"
        :key="item.path"
        :to="item.path"
        class="sidebar-nav-item"
        :class="{ active: $route.path === item.path }"
      >
        <span class="sidebar-nav-icon" v-html="item.icon" />
        <span class="sidebar-nav-label">{{ t(item.labelKey) }}</span>
      </router-link>
    </nav>

    <div class="sidebar-footer">
      <LanguageSwitcher />
      <ProfileMenu @show-profile-details="..." @show-tasks="..." />
    </div>
  </aside>

  <div class="app-main">
    <header class="topbar">
      <button class="sidebar-mobile-toggle" @click="isMobileOpen = !isMobileOpen">...</button>
      <h1 class="topbar-title">{{ currentPageTitle }}</h1>
    </header>

    <FilterBar v-if="routeNeedsFilters" />

    <main class="main-content">
      <router-view />
    </main>
  </div>
</div>
```

```css
.app-shell {
  display: flex;
  min-height: 100vh;
  background: var(--color-surface-muted);
}

.sidebar {
  width: var(--sidebar-width);
  flex-shrink: 0;
  display: flex;
  flex-direction: column;
  background: var(--color-surface);
  border-right: 1px solid var(--color-border);
  position: sticky;
  top: 0;
  height: 100vh;
  transition: width 0.2s ease;
}
.sidebar.collapsed { width: var(--sidebar-width-collapsed); }
.sidebar.collapsed .brand-text,
.sidebar.collapsed .sidebar-nav-label { display: none; }

.sidebar-brand {
  height: var(--topbar-height);
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: 0 var(--space-4);
  border-bottom: 1px solid var(--color-border);
}

.sidebar-nav {
  flex: 1;
  overflow-y: auto;
  padding: var(--space-4) var(--space-3);
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
}

.sidebar-nav-item {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: var(--space-2) var(--space-3);
  border-radius: var(--radius-md);
  color: var(--color-muted);
  font-weight: 500;
  font-size: var(--font-base);
  text-decoration: none;
  transition: background 0.15s ease, color 0.15s ease;
}
.sidebar-nav-item:hover { background: var(--color-surface-sunken); color: var(--color-ink); }
.sidebar-nav-item.active { background: var(--color-primary-50); color: var(--color-primary-600); }
.sidebar-nav-icon svg { width: 20px; height: 20px; display: block; }

.sidebar-footer {
  border-top: 1px solid var(--color-border);
  padding: var(--space-3);
  display: flex;
  flex-direction: column;
  gap: var(--space-2);
}

.app-main {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
}

.topbar {
  height: var(--topbar-height);
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: 0 var(--space-6);
  background: var(--color-surface);
  border-bottom: 1px solid var(--color-border);
  position: sticky;
  top: 0;
  z-index: 20;
}
.sidebar-mobile-toggle { display: none; }

.main-content {
  flex: 1;
  width: 100%;
  max-width: 1600px;
  margin: 0 auto;
  padding: var(--space-6) var(--space-8);
}

/* FilterBar relocation: it now lives as a sibling inside .app-main, directly
   under .topbar, and its sticky offset tracks the token instead of a magic number. */
.filters-bar {
  position: sticky;
  top: var(--topbar-height);   /* was: top: 70px (hardcoded) */
  z-index: 15;
}

/* Responsive collapse below ~1024px: sidebar becomes an overlay drawer */
@media (max-width: 1024px) {
  .sidebar {
    position: fixed;
    inset: 0 auto 0 0;
    z-index: 50;
    transform: translateX(-100%);
    transition: transform 0.2s ease;
  }
  .sidebar.open { transform: translateX(0); box-shadow: var(--shadow-lg); }
  .sidebar-mobile-toggle { display: inline-flex; }
}
```

**FilterBar decoupling:** the old `top: 70px` in `FilterBar.vue` must be removed and replaced with `top: var(--topbar-height)` (or `FilterBar` should simply not set its own `top` at all and instead rely on being a flow sibling of `.topbar` inside a `position: sticky` container that the shell controls). Also use this redesign pass to confirm with the user whether `FilterBar` should render unconditionally for every route (current behavior) or be gated per-route (e.g. `Reports.vue` may not need it) — don't silently change that behavior without flagging it.

## 3. Canonical sidebar nav list

Route order must follow `main.js` (the router's own order), not the old `App.vue` tab order — this fixes the Demand/Spending swap. Every label must go through `t()`, including "Reports," which is currently hardcoded.

| Order | Route | i18n key | Label (en) | Icon purpose |
|---|---|---|---|---|
| 1 | `/` | `nav.overview` | Overview | home |
| 2 | `/inventory` | `nav.inventory` | Inventory | package/box |
| 3 | `/orders` | `nav.orders` | Orders | clipboard list |
| 4 | `/demand` | `nav.demandForecast` | Demand Forecast | trending-up |
| 5 | `/spending` | `nav.finance` | Finance | wallet |
| 6 | `/reports` | `nav.reports` | Reports | bar chart |

`nav.reports` must be added to **every** locale file the i18n composable loads (on this repo: both `client/src/locales/en.js` and `client/src/locales/ja.js` — check `useI18n.js` for the authoritative list before assuming only these two).

Icons: flat-stroke 24x24 SVGs using `currentColor`, matching the app's existing "custom SVG, no icon font, no emoji" convention. Keep one `navItems` array with inline SVG strings rather than pulling in an icon library.

```js
const navItems = [
  {
    path: '/',
    labelKey: 'nav.overview',
    icon: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
      <path d="M3 10.5 12 3l9 7.5"/>
      <path d="M5 9.5V20a1 1 0 0 0 1 1h4v-6h4v6h4a1 1 0 0 0 1-1V9.5"/>
    </svg>`
  },
  {
    path: '/inventory',
    labelKey: 'nav.inventory',
    icon: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
      <path d="M21 8 12 3 3 8v8l9 5 9-5V8Z"/>
      <path d="m3 8 9 5 9-5M12 13v8"/>
    </svg>`
  },
  {
    path: '/orders',
    labelKey: 'nav.orders',
    icon: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
      <rect x="5" y="4" width="14" height="17" rx="2"/>
      <path d="M9 3h6v3H9z"/>
      <path d="M9 10h6M9 14h6M9 18h3"/>
    </svg>`
  },
  {
    path: '/demand',
    labelKey: 'nav.demandForecast',
    icon: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
      <path d="M3 17 9 11l4 4 8-8"/>
      <path d="M15 7h6v6"/>
    </svg>`
  },
  {
    path: '/spending',
    labelKey: 'nav.finance',
    icon: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
      <rect x="3" y="6" width="18" height="13" rx="2"/>
      <path d="M3 10h18"/>
      <circle cx="16.5" cy="14.5" r="1.25"/>
    </svg>`
  },
  {
    path: '/reports',
    labelKey: 'nav.reports',
    icon: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
      <path d="M4 20V10M10 20V4M16 20v-7M4 20h16"/>
    </svg>`
  }
]
```

## 4. Migration / cleanup checklist

Before handing work to `vue-expert`, include this checklist in the spec so the redesign *consolidates* styles instead of layering a third set of overrides on top of the existing App.vue global block + per-view scoped overrides:

- [ ] Audit every view's scoped `<style>` for selectors that re-declare global class names already defined in `App.vue` (`.page-header`, `.card-header`, `.clickable-row:hover`, etc.). For each one: either delete the view-level override if it matches the global rule, or fold the one genuine deviation into the global rule as a modifier class (`.page-header--compact`) instead of leaving a shadow copy.
- [ ] Replace every hardcoded hex color (`#0f172a`, `#64748b`, `#e2e8f0`, `#2563eb`, `#3b82f6`, status colors, etc.) across `App.vue` and all view/component `<style>` blocks with the matching `var(--color-*)` token. Do this as a mechanical find/replace guided by the token table above, not ad hoc new colors.
- [ ] Replace literal `border-radius: 6px/8px/10px` with `var(--radius-sm|md|lg)` per the 3-tier mapping (old 10px cards → `--radius-lg` (12px); old 6/8px buttons/inputs/badges → `--radius-sm`/`--radius-md`).
- [ ] Remove `Dashboard.vue`'s unused `.tasks-card` / `.task-*` rules and the stray `linear-gradient(135deg, #667eea, #764ba2)` — dead code with an off-palette purple gradient that doesn't match the slate/blue system. Confirm it's actually unused (no template references) before deleting, not just unfashionable.
- [ ] Remove `FilterBar.vue`'s hardcoded `top: 70px`; replace with the token-based sticky offset from Section 2.
- [ ] Fix the `main.js`/nav ordering mismatch and add the missing `nav.reports` i18n key to all locales.
- [ ] Flag (don't silently fix) the unrouted `Backlog.vue` view — ask the user whether it should get a nav entry/route or stay reachable only via its modal.

## 5. Execution workflow

Run these steps in order every time this skill is invoked, whether on this repo or an unfamiliar Vue 3 app:

1. **Discover the current shell, generically.** Find the root layout component (commonly `App.vue` or a `Layout`/`Shell` component), the router config, and wherever global/shared CSS actually lives (a global `<style>` block, a `styles/` directory, or scattered per-component). Grep for existing `:root`/`--` custom properties, repeated hex literals, and inconsistent `border-radius` values to build a "what exists today" map before proposing tokens — don't assume this repo's exact file names on a different codebase.
2. **Decide/confirm the design.** Produce the token `:root` block, the sidebar HTML/CSS sketch, and the canonical nav list for *this* app's routes/views, following Sections 1–4 as the template. If the app already has brand colors that conflict with a generic default (e.g. a non-blue primary), reconcile toward the app's existing colors, not this skill's example palette. Surface any judgment calls (e.g., "should FilterBar show on every route?") to the user instead of deciding silently.
3. **Write the handoff spec.** Assemble a concrete, copy-pasteable spec: the final `:root` token block, the shell HTML/CSS, the nav item list with icons, the FilterBar relocation diff, and the migration checklist items relevant to this app. This spec is the deliverable of this skill — it must be concrete enough that an agent with no other context could implement it.
4. **Delegate to `vue-expert` via the Task tool.** Pass the spec from step 3 as the task prompt. Do not edit any `.vue` file, and do not edit any CSS inside a `.vue` `<style>` block, directly — that is `vue-expert`'s job exclusively, per the project's mandatory subagent rule. If tokens need to live in a new standalone CSS file rather than inside `App.vue`, say so in the spec and let `vue-expert` create/wire it.
5. **Verify visually with Playwright MCP.** Once `vue-expert` reports the change is done, navigate to `http://localhost:3000` (start the dev server first if it isn't already running), take snapshots/screenshots at a desktop width and a narrow (~768px or less) width, click through every nav item to confirm routing/active-state/i18n all still work, and check console messages for errors. If something's off, send a follow-up spec back to `vue-expert` rather than fixing it inline yourself.
6. **Run `code-reviewer`.** After the visual check passes, invoke the `code-reviewer` subagent on the diff, per the project's "run code-reviewer after significant code changes" rule.
7. **Report back.** Summarize to the user what tokens/layout were adopted, which files changed, and list any open items that were flagged rather than silently resolved (unrouted views, ungated FilterBar, locale files not found, etc.).

## Scope boundary

This skill's orchestrator role is decide-and-delegate, not implement:

- It must never use `Write`/`Edit` on any `.vue` file, or on any CSS inside a `<style>` block, in `client/` (or any Vue app's component tree) — full stop.
- All actual code changes happen only inside a `vue-expert` Task-tool call, driven by the spec this skill produces.
- `vue-expert` is itself scoped to the app's client directory only (denied from `server/` on this repo) — this skill's spec should never ask it to touch backend code.
- Visual verification (Playwright) and review (`code-reviewer`) happen after delegation, never as a substitute for it.

## Key Reminders

- Reconcile colors into a scale, don't collapse: `#2563eb` → `--color-primary-600` (solid/active), `#3b82f6` → `--color-primary-500` (hover/focus) — both earn a place in the token set.
- Spacing and radius must come from the token scale (`--space-*`, `--radius-sm|md|lg`), never a new literal pixel value invented mid-redesign.
- Router order (`main.js`) is the source of truth for nav order, not whatever order a nav bar happened to list tabs in.
- Every nav label goes through `t()` — no hardcoded strings, no missing locale keys.
- Icons are inline custom SVG (`currentColor`, stroke-based), matching the app's existing chart convention — never an icon font, never emoji (root CLAUDE.md bans emoji in this UI entirely).
- `FilterBar`'s sticky offset must reference the topbar-height token, never a hardcoded pixel value tied to the old nav's height.
- Consolidate duplicated `.page-header`/`.card-header` styles into one definition during this pass — don't add a third overriding layer on top of the existing global-block + per-view-override mess.
- This skill never edits `.vue` files or component-scoped CSS directly — it writes the spec and delegates to `vue-expert` via the Task tool, then verifies with Playwright MCP against `localhost:3000` and finishes with `code-reviewer`.
- When something is ambiguous (route needs FilterBar or not, an unrouted view, a conflicting existing brand color), flag it to the user instead of deciding unilaterally.
