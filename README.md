# Travel ma3 Sundos: a creator site that sells collaborations

**🌍 Live: [travelma3sundos.netlify.app](https://travelma3sundos.netlify.app)**

![Hero: "making something worth saving", with two Reels playing in phone frames](docs/screenshots/hero.jpg)

## The brief

I run [@travelma3sundos](https://www.instagram.com/travelma3sundos/), an Arabic-speaking travel and lifestyle account with 26K followers. Brands found me through Instagram, but a profile grid doesn't answer the questions a marketing manager has before booking a creator:

- *What does her content look like?*
- *Who actually watches it?*
- *Does it perform?*
- *How do I work with her?*

**The goal:** a single page that answers all four in under two minutes and makes it easy to send a brief. It is built for hotels, restaurants, spas, tourism boards and lifestyle brands.

## The audience

The reader is a **brand or hotel marketing manager**, not a follower. They are busy, they compare several creators, and they need proof before they reach out. Every section answers one of their questions, in the order they ask them.

## Strategy

| Their question | What the page shows |
|---|---|
| "What does her content feel like?" | Two real Reels playing in phone frames right in the hero: a spa stay at **One&Only Portonovi** and a **Skyscanner** flight hack. These are a luxury stay and a travel brand, the two kinds of partners I want. |
| "Who is she?" | A smiling, sun-lit photo abroad and a short bio written to brands, focused on *stays worth the trip and experiences worth telling a friend about*. |
| "Does it perform?" | A real case study: one city-guide carousel reached **31,895 accounts**, more than my whole following, with **49,574 views, 867 saves, 425 shares and 103 new followers**. |
| "Who would see my brand?" | Real Instagram follower data: **53% women, 74% aged 25–44**, with followers across North Africa, the Levant & Iraq, the Gulf and Europe. These are the people who plan the trip and choose the hotel. |
| "What can she make for us?" | "What's in my bag?" shows every tool and format as items popping out of a work bag. Then the collab menu lists Reels, carousels, Stories, UGC, hosted experiences and a results report. |
| "Has she really been there?" | One polaroid per country, from Paris to Taipei, plus an Experiences filter showing more than hotels. |
| "How do we start?" | A brief form that builds a "receipt" as you type, then sends straight to my inbox, with email as a fallback. |

<table>
<tr>
<td><img src="docs/screenshots/audience.jpg" alt="Who's watching: gender, age and regions"></td>
<td><img src="docs/screenshots/bag.jpg" alt="What's in my bag: tools and experiences popping out"></td>
</tr>
<tr>
<td><img src="docs/screenshots/places.jpg" alt="Where I've been: one polaroid per country"></td>
<td><img src="docs/screenshots/book.jpg" alt="Let's book it: brief form with live receipt"></td>
</tr>
</table>

## Creative direction

**Colour: cream, chocolate and powder blue.** Cream and chocolate feel like a hotel lobby, good coffee and leather luggage. That warm, quiet luxury tells premium brands *you'll be in good hands*. Powder blue brings in sky and sea, so the palette still says *travel* without the usual turquoise clichés.

**Typography, with each font doing one job:**
- **Poppins Black** for the big headlines. Confident, bold and readable at a glance, like a creator who knows her numbers.
- **Mrs Saint Delafield**, a handwritten signature that "writes itself" on screen. It's the personal touch: brands hire a person, not a media kit.
- **Cormorant Garamond italic** for the moving line of services (hotel reels ✦ spa experiences ✦ restaurants ✦ couple dates). It's editorial and magazine-like, and it signals luxury.
- **Montserrat** for body text, clean and easy to read.
- **Tajawal** for Arabic lines such as "وين رحلتنا الجاية؟" ("where to next?"), because the audience is Arabic-speaking and the brand should sound like it.

**Tone of voice.** Warm, confident and premium. The word "budget" is deliberately absent. The promise is *value*: content that shows a place at its best and leaves future guests knowing why it's worth booking.

**Personality without noise.** Small playful moments make the page memorable without hurting credibility: phones that spill across sections, a spinning "open for collabs" badge, polaroids with tape, and a bag that empties itself.

<p align="center"><img src="docs/screenshots/mobile.jpg" alt="The site on a phone" width="300"></p>

## What we made

A one-page site, live on its own link and ready to put in an Instagram bio, a DM or a pitch email. Brands can watch the work, check the audience and send a brief without leaving the page. On phones, it is designed to scroll quickly.

## Behind the build

A hand-coded static page (HTML, CSS and JavaScript) hosted on Netlify. Briefs go through Netlify Forms. All animations respect a "pause motion" button and the visitor's reduced-motion setting. Run it locally with `python3 -m http.server 8080`.

---

Strategy, copy, design and build: **Sundos Gutty** · [Instagram](https://www.instagram.com/travelma3sundos/) · [TikTok](https://www.tiktok.com/@travelma3sundos) · [Marketing portfolio](https://sundos-gutty-portfolio.netlify.app/)
All photos and videos are my own. Figures come from Instagram insights (November–December 2026).
