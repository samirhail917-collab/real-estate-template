# 🏡 Real Estate Template

A free, responsive single-file website template for estate agencies, letting agents and property portals. No build tools, no dependencies — open `index.html` and it works.

**Live demo:** https://samirhail917-collab.github.io/real-estate-template/

## ✨ Features

- Hero search that filters listings live by keyword and property type, with an empty-state message
- Six property cards with price, beds/baths/area and status tags (For sale / To rent / New)
- Agent profiles with specialisms
- Working mortgage calculator (price, deposit, rate, term → estimated monthly repayment)
- Book-a-viewing form with validation and a confirmation message
- Mobile menu and a layout that adapts from phone to desktop

## 🚀 Quick start

1. Download or clone this repository.
2. Open `index.html` in any modern browser.
3. Search for `Haven Homes` to rename the agency, then replace the listing cards with your properties.

Publish it free with **Settings → Pages → Deploy from a branch → `main` / root** in your fork, or use any static host.

## 🎨 Customising

- **Listings:** copy a card, set `data-type` (`house`, `apartment`, `villa`) and put searchable words in `data-search` so the hero search finds it. Replace the emoji thumbnail with a photo using an `<img>` tag.
- **Colours:** the palette is in the `<style>` block — start with `#0e7a5f`.
- **Calculator:** the estimate uses the standard amortisation formula and is labelled as an illustration, not financial advice — keep that wording.
- **Viewings:** the form is a front-end demo; connect it to your CRM or inbox to receive requests.

## 📄 Licence

MIT — free for personal and commercial use. See [LICENSE](LICENSE).
