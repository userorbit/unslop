---
name: unslop-website
description: Design a new website or redesign a sloppy, generic or AI-generated one so it fits the brand. Interviews the user and agrees a brief before designing anything. Use for landing pages, marketing sites, pricing pages, blogs, docs and changelogs when asked to design, unslop, clean up, polish, restyle or redesign them. For dashboards, settings and other app screens, use unslop-admin.
---

# Unslop website

Generic websites come from designing before knowing anything about the brand. Interview first, agree a brief, choose a direction, then build.

**Do not write or change page code until the user has approved the brief.**

## 1. Look before asking

Do not ask for anything you can find yourself.

- **Redesign:** open the live site or run it locally. Look at it on desktop and phone. Read the code for fonts, colours, components, pages and copy.
- **New site:** read whatever exists: product, README, logo, docs, social profiles.
- Note what works, what looks generic and what you could not find. For a redesign, tell the user your main findings in a few lines before the first question.

## 2. Interview

Ask in short rounds of up to four related questions, using the question tool if there is one. Wait for the answers, then let them shape the next round. Where you found a likely answer, state it and ask for confirmation. Offer choices when they help, and always allow a free answer.

**Round 1: purpose**
- What should this site or page achieve, and what is the one action visitors should take?
- Who is it for, and what do they know or doubt when they arrive?
- What do you offer that alternatives do not?
- Which pages are in scope?

**Round 2: brand**
- Which logo, fonts and colours are fixed, and which can change?
- Which three words should describe the brand, and which should never describe it?
- Which two or three sites do you like, and what exactly do you like about each?
- Which styles or sites do you want to avoid?

**Round 3: content and proof**
- Can the copy be rewritten, or only the design?
- What real proof can be shown: customers, quotes, numbers, reviews?
- What real visuals exist: product screenshots, photos, video, illustration?
- For a redesign: what must stay, and what bothers you most today?

**Round 4: constraints, only what is still unknown**
- Framework, CMS or hosting limits
- URLs, search rankings, analytics or forms that must keep working
- Languages, light or dark mode, accessibility requirements
- Deadline

Rules:
- Follow up on vague answers. For "modern" or "clean", ask for an example or offer two contrasting ones.
- Skip questions already answered. Stop when more answers would not change the design.
- If the user says to just decide, write your assumptions into the brief and ask for one approval.
- If nobody can answer, deliver the brief with its assumptions and open questions, and stop there.
- Never invent customers, quotes, numbers or logos. Mark missing proof as missing.

## 3. Brief

Write it on one screen and ask for approval:

- Goal and primary action
- Audience and their main doubt
- Message in one sentence
- Pages and the job of each section
- Brand: character, fonts, colours, what is fixed
- Proof and visuals available, and what is missing
- What stays, what changes, what to avoid
- Constraints and assumptions

## 4. Direction

Once the brief is approved, build the hero and one content section in the proposed direction and show them rendered. If the brand is open, show two clearly different directions. Get a choice before building the rest.

Each direction needs one idea that comes from this product or audience. If a competitor could swap in their logo and it would still fit, it is too generic.

## 5. Clean up and build

**Cut**
- Every section has one job. Merge or remove sections that repeat a point.
- Remove small labels above headings that add nothing, filler intros and claims without proof.
- Replace grids of identical icon cards with a real example, product view or comparison.

**Copy**
- The hero says what it is, who it is for and what to do next.
- Specific beats clever. Use words customers use. Sentence case.
- One name for the primary action everywhere.

**Layout**
- One shared grid. Text, images and navigation line up to it.
- Vary section layout and height with the content. Do not repeat a centred heading above three cards.
- Left-align text over three lines. Keep paragraphs to about 65 characters a line.
- Start with the phone layout.

**Colour and surfaces**
- Take colour from the brand. Give each section one focal point.
- Remove effects used as filler: purple gradients, glows, glass cards, floating blobs, heavy shadows.
- Text contrast is at least 4.5:1, or 3:1 for large headings.

**Images and motion**
- Prefer real product views and photos to abstract decoration. Set dimensions so the page does not jump.
- Motion explains or guides. Do not fade in every section. Respect `prefers-reduced-motion`.

## Typeset

Larger and more readable than app UI. Sizes grow with the screen, and the brand sets the character.

| Role | Phone to desktop, default | Use |
| --- | --- | --- |
| `type-display` | 40 to 67px | Hero, once per page |
| `type-h1` | 34 to 54px | Page title without a hero |
| `type-h2` | 28 to 43px | Section heading |
| `type-h3` | 24 to 34px | Sub-section, feature title |
| `type-h4` | 20 to 22px | Card title |
| `type-lead` | 19 to 22px | Intro under a heading |
| `type-body` | 17 to 18px | Paragraphs |
| `type-small` | 15px | Captions, navigation, footer |

Start from the character agreed in the brief, then adjust by eye:

| Character | `--display-max` | `--heading-weight` | `--heading-tracking` | `--heading-leading` |
| --- | --- | --- | --- | --- |
| Calm: finance, health, docs | 3.5 | 500 | -0.015em | 1.12 |
| Default: most software | 4.2 | 600 | -0.025em | 1.05 |
| Expressive: launch, consumer, creative | 5.5 | 600 or 700 | -0.035em | 1 |
| Editorial: serif headings | 4.75 | 400 | -0.015em | 1.05 |

- For calm or expressive brands, scale `--h1-max` and `--h2-max` in the same direction.
- Use the brand's fonts. If it has none, propose a pairing in the brief and say why it fits. Two families at most.
- Body text stays between 17 and 20px. Character belongs in the headings.
- Product screens shown on the site keep the product's own type.
- Check headings at phone width and in the longest supported language.

If the site already has a type system, change its values to fit these roles instead of adding a second one. Otherwise put `site-type` on the page wrapper and override the variables there:

```css
/* Sizes are rem values without units. They scale between 360px and 1280px screens. */

.site-type {
  --font-heading: ui-sans-serif, system-ui, sans-serif;
  --font-body: ui-sans-serif, system-ui, sans-serif;
  --heading-weight: 600;
  --heading-tracking: -0.025em;
  --heading-leading: 1.05;

  --display-min: 2.5;
  --display-max: 4.2;
  --h1-min: 2.125;
  --h1-max: 3.375;
  --h2-min: 1.75;
  --h2-max: 2.6875;
  --h3-min: 1.5;
  --h3-max: 2.125;
  --h4-min: 1.25;
  --h4-max: 1.375;
  --lead-min: 1.1875;
  --lead-max: 1.375;
  --body-min: 1.0625;
  --body-max: 1.125;

  --fluid: clamp(0rem, (100vw - 22.5rem) / 57.5, 1rem);

  font-family: var(--font-body);
  font-size: calc(var(--body-min) * 1rem + (var(--body-max) - var(--body-min)) * var(--fluid));
  line-height: 1.6;
}

.site-type :is(.type-display, .type-h1, .type-h2, .type-h3, .type-h4) {
  font-family: var(--font-heading);
  font-weight: var(--heading-weight);
  letter-spacing: var(--heading-tracking);
  line-height: var(--heading-leading);
  text-wrap: balance;
}

.site-type .type-display {
  font-size: calc(var(--display-min) * 1rem + (var(--display-max) - var(--display-min)) * var(--fluid));
}

.site-type .type-h1 {
  font-size: calc(var(--h1-min) * 1rem + (var(--h1-max) - var(--h1-min)) * var(--fluid));
}

.site-type .type-h2 {
  font-size: calc(var(--h2-min) * 1rem + (var(--h2-max) - var(--h2-min)) * var(--fluid));
  line-height: calc(var(--heading-leading) + 0.05);
}

.site-type .type-h3 {
  font-size: calc(var(--h3-min) * 1rem + (var(--h3-max) - var(--h3-min)) * var(--fluid));
  line-height: calc(var(--heading-leading) + 0.1);
}

.site-type .type-h4 {
  font-size: calc(var(--h4-min) * 1rem + (var(--h4-max) - var(--h4-min)) * var(--fluid));
  letter-spacing: calc(var(--heading-tracking) / 2);
  line-height: calc(var(--heading-leading) + 0.2);
}

.site-type .type-lead {
  font-size: calc(var(--lead-min) * 1rem + (var(--lead-max) - var(--lead-min)) * var(--fluid));
  line-height: 1.5;
  text-wrap: pretty;
}

.site-type .type-body {
  max-width: 65ch;
  text-wrap: pretty;
}

.site-type .type-small {
  font-size: 0.9375rem;
  line-height: 1.5;
}
```

## Icons

Every UI icon comes from [Hugeicons](https://hugeicons.com/icons), in the free, MIT-licensed **Stroke Rounded** style. Do not add icons from another set, emoji or hand-drawn SVGs.

### Get the icons only when needed

1. If the work needs no icon, skip this section and install nothing.
2. Look for `@hugeicons/react` and `@hugeicons/core-free-icons` in the `package.json` of the app you are editing. For Vue, Svelte, Angular or React Native, look for that framework's Hugeicons package.
3. If they are there, use them.
4. If they are missing, install them in that app with the package manager its lockfile shows:

   ```sh
   npm install @hugeicons/react @hugeicons/core-free-icons
   ```

5. If the project has no package manager, do not create one. Run `npm pack @hugeicons/core-free-icons` in a temporary folder and copy only the SVG shapes you need.
6. Say in the report that you installed the packages.

```tsx
import { HugeiconsIcon } from "@hugeicons/react";
import { Search01Icon } from "@hugeicons/core-free-icons";

<HugeiconsIcon icon={Search01Icon} size={16} strokeWidth={1.5} aria-hidden="true" />
```

If the project has its own icon component, render Hugeicons through it.

### Use them well

- Sizes: 16 to 18 in navigation and buttons, 20 to 24 beside features. Stroke 1.5.
- Prefer a product image or a real example to a grid of icon cards.
- Icons inherit the text colour. An icon-only button needs an `aria-label` and a tooltip.
- One meaning per icon. Do not decorate headings or cards with icons.
- For AI, use `SparkleIcon`, the single four-point star. Do not use the multi-star versions, and do not put it on features that are not AI.
- Solid, duotone and other styles are paid. Use them only if the project already has a licence.
- Replace every icon in the area you clean up so it does not mix sets. Keep product logos, integration logos and icons chosen by customers.
- Check a name exists in the installed package before importing it. Do not guess.

| Meaning | Export |
| --- | --- |
| Menu open, close | `Menu01Icon`, `Cancel01Icon` |
| Forward, expand | `ArrowRight01Icon`, `ArrowDown01Icon` |
| Included in plan | `Tick02Icon` |
| Play, pause | `PlayIcon`, `PauseIcon` |
| External link, language | `LinkSquare02Icon`, `Globe02Icon` |
| Search, email | `Search01Icon`, `Mail01Icon` |
| Light, dark | `Sun03Icon`, `Moon02Icon` |
| AI | `SparkleIcon` |


## Done when

- The result matches the approved brief, point by point.
- You looked at every changed page rendered on phone and desktop. If you could not, say so.
- Links, forms, analytics, page titles and existing URLs still work.
- Hover, focus, menu-open and form error states are designed.
- All proof is real, and no placeholder text or images remain unmarked.

Report what changed, how it follows the brief, any package you installed, and what is still missing.
