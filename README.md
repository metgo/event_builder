# Samsana event pages

Two single-file HTML pages, no build step.

## `event-page/`
The redesigned event page for "ריטריט יום לשחרור סטרס" (Stress Release Day Retreat).

- Hebrew and English, with a language switch (add `#en` to the URL to open in English).
- The event data is embedded as JSON in `<script type="application/json">` blocks (`#data-full`, `#data-full-en`, plus sparse test variants). Sections hide themselves when their data is missing.
- Mobile-first, sticky Negev tourism header, floating share and navigation buttons.

## `back-office/`
The editor for creating event pages.

- Hebrew/English interface toggle.
- Five steps as tabs: event details, page sections (12 widget types, reorderable, repeatable), tickets (visible, hidden with a direct link, or "coming soon"), location and contact, review and publish.
- Live preview beside the editor.
- Saving and image upload use the Claude artifact runtime (`window.claude.use("db")` / `use("assets")`). Opened anywhere else, it runs in demo mode and keeps changes only until the page is reloaded. Connecting it to a real backend means replacing those two calls.

### Event data shape
One document per event in an `events` collection:

```
{ status, registration, basics: { title, subtitle, lang, type, partner, dateStart, dateEnd, timeStart, timeEnd, cover, level, audience },
  widgets: [{ id, type, data }],
  tickets: [{ id, name, desc, price, mode: "sale"|"soon", qty, soon, hidden, code, maxPerOrder, salesStart, salesEnd, soldOut }],
  contact: { venue, city, address, lat, lng, name, role, whatsapp, phone, email, socials: [{ network, url }] },
  createdAt, updatedAt }
```

Hidden-ticket links take the form `https://samsana.co.il/experiences/{id}/?t={code}`; the live site needs to support the `t` parameter for them to work.
