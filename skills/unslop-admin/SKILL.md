---
name: unslop-admin
description: Clean up AI-generated or sloppy admin and app UI so it looks designed and consistent. Use for dashboards, settings, editors, inboxes, tables, lists, forms and dialogs when asked to unslop, clean up, polish, declutter, restyle or redesign a screen or component, and as a final pass after generating app UI. For landing pages and marketing sites, use unslop-website.
---

# Unslop admin

Take a generated app screen and make it look like someone on the product team designed it. People work in these screens all day, so aim for quiet, dense and predictable. Most of the work is removing things, then making what remains consistent.

## Before editing

1. Read the product's tokens and shared components. They win over the defaults in this file.
2. Open one finished screen of the same kind and use it as the reference. If there is none, use the defaults here.
3. Look at the current screen rendered and list what is wrong.
4. Keep all functionality. If a control seems unnecessary but does something, move it to a menu or ask.

Fix in the order below. Copy and layout changes often make styling fixes unnecessary.

## 1. Cut

- Remove descriptions that repeat the label. Put detail that matters in a tooltip.
- Remove filler: welcome lines, page subtitles that sell the feature, emoji in titles and buttons.
- Remove repeated information: a title shown twice, the same status on every row, back and close together, one filter in several places.
- Remove internal details: raw enum values, full IDs, system events, model or cost notes. Shorten an ID to 8 characters where people need it.
- Remove empty structure: blank side navigation, metric cards with no data, integrations that are not connected.
- In dense lists, show status as an icon or dot with the word on hover and an accessible label.

## 2. Layout

- Use one page frame: compact header, tabs on the left, actions on the right, details in a side panel.
- Remove boxes inside boxes. Group with spacing and hairlines. Use a card only for a separate object.
- Give header, list, body and composer the same horizontal padding. Align row metadata to one right edge, and right-align numbers people compare.
- Match the density of the reference screen. Generated UI is usually oversized, but cramped is also wrong.
- Cap content width so text and forms do not stretch on large screens.
- Turn search, filter and display controls into icon buttons with tooltips.

### Progressive disclosure

Show what people need now and keep the rest one click away.

- Keep the main action and the controls people use on most visits in view. Put import, export, print, archive, bulk edits and other rare actions behind one three-dot menu.
- Exception: a rare-looking action stays in view when it is the core of the product or the next step on this screen, such as export in a reporting tool or import in an empty list.
- Use one overflow menu per area: one for the page, one per row. Label every item with its verb and object, keep destructive items last and never nest menus.
- Do the same in forms: show the required fields and keep advanced settings in a closed section. Open it when it holds an error or a changed value.
- Never hide a problem, a required step or the current state.

### Tables and lists

- Give people control of the table from the table. One display button opens grouping, sorting and visible columns. Do not spread these across the toolbar.
- Offer grouping only by fields people act on, such as status, owner or date, plus "None". Start with the most useful one.
- Let people filter or hide rows in place. When rows are hidden, say so in the table with a way back: "2 paid invoices hidden · Show".
- Show active filters as chips that can be removed. A filtered list with no results offers "Clear filters", not the first-use empty state.
- Remember each person's display choices if the product already stores preferences.
- Keep only the columns people scan for. Move the rest to the detail panel or make them optional.
- If grouping or filtering does not exist yet, add it only when the list is long enough to need it and the data is already there. Otherwise suggest it in the report. Short lists need neither.

## 3. Typeset

Sizes are fixed and small. Hierarchy comes from weight and colour first, size second.

| Token | Size / line | Weight | Use |
| --- | --- | --- | --- |
| `micro` | 11 / 16 | 450 | Counts, keyboard hints |
| `mini` | 12 / 16 | 450 or 500 | Metadata, section labels, timestamps |
| `small` | 13 / 20 | 450 or 500 | Default: rows, controls, navigation, buttons |
| `regular` | 15 / 24 | 450 | Long text: posts, articles, full-page messages |
| `large` | 18 / 28 | 600 | Title of a detail page |
| `title3` | 20 / 28 | 600 | Large section title |
| `title2` | 24 / 32 | 600 | Page title when the page needs one |
| `title1` | 36 / 40 | 600 | Rare: onboarding or one key number |

- If the project has these tokens, use them with its line heights. If it has another scale, map to the nearest token. Do not add a second scale.
- Use one neutral sans. Weight 450 needs a variable font; use 400 without one.
- Most screens need two or three sizes and three text colours: primary, secondary, tertiary.
- Compact page headers use `small` at 500.
- The same role uses the same style on every screen. No arbitrary font sizes.
- Tabular numbers for counts, tables, dates and metrics.
- No uppercase or letter-spaced labels. No weight above 600.

## 4. Copy

- Sentence case. Short labels.
- Buttons use a specific verb: "Publish", not "Set live".
- One name per concept across navigation, page title, status and buttons.

## 5. Colour and surfaces

- Neutral first. Keep the accent for the few jobs the product gives it, such as links and focus rings.
- Selected rows and options use a neutral fill, not an accent tint or a heavy outline.
- Shadows belong on things that float: menus, popovers, dialogs. Remove decorative gradients, glows and glass effects.
- Red and amber mean a real problem. Do not use them for hints or advanced options.

## 6. Components

- Replace one-off controls with shared components. Never use a native `<select>`.
- Buttons in the same row share height, padding and radius. One primary action per view.
- Use the button's own icon slot, and only when the icon adds meaning.
- For nested corners, inner radius = outer radius minus the padding between them. Look for clipped borders and stray edge lines.
- Defaults when the product has none: controls 32px high, rows 28 to 36px, radius 8 for controls, 12 for menus, 16 for dialogs, spacing in steps of 4.

## 7. Polish

Removing things gets a screen to calm. These get it to finished. Do them last, and only where the data already exists.

- **Show the trend.** When a key number changes over time and the product has the history, put one quiet line chart under it: one accent line, a dashed line for the previous period, three hairline gridlines, exact values on hover. Never invent data to fill a chart.
- **Group what belongs together.** Split a long list by the state people act on, most urgent first. Give each group a header row with a status glyph, name, count and, for money or usage, a total. Then remove the status from every row.
- **Sweat the small stuff.** Hairline rings on buttons and menus instead of heavy borders, customer logos instead of coloured initials when they exist, IDs in muted tabular numbers next to the name, chart and row edges on the same line.
- **Make it fast.** Put the most likely action on row hover, show shortcuts next to the actions they trigger, and add common actions to the command menu if the product has one. Confirm with a short toast and update the screen in place.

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

- Sizes: 14 in dense rows, 16 in buttons, navigation and menus, 20 in empty states. Stroke 1.5.
- Show selection with colour and the neutral fill, not a filled icon.
- Icons inherit the text colour. An icon-only button needs an `aria-label` and a tooltip.
- One meaning per icon. Do not decorate headings or cards with icons.
- For AI, use `SparkleIcon`, the single four-point star. Do not use the multi-star versions, and do not put it on features that are not AI.
- Solid, duotone and other styles are paid. Use them only if the project already has a licence.
- Replace every icon in the area you clean up so it does not mix sets. Keep product logos, integration logos and icons chosen by customers.
- Check a name exists in the installed package before importing it. Do not guess.

| Meaning | Export |
| --- | --- |
| Search, add, close, check | `Search01Icon`, `Add01Icon`, `Cancel01Icon`, `Tick02Icon` |
| More, settings | `MoreHorizontalIcon`, `Settings01Icon` |
| Chevrons | `ArrowDown01Icon`, `ArrowUp01Icon`, `ArrowLeft01Icon`, `ArrowRight01Icon` |
| Filter, display options | `FilterHorizontalIcon`, `SlidersHorizontalIcon` |
| Edit, copy, delete, drag | `PencilEdit02Icon`, `Copy01Icon`, `Delete02Icon`, `DragDropVerticalIcon` |
| Link, open elsewhere | `Link01Icon`, `LinkSquare02Icon` |
| Date, time | `Calendar03Icon`, `Clock01Icon` |
| Person, people | `UserIcon`, `UserMultipleIcon` |
| Notifications, inbox, email | `Notification03Icon`, `InboxIcon`, `Mail01Icon` |
| Chat, comment, send, attach | `BubbleChatIcon`, `Comment01Icon`, `SentIcon`, `Attachment01Icon` |
| Info, warning, success | `InformationCircleIcon`, `Alert02Icon`, `CheckmarkCircle02Icon` |
| Show, hide | `ViewIcon`, `ViewOffIcon` |
| Light, dark | `Sun03Icon`, `Moon02Icon` |
| AI | `SparkleIcon` |


Shared navigation and shared components affect the whole product. List their icons in the report instead of changing them during a single-screen cleanup.

## States and finish

- Check hover, focus, selected, disabled, loading, empty and error.
- An empty state shows faded ghost rows of the real layout, a title, one line on what will appear and one main action. Reuse the product's own empty state component if it has one.
- Loading uses placeholders in the shape of the real content, with one shared shimmer moving across all of them, so nothing jumps when data arrives. Hold the shimmer still under reduced motion.
- An error says what failed, whether anything was lost and what to do next, with one retry action. Keep the rest of the screen usable.
- Cut long names with an ellipsis and show the full name on hover. Never let them push numbers or actions out of place.
- Check light and dark separately where the product supports both.
- Motion is short and functional. No bouncing or decorative loops.
- Try real content: long titles, missing avatars, zero counts, HTML in previews, a narrow screen.

## Done when

- The changed screen has been looked at rendered, not just type-checked. If you could not render it, say so.
- It sits next to the reference screen without looking like a different product.
- No native selects, arbitrary font sizes or icons from other sets remain in the area you changed.
- Nothing people could do before is missing. Everything moved into a menu can still be found there and reached by keyboard.

Report what you removed, what you changed, any package you installed, and anything left for a decision.
