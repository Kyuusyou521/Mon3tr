# Kaisla Bakery - website (DIG001T1AE)

A four-page bilingual site (English + 中文) built for our group project from
**Web Site Plan - Kaisla Bakery (v3)**. Pure HTML5 and CSS3: no JavaScript,
no framework, no external fonts or libraries.

Every file sits in the repository root and the names are lowercase ASCII.

## Files

| File | What it is |
| --- | --- |
| `index.html` | home page |
| `purchase.html` | today's bake, price and allergen table, pre-order form |
| `workshop.html` | course dates, prices, booking form, gift cards, FAQ |
| `about.html` | story, timeline, team, opening hours, directions, FAQ, privacy |
| `zh-index.html` | 中文首页 |
| `zh-purchase.html` | 中文购买页 |
| `zh-workshop.html` | 中文烘焙课页 |
| `zh-about.html` | 中文关于我们页 |
| `style.css` | one stylesheet shared by the eight pages |
| `hero.jpg` `workshop.jpg` `shop.jpg` `rye.jpg` `round.jpg` `pulla.jpg` | the six photographs, 347 kB together |

## Publishing

1. Upload every file to the **root** of the repository.
2. Keep `index.html` as the start page.
3. Settings -> Pages -> Branch `main`, folder `/ (root)`.
4. The site is served at `https://kyuusyou521.github.io`.
5. The language switch is a normal link: `zh-index.html` and back to `index.html`.

## How the site differs from the plan

| Plan (v3) | What we built | Why |
| --- | --- | |
| Six pages: Home, Today's bake, Pre-order, Workshop, Booking, About + Contact | Four pages: Home, Purchase, Workshop, About us | Today's bake and Pre-order did the same job on two pages, and so did Booking and Workshop. Merging them keeps the site one click deep. |
| Three languages: Finnish, English, Chinese | English + Chinese | Two translations can be kept correct by a three-person group. |
| A working basket and booking system | Two forms with labels, required fields and browser checks; a short note on each page says the form is a prototype | A basket and a booking system need a server, which is outside HTML and CSS. |
| A live map | Written directions: metro, tram, bus, car, parking | A map needs a third-party script. |
| A separate contact page | Contact details in the footer of every page, plus "Visit us" on About | One address and one phone number, reachable from anywhere. |
| A `zh/` subfolder | Flat names `zh-index.html`, ... | Subfolders are unreliable when uploading; flat names upload in one step. |

Colours: `#5C4030` `#F3E9DA` `#FFFCF7` `#2A2521`, plus `#A44E2D` for prices,
which is darker than the plan's `#C1613F` so the price keeps enough contrast on
the cream background. Body text is 17 px. Each sub-page has a breadcrumb above
the title, and the footer repeats the menu and the language link.

## How the grading points are covered

| Point | Where |
| --- | --- |
| Structure and semantic elements | `header` + `nav` + `main` + `footer` on all eight pages; one `h1`, `h2` for sections, `h3` for the FAQ questions |
| Coherent experience | Same header, footer, menu order, `.page` box and heading sizes on every page |
| Navigation | Three menu items, the site name links home, a breadcrumb on each sub-page, the menu repeated in the footer, a language link on each page |
| Media, 300-400 kB | Six JPEGs, 347 kB together, none wider than 1152 px |
| Responsive | `max-width` on images, `width: 100%` on tables, one `@media (max-width: 700px)` that stacks the menu and shrinks headings and tables |
| Accessibility | `alt` on every image, `lang` on every page, `label for` on every form field, WCAG AA contrast, no text inside images |
| Separate stylesheet | One `style.css`, linked from all eight pages |
| `<li>`, `<table>`, CSS button | Lists in the menu, product list and footer; tables on Purchase, Workshop and About; `.btn` with a hover colour |
| Clear code, telling names | Indented blocks, one rule per selector, names such as `.price`, `.meta`, `.crumb`, `.note` |

## Not used, on purpose

No CSS variables, no flexbox, no grid, no transitions, no sticky or fixed
positioning, no pseudo-elements, no JavaScript, no external fonts or icons.
The layout is a single column that stacks on a phone.

## Checks before submission

1. All eight pages open from the file system.
2. Every internal `href` and every `src` resolves.
3. Every image has `alt`, every form field has a `label for`.
4. Checked at 1280 px, 900 px and 500 px with no horizontal scrolling.
5. No unclosed tag and no duplicate `id`.

## Presentation, four parts

1. **Aino** - home page and the story: the problem, the audience, the two-language choice.
2. **Mikko** - Purchase: the list, the table, the allergen list, and why the form stops where it stops.
3. **Sofia** - Workshop and About: dates, seats, booking, hours, directions, FAQ.
4. **Together** - what changed against the plan and what we would build next.
