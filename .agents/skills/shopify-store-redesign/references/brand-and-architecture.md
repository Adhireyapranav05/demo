# Brand, Store & Architecture Reference

## Store & Repository Identifiers
- **Storefront URL:** `https://g3nt8n-u8.myshopify.com`
- **Live Theme:** `thebookmarkandco` (`#167562903792`, Dawn `16.2.0`)
- **GitHub Backup Repo:** `https://github.com/Adhireyapranav05/demo.git` (branch `main`, authenticated as `Adhireyapranav05`)
- **Ignored Tooling/Media in `.gitignore`:** `impeccable-main/`, `.impeccable/`, `.gemini/`, `New Products/`

## Pinned Brand Palette (`DESIGN.md`)
| Token | Hex | Primary Use |
| --- | --- | --- |
| Signature Yellow | `#FED801` | Active nav bar, cart badge, left promo mat, category accent, primary submit, `SALE` badge (always with `#242424` ink) |
| Pure White | `#FFFFFF` | Primary page canvas, header, hero card, footer card, product card mats |
| Soft Black | `#242424` | Primary ink, `1px` hairline borders/dividers, focus rings (`2px`, `2px` offset), caret color, `SOLD OUT` badge |
| Paper Grey | `#F5F5F2` | Subtle ground for category/collection mats, inputs/selects, nav hover wash |
| Mist Grey | `#E8E8E5` | `24px` graph-paper footer grid lines, subtle card borders and dividers |
| Natural Paper | `#DCCFC1` | Warm uncoated paper mat (center category frame) |
| Dusty Sakura | `#E9D6D2` | Supporting editorial mat (right promo tile) |
| Ink Muted | `#52504B` | Secondary body copy, prices, and footer links on `#FFFFFF` |

**Non-negotiable rules:**
- Never use `#FED801` text on `#FFFFFF`. Pair `#FED801` fills strictly with `#242424` text.
- Keep `0px` sharp corners across cards, buttons, inputs, and badges.
- Never place kickers or eyebrows above headings (`craft-floor.md` ban).

## Typography
- **Display / Headings:** `Special Elite` (self-hosted `assets/special-elite-400-latin*.woff2` via `snippets/tbc-fonts.liquid`)
- **Body / UI / Prices:** `Karla` (self-hosted variable `400 700` `assets/karla-latin*.woff2`, `font-variant-numeric: tabular-nums` on prices/counts)

## Key Theme Files
- **Global Shell:** `layout/theme.liquid`, `snippets/tbc-fonts.liquid`, `assets/tbc-editorial.css`, `sections/header.liquid`, `sections/header-group.json`, `sections/editorial-footer.liquid`, `sections/footer-group.json`, `config/settings_data.json`
- **Homepage:** `templates/index.json`, `sections/editorial-hero.liquid`, `sections/editorial-promo-split.liquid`, `sections/editorial-category-trio.liquid`, `snippets/editorial-card-media.liquid`
- **Shop / Collections:** `templates/collection.json`, `templates/list-collections.json`, `snippets/card-collection.liquid`
- **Upcoming:** `templates/product.json` (reference: `refrence/product page.jpg`) and `New Products/SHOPIFY PRODUCT UPLOAD SHEET.xlsx`
