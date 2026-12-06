# Travel ma3 Sundos: creator portfolio

**Live site: [travelma3sundos.netlify.app](https://travelma3sundos.netlify.app)**

A one-page portfolio for [@travelma3sundos](https://www.instagram.com/travelma3sundos/), an Arabic-speaking travel and lifestyle creator with 26K followers. It is built for the people who book collaborations: hotels, restaurants, spas, tourism boards and lifestyle brands. In a couple of minutes, a brand can see the content, the audience and the results, then send a brief straight from the page.

![Hero: "making something worth saving", with two Reels playing in phone frames](docs/screenshots/hero.jpg)

## What's on the page

| | |
|---|---|
| **Hero.** Two real Reels (One&Only Portonovi and a Skyscanner travel hack) play in phone frames. They autoplay muted when on screen, and each has its own pause and sound controls. | **Results.** A case study of one city-guide carousel that reached more people than the whole following. The numbers count up and the bars fill in as you scroll. |
| **Who's watching.** Real follower demographics from Instagram insights (gender, age, regions), shown as an animated donut and bar charts. | **What's in my bag?** A leather work bag. When the section scrolls into view, 12 labelled items fly out: phone, Instagram, TikTok, mic, notebook, hotel key and more. |
| **Where I've been.** One polaroid per country plus an "Experiences" filter, with a photo lightbox you can use from the keyboard. | **The collab menu and booking form.** Visitors fill in a brief and watch a receipt build. The form sends through Netlify Forms, and there is a pre-filled email fallback. |

<table>
<tr>
<td><img src="docs/screenshots/audience.jpg" alt="Audience section with gender donut, age and region bars"></td>
<td><img src="docs/screenshots/bag.jpg" alt="Leather bag with tools and experiences popping out around it"></td>
</tr>
<tr>
<td><img src="docs/screenshots/places.jpg" alt="Polaroid gallery of countries visited"></td>
<td><img src="docs/screenshots/book.jpg" alt="Booking form with a live receipt preview"></td>
</tr>
</table>

<p align="center"><img src="docs/screenshots/mobile.jpg" alt="The hero on a phone" width="300"></p>

## How it's built

- **One file, no build step.** `index.html` holds the HTML, CSS and vanilla JavaScript. `media/` holds web-sized photos and Reels, compressed with ffmpeg and stripped of location metadata.
- **Design.** Cream, chocolate and powder-blue palette. Fonts are Poppins, Mrs Saint Delafield (the handwritten name, which "writes itself" in), Cormorant Garamond, Montserrat and Tajawal for Arabic. Light and dark mode use CSS `light-dark()`.
- **Motion with care.** Reveals, count-ups, chart fills and the bag all run on `IntersectionObserver`. A visible **pause motion** button and `prefers-reduced-motion` turn every animation off and show the final state. Charts render correctly without JavaScript.
- **Accessibility.** Screen readers get the real numbers rather than the animated ones, form fields have labelled errors, the lightbox works from the keyboard, and the videos have pause and sound buttons.
- **Forms.** Netlify Forms with a honeypot field, validation, and a guard against sending the same brief twice. If sending fails, the visitor is pointed to email.

## Run it locally

```bash
python3 -m http.server 8080
```

Then open <http://localhost:8080>. The booking form only sends when the site is hosted on Netlify. Locally it shows the email fallback.

## Deploy

Hosted on Netlify as a static site, with no build command and the repository root as the publish folder. Form submissions are emailed to the site owner.

---

Design, content and code by **Sundos Gutty** · [Instagram](https://www.instagram.com/travelma3sundos/) · [TikTok](https://www.tiktok.com/@travelma3sundos) · [Portfolio](https://sundos-gutty-portfolio.netlify.app/)

All photos and videos are my own.
