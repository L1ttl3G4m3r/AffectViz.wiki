# Coding Standards (SvelteKit Reef Project)

These standards keep the codebase **clean, consistent, semantic, and easy to maintain**.

---

## 1. General Principles

### Keep code readable first
- Prefer clarity over cleverness.
- Write code like someone else will maintain it tomorrow (future you included).

### Avoid duplication
- If you repeat something **3+ times**, consider extracting:
  - a helper function
  - a constant
  - a component
  - a loop (`{#each}`)

### Predictable structure
Every file should follow a consistent order:
1. Imports
2. Constants / Config
3. Props (export let)
4. State
5. Derived values (`$:`)
6. Helpers / functions
7. Lifecycle (`onMount`, `onDestroy`)
8. Markup
9. Styles (only if truly local — otherwise use `app.css`)

---

## 2. Svelte / SvelteKit Component Standards

### Imports are grouped
```js
import { onMount } from 'svelte';
import { goto } from '$app/navigation';

import CoralOverlay from '$lib/components/CoralOverlay.svelte';
```

#### Order:
1. Svelte imports
2. SvelteKit imports
3. Local components
4. Local utils/config

## 3. Props and State

### Props at the top
```js
export let data;
export let open = false;
export let onClose = () => {};
```

### Default safe values
- Always protect against missing API fields using:
  - `?? 0`, `?? '-'`, `?? []`
  - optional chaining `?.`

Example:
```js
const totalSteps = movementData?.totalSteps ?? 0;
```

---

## 4. Derived values (`$:`)

### Derived values must be safe and readable
Good:
```js
$: tier = data?.growth != null ? scoreTier(data.growth * 100) : 'low';
```

Good (longer logic):
```js
$: if (data?.growth != null) {
  tier = scoreTier(data.growth * 100);
}
```

Avoid long nested ternaries if unreadable.

---

## 5. Naming Conventions

### Variables
- Using camelCase for JS variables:
  - `movementData`
  - `workoutsThisWeek`
  - `chartOpen`

### Constants
- Use **UPPER_SNAKE_CASE:**
  - `DAYS_PER_WEEK`
  - `DAILY_GOAL_MINUTES`
  - `NL_TIMEZONE`

### CSS Classes
- keep the existing naming pattern:
  - `dashboard-page`
  - `movement-overlay-title`
  - `fish-school workout`
- Don't rename classes unless you update all CSS + components.

---

## 6. Semantic HTML Rules

### Use semantic tags when possible
You can replace `<div>` with semantic elements without breaking CSS as long as classes stay the same.

Recommended tags:
- `main` → main page container
- `header` → page header
- `nav` → navigation containers
- `section` → grouped content blocks
- `article` → repeated content row/card
- `aside` → side panels (week selectors, extra info)
- `figure` → charts/visuals
- `hr` → dividers

Example:
```js
<main class="history-page">
  <header class="history-header">...</header>
</main>
```

Always keep the class:
```js
<header class="history-header">
```

---

## 7. Buttons & Clickable Elements

### Always add `type="button"`(important in forms)
```html
<button type="button" class="bubble-button">...</button>
```

### Always use `aria-label` when icon-only
```html
<button type="button" aria-label="Settings">...</button>
```

### Avoid click handlers on non-interactive elements
Prefer:
- `<button>`
- `<a>`

Not:
- `<div on:click=...>`

---

## 8. Overlays/Modals

### Overlay structure standard
- root wrapper
- backdrop button
- overlay panel
- content slot

Example:
```svelte
{#if open}
  <div class="coral-overlay-root">
    <button class="coral-overlay-backdrop" on:click={close}></button>
    <div class="coral-overlay-panel">
      <header class="overlay-header">
        <button class="back-button" on:click={close}>←</button>
      </header>
      <section class="overlay-content">
        <slot />
      </section>
    </div>
  </div>
{/if}
```

### Prevent scroll bleed
In overlay components:
- disable body scroll on mount
- restore on destroy

---

## 9. Charts/D3 Standards

### Lazy-load D3 only when needed
```js
if (!d3) d3 = await import('d3');
```

### Render chart only once
```js
if (chartEl.hasChildNodes()) return;
```

### DOM must exist before rendering
```js
await tick();
```

### Chart containers should be semantic
Use:
```html
<figure class="movement-chart" bind:this={chartEl}></figure>
```

---

## 10. API/Server Endpoint Standards

### Top section = config + constants
```js
const NL_TIMEZONE = 'Europe/Amsterdam';
const DAYS_PER_WEEK = 7;
```

### Use helper functions for repeated logic
Examples:
- `toNLDateKey()`
- `getMondayStartInNL()`
- `durationToMinutes()`

### Normalize API reponses
Always handle both formats:
```js
const list = Array.isArray(response) ? response : response?.items ?? [];
```

### Always catch + return JSON error
```js
catch (err) {
  console.error('[endpoint-name]', err);
  return json({ error: err?.message ?? 'Unknown error' }, { status: 500 });
}
```

---

## 11. CSS Standards (app.css)

### Use Design Tokens (CSS variables)
All repeated values go into `:root`:
- colors
- blur values
- shadows
- radius
- widths

Example:
```css
:root {
  --glass-blur: blur(20px);
  --radius-card: 18px;
}
```

### Comment section blocks
Use consistent seperators:
```css
/* ============================================================
   HISTORY PAGE
   ============================================================ */
```

### Keep animations reusable
- Common fish animation stays global
- Component styles should move to `app.css` unless truly local

---

## 12. Avoid Inline Styles (except CSS variables)

### Allowed:
```html
<div style="--offset-x: 10px;"></div>
```

### Avoid:
```html
<div style="margin-top: 20px;"></div>
```
Use classes instead whenever possible.

---

## 13. Accessibility Standards

### Always include:
- `aria-label` on icon-only buttons
- `role="dialog"` + `aria-model="true"` on overlays
- `aria-expanded` on toggles

Example:
```html
<button aria-expanded={chartOpen} aria-controls="sleep-chart">
```

---

## 14. Code Quality Checklist
Before committing:
- No duplicated big blocks → loops/components used
- No missing `type="button"`
- All classes still exist (CSS hooks remain intact)
- No local `<style>` if it belongs in `app.css`
- Comments explain why, not what

---

## 15. Recommended File Patterns

### Component folder structure
```swift
/src/lib/components
/src/lib/corals/movement
/src/lib/corals/sleep
/src/lib/corals/workout
/src/routes/api
```

### Naming pattern
- `MovementCoralDetail.svelte`
- `FishSchoolSteps.svelte`
- `OverallScoreOverlay.svelte`