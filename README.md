# Frontend Mentor - Time tracking dashboard solution

![Svelte](https://img.shields.io/badge/Svelte-%23FF3E00.svg?style=for-the-badge&logo=svelte&logoColor=white)
![SvelteKit](https://img.shields.io/badge/SvelteKit-%23FF3E00.svg?style=for-the-badge&logo=svelte&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-%2306B6D4.svg?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-%23646CFF.svg?style=for-the-badge&logo=vite&logoColor=white)
![ESLint](https://img.shields.io/badge/ESLint-%234B3263.svg?style=for-the-badge&logo=eslint&logoColor=white)
![Frontend Mentor](https://img.shields.io/badge/Frontend_Mentor-%233F54A3.svg?style=for-the-badge&logo=frontendmentor&logoColor=white)

This is a solution to the [Time tracking dashboard challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/time-tracking-dashboard-UIQ7167Jw). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshots](#screenshots)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size
- See hover states for all interactive elements on the page
- Switch between viewing Daily, Weekly, and Monthly stats

Expected behaviour:

- Previous-period text changes with the active timeframe: "Yesterday", "Last Week", or "Last Month"

### Screenshots

| Device  | Viewport | Screenshot                                       |
| ------- | -------- | ------------------------------------------------ |
| Mobile  | 375px    | ![Mobile screenshot](./screenshots/mobile.png)   |
| Tablet  | 768px    | ![Tablet screenshot](./screenshots/tablet.png)   |
| Desktop | 1440px   | ![Desktop screenshot](./screenshots/desktop.png) |

### Links

- Solution URL: [GitHub repository](https://github.com/Yahyaball/time-tracking-dashboard)
- Live Site URL: [Add live site URL here](https://your-live-site-url.com)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties via Tailwind CSS 4 `@theme`
- Flexbox and CSS Grid
- Mobile-first workflow
- [Svelte 5](https://svelte.dev/) - runes (`$state`, `$props`)
- [SvelteKit 3](https://kit.svelte.dev/) - app framework
- [TypeScript](https://www.typescriptlang.org/) - type safety
- [Vite 8](https://vite.dev/) - build tool
- [Tailwind CSS 4](https://tailwindcss.com/) - styling
- [@poppanator/sveltekit-svg](https://github.com/poppa/sveltekit-svg) - SVGs as components or URLs
- [ESLint](https://eslint.org/) - linting (`typescript-eslint`, `eslint-plugin-svelte`)

### What I learned

#### 1. `@poppanator/sveltekit-svg` default import is a component, not a URL

The plugin's default type is `component`, so `import Icon from "./icon.svg"` gives you a Svelte component — useless inside `background-image: url(...)`. For CSS backgrounds you need the query suffix:

```js
import iconUrl from "./icon.svg?url";
```

Meanwhile, `icon-ellipsis.svg?component` stays a component so it can inherit `currentColor` and take a `class`. Same file, two import styles, different jobs.

#### 2. Data-URL backgrounds break when quotes collide

`?url` in dev can yield a `data:image/svg+xml,...` string that itself contains `'` characters (unencoded SVG attributes). Wrapping it as `url('{icon}')` ends the CSS string at the first inner quote → mangled URL → 404. Double quotes on the outside fix it:

```svelte
style:background-image={`url("${icon}")`}
```

#### 3. TalkBack reads "hrs" letter-by-letter

Screen readers spell out ambiguous abbreviations: "23 h-r-s" instead of "23 hours". Keep the visual `hrs`, give assistive tech the full word:

```svelte
<span class="sr-only">{current} {current === 1 ? "hour" : "hours"}</span>
<span aria-hidden="true">{current}{current === 1 ? "hr" : "hrs"}</span>
```

`sr-only` is Tailwind's visually-hidden utility; `aria-hidden` hides the decorative copy from the accessibility tree so nothing is announced twice.

#### 4. `aria-live` announces timeframe switches

When Daily/Weekly/Monthly updates the numbers, TalkBack users get no feedback unless something is a live region. `aria-live="polite"` on the stats `<p>` (not the whole card) announces the new values without stealing focus or re-reading the card title.

#### 5. Type exports from `.svelte` files don't resolve in ESLint

`export type Timeframe` from `UserCard.svelte` imported into `+page.svelte` typed as `any` under `typescript-eslint`'s program — even though `svelte-check` was happy. The cascade: `any` → unsafe assignments, unresolvable computed keys, unsafe returns. Fix: shared types live in a plain `.ts` file (`src/lib/types.ts`); components import from there.

```ts
// src/lib/types.ts
export type Timeframe = "daily" | "weekly" | "monthly";
```

#### 6. Bracket notation keys straight off the timeframe string

Once `timeframe` is a proper union type, `item.timeframes[timeframe]` picks the right slice with no branching — the `switch` only needs to map the previous-period label:

```ts
const { current, previous } = item.timeframes[timeframe];
// switch (timeframe) only sets label: "Yesterday" | "Last Week" | "Last Month"
```

### Continued development

- **Contrast pass on `purple-500` / `navy-200` labels** — calculated 3.84:1 and 3.46:1 (below AA 4.5:1); kept original palette for design fidelity, worth revisiting
- **`prefers-reduced-motion`** — only color transitions today; add the media query if motion grows
- **Automated a11y tests** — `vitest-axe` in CI so heading/ARIA regressions get caught without a manual TalkBack pass
- **Adapter swap** — `adapter-auto` for local; pin `adapter-vercel` / `adapter-netlify` / `adapter-static` for the deploy target

### Useful resources

- [@poppanator/sveltekit-svg README](https://github.com/poppa/sveltekit-svg) - `?url` vs `?component` vs `?dataurl`.
- [MDN: `background-image`](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) - `url()`, data URLs, quoting rules.
- [WCAG 1.4.3 Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) - Why 4.5:1 applies to 18px text.
- [Tailwind CSS: `sr-only`](https://tailwindcss.com/docs/visually-hidden) - Visually hidden but still announced.
- [MDN: `aria-live`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-live) - `polite` vs `assertive` for dynamic content.
- [typescript-eslint: `no-unsafe-assignment`](https://typescript-eslint.io/rules/no-unsafe-assignment) - What "error typed value" means and why `any` cascades.
- [Svelte docs: style directives](https://svelte.dev/docs/svelte/style) - `style:background-image` vs inline `style`.

### AI Collaboration

**Tool:** [opencode](https://opencode.ai) (MiMo-V2.6-Flash Free) as a paired mentor.

**How I used it:**

- **Concept coaching** — why the SVG import wasn't a string, how CSS `url()` quoting works, when Flexbox vs Grid applies, what TalkBack actually announces.
- **Debugging loops** — background 404 → logged the import → component not URL → `?url`; still 404 → inspected the style attribute → quote collision; "23 h-r-s" → `sr-only` + `aria-hidden` split.
- **Audits** — full pass for bugs, accessibility, and responsive design before deploy (dead button scope call, contrast math, landmark/heading structure).
- **Verification** — every change checkpointed with `npm run check`, `npm run lint`.

**What worked:**

- **One instruction → one checkpoint.** Each fix landed with a clean `check`/`lint` before the next.
- **Hypothesis, then reproduce.** "What does `console.log(Icon)` show?" beat guessing at the plugin docs.
- **Learner does the typing.** Hints first ("what does the README say the default type is?"), code written by me — the TalkBack pattern and `getStats` switch are mine now.

**What didn’t:**

- Asking for a full solution up front — the quote-collision bug took a few rounds, but each round taught a durable CSS rule.
- Skipping the Elements panel — the mangled `style` attribute was the proof; without it we'd still be guessing.

**Rule of thumb I'd keep:** treat AI output as a _hypothesis_. `svelte-check`, `eslint`, a production build, and a real screen reader are the judges.

## Author

- Frontend Mentor - [@Yahyaball](https://www.frontendmentor.io/profile/Yahyaball)
