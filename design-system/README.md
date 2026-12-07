# Penny

Spend a little less each month. Penny records what you spend in a few taps, sets a target a bit lower than last month, and shows every day whether you are on track. It runs as a web app you add to the Home Screen.

## Principles

1. **Less and less.** Every screen answers one question. Am I spending less than before? The change line, the target and the streak all serve that.
2. **Three taps or less.** Amount, category, save. No names, no shops, no forms. A note is optional.
3. **Quiet and minimal.** One warm background on every screen, a small grey line and a big light number or title at the top, lists on thin lines, no hero and no shadows. The same direction as SaySay, Manna, Leave and Hum.
4. **Gold for one thing.** `primary` fills only the main action on a screen and this month's bar. Gold text is always `gold-text`.
5. **Less is gold, more is coral.** Saving shows in `gold-text`, spending more in `coral-text`, always with the words less or more.

## Content

- Plain words, sentence case, short. No colons, semicolons or dashes in UI text.
- Euro only. Totals round to whole euros, the amount in Add shows cents.
- An entry's title is its category. A note shows under it only when one was added.
- Changes read as €96 less or €22 more. No change reads Same.
- English only for now.

## Fair compare

- A Penny month runs from the start day in Settings to the day before it, the 24th to the 23rd by default, like a pay cycle. It is named after the calendar month that holds most of its days, so 24 Nov to 23 Dec is December. Month shows the dates, like 24 Nov to 23 Dec.
- Month compares with the same days of last month. On the 18th it compares 1 to 18 November with 1 to 18 October, and reads €96 less than this time in October.
- A month still running is marked So far in charts and never counted as a full month.

## Target

- Each month's target is last month's total minus 5%. People can change the percentage in Settings.
- Month shows the target as one thin `gold-line` bar on `track` under the change line, with €141 left for 12 days on the left and Target €1,425 on the right.
- Over target, the bar and the left amount turn `coral-text` and read €40 over.
- A month that ends under target adds one to the streak, and the next target is set from it.

## Color

| Role | Tokens | Use |
| --- | --- | --- |
| Ground | `bg`, `surface`, `line`, `chip` | Every screen, Settings cards, dividers, pills and round buttons |
| Text | `ink`, `muted`, `quiet` | Amounts and names, labels, unused arrows |
| Action | `primary`, `soft` | The one main button, this month's bar, the selected pill |
| Progress | `gold-line`, `line` | Target bar, category bars, chart bars |
| Saving | `gold-text` | Less than before, streaks, links |
| More | `coral-text`, `coral-soft` | More than before, over target, delete |

Rules
- `primary` is a fill. Text on it is `ink`, never white.
- No colour per category. The name is enough.
- Text passes 4.5 to 1 wherever it sits. The token notes list each pair.

## Categories

- Eight to start. Groceries, Eating out, Home, Transport, Shopping, Fun, Health, Other.
- Settings has Categories, where people rename, add, reorder and hide them. Up to 12 show at once, so Add stays a 4 by 3 grid on one screen.
- Each category has a fixed id, so a rename keeps all past spending.
- Hide takes a category out of Add but keeps its past spending in Month and Compare. Delete only shows for a category with no spending.
- Drag the grip to reorder. The order is the order of the pills in Add.

## Typography

One typeface, Outfit, from Google Fonts. Weights 300, 400, 500 and 600.

| Style | Size | Weight | For |
| --- | --- | --- | --- |
| `amount-entry` | 72 | Light | The amount in Add |
| `amount` | 56 | Light | Spent this month |
| `figure` | 56 | Light | The saving on Compare |
| `title` | 40 | Light | Screen titles on Settings |
| `section` | 20 | Semibold | Section headings like Where it went |
| `button` | 17 | Medium | Buttons |
| `label` | 17 | Regular | The line under a big number on Compare |
| `body` | 17 | Regular | Names and amounts in lists |
| `small` | 15 | Regular | Change line, dates, Today |
| `caption` | 13 | Regular | The top line of a screen, target line, chart labels |

Rules
- Big numbers are light, never bold. Weight 500 marks a change, a streak or a button. 600 is only for section headings and the selected tab.
- All amounts use tabular numbers.

## Layout

- 22 side margin on every screen.
- Each screen starts with a small `muted` line, then the big number or title.
- Lists sit straight on `bg` under a section heading, rows split by 1px `line` hairlines.
- Only Settings uses cards, white with a 1px `line` border and `radius-card`.
- The main button sits full width 12 above the tab bar.

## Navigation

- Three tabs, Month, Compare and Settings, in a flat full width bar on `bg` along the bottom. The selected tab is `gold-text` and semibold, with no fill.
- Add spending on Month opens Add.

## Screens

- **Month.** The dates with arrows, the total, the change line, the target bar, then Where it went with the top four categories, thin bars and a more link.
- **Add.** Close and Today at the top, the amount, Add a note, category pills on `chip` in a 4 column grid, the number pad, Save. The selected pill gets `soft` with a 1.5 `gold-line` ring.
- **Compare.** Last six months on top, the saving against the first month as the big number, the streak, bars for the six months straight on the background with this month in `primary` marked So far, then Since November with the four biggest changes.

## Iconography

- Line icons, round caps and joins, 24 grid, 1.6 line, 1.8 for small arrows.
- The mark is two bars in white on bright gold, a short faded one for last month and a tall one for this month. It is the compare Penny is built around.

## Accessibility

- WCAG 2.2 AA. Targets are at least 44.
- Every icon button has a label. Bars and charts have a text label with every value.
- Motion stops when reduced motion is on.
