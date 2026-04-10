# Ready

**An offline-first disaster preparedness companion for everyone.**

Ready helps households make a real emergency plan, stock the right supplies, and keep critical information at hand — all without sending your data anywhere. It works on your phone, your laptop, your tablet. Once loaded, it works without internet, forever.

It is free. There are no accounts, no ads, no analytics, no tracking. The code is public domain (CC0). You can use it, fork it, translate it, host it, print it, and give it away.

---

## Why

Most disasters give little or no warning. Households that have practiced a plan and stocked basic supplies recover faster, experience less trauma, and are better positioned to help the people around them. Preparedness is not paranoia. It is self-respect, and respect for your neighbors.

The information that makes people prepared is already free — FEMA, the Red Cross, and the CDC publish excellent guidance. But it's scattered across hundreds of pages, most of it online, most of it not tailored to a specific household, and almost none of it available when the power is out. Ready is a small, opinionated tool that puts the essentials in one place, makes them personal, and keeps them working offline.

---

## What it does

- **Readiness score.** A single number from 0 to 100 showing how prepared you actually are, based on 15 weighted milestones. It updates live as you check things off.
- **Household profile.** Add everyone who lives with you — people, pets, ages, medications, allergies, notes. Everything else adapts to this.
- **Supplies.** A personalized checklist of what to stock at home (water, food, first aid, radio, flashlights, tools, documents). Dynamic calculations: how much water for your household, for how many days, how many calories.
- **Communication plan.** Out-of-area contact, local meeting spot, regional meeting spot. Prints as wallet cards, one per family member, with medical info, contact numbers, and meeting points. Phones die; paper does not.
- **Document vault.** An encrypted local notes vault for insurance numbers, passport numbers, policy info. Uses AES-GCM (256-bit) with PBKDF2 (600,000 iterations) via the browser's Web Crypto API. Your password never leaves the device. There is no backdoor — write it down somewhere physical.
- **Go-bag.** A 72-hour grab-and-go backpack checklist, plus a separate car kit list.
- **Scenario guides.** Before / during / after guidance for 11 hazards: earthquake, wildfire, flood, hurricane, tornado, winter storm, power outage, pandemic, extreme heat, chemical release, active threat. Select the ones relevant to where you live and they surface first.
- **First aid quick reference.** 13 emergency protocols (severe bleeding and tourniquets, CPR, choking, burns, shock, heart attack, stroke, anaphylaxis, hypothermia, heat illness, poisoning, seizures, sprains and fractures) from the 2024 AHA and Red Cross guidelines. Summaries only — take a real class.
- **Printable Family Emergency Plan.** One click assembles a complete printable document: household roster, plan, wallet cards, hazard-specific instructions, first aid protocols, and emergency numbers.

---

## How to use it

### Run it locally (any computer)

You just need a web server. Any of these work:

```bash
# Python (comes with macOS and most Linux)
python3 -m http.server 8765

# Node
npx serve

# PHP
php -S localhost:8765
```

Then open `http://localhost:8765` in your browser.

You can also just double-click `index.html`, but some features (service worker for full offline, PWA install) require serving it over HTTP.

### Install it to your phone or computer

Ready is a Progressive Web App. Once you've loaded it once in your browser, you can install it to your home screen or taskbar and it will work completely offline forever after.

- **iPhone / iPad (Safari):** Share button → *Add to Home Screen*
- **Android (Chrome):** menu → *Install app* or *Add to Home screen*
- **Desktop (Chrome / Edge):** click the install icon in the address bar, or menu → *Install Ready*

The app detects this and shows an **Install** button in the top bar when installation is available.

### Host it for others

Ready is four static files. You can host it for free on:

- **GitHub Pages** — push the repo, enable Pages, done
- **Cloudflare Pages, Netlify, Vercel** — drag and drop the folder
- **Any web host** — upload the files

Tell your community. Give it to your library, your school, your mutual aid group, your HOA, your CERT team. Print the "Family Emergency Plan" and hand it to neighbors who won't use a phone app.

---

## Privacy

Ready has no server. It has no account system. It has no analytics. It sends no telemetry. It makes no network requests after the initial page load.

All your data lives in your browser's local storage on your device. You can back it up to a JSON file (*Export*) and restore it on another device (*Import*). You can wipe it at any time (*Reset*).

The document vault uses the Web Crypto API — the same standard primitive used by banks and password managers:

- **Cipher:** AES-GCM with a 256-bit key
- **Key derivation:** PBKDF2 with SHA-256, 600,000 iterations, 128-bit random salt
- **IV:** 96-bit random per encryption

Your password never leaves your device, and there is no key escrow. If you forget the password, the data is gone. Write the password down on paper and keep it somewhere safe — a home safe, a locked drawer — not on the same device.

---

## The data

All hazard and medical guidance is summarized from authoritative public sources:

- [FEMA Ready.gov](https://www.ready.gov)
- [American Red Cross](https://www.redcross.org/get-help/how-to-prepare-for-emergencies.html)
- [CDC Disaster Preparedness](https://www.cdc.gov/disasters/)
- [2024 AHA / Red Cross First Aid Guidelines](https://cpr.heart.org/en/resuscitation-science/2024-first-aid-guidelines)
- [Stop the Bleed (American College of Surgeons)](https://www.stopthebleed.org/)
- [Great ShakeOut — Drop, Cover, Hold On](https://www.shakeout.org/dropcoverholdon/)
- [USGS Earthquake Hazards](https://earthquake.usgs.gov)
- [National Weather Service](https://www.weather.gov)

Ready is a reference and a planning tool. **It is not medical, legal, or professional advice.** In a real emergency, always follow local official instructions and call your local emergency services.

---

## Contributing

The best contributions would be:

1. **Translations.** All user-facing strings live in `index.html`. A clean copy of the file in Spanish, Mandarin, Vietnamese, Arabic, Haitian Creole, Tagalog, or any language underserved by English-only official preparedness content is enormously valuable. Submit as `index.es.html`, `index.zh.html`, etc.
2. **Corrections.** If anything in the hazard or first-aid content is out of date or wrong, please file an issue with an authoritative source.
3. **Accessibility improvements.** Screen reader testing, keyboard navigation, larger-text modes.
4. **Printable variants.** A second printable layout for a single-page refrigerator-magnet version, for example.

Please **do not** add: analytics, tracking, accounts, cloud sync, "pro" features, or a business model. Those would undo the point of the project.

---

## File structure

```
ready/
├── index.html               # The entire app: markup, styles, logic
├── sw.js                    # Service worker (offline cache)
├── manifest.webmanifest     # PWA manifest
├── icon.svg                 # App icon
├── LICENSE                  # CC0 public domain dedication
└── README.md                # This file
```

No build step. No dependencies. Zero npm packages. ~50 KB total.

If you can read HTML and JavaScript, you can audit everything Ready does in an afternoon.

---

## License

This work is dedicated to the public domain under [Creative Commons CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You may copy, modify, distribute, and use the work, even for commercial purposes, all without asking permission. See `LICENSE` for the full text.

The content summarized from FEMA, the Red Cross, the CDC, and the AHA is in the public domain or produced by non-profits with public distribution missions; Ready adds no claim over it.

---

## A note on purpose

Ready was built to be given away. If it helps one household get through a bad day, that's the whole project. If it helps more than one, that's a bonus. Use it. Share it. Translate it. Print it. Fork it and make it better. Do not charge for it.

Be prepared. Stay calm. Help others.
