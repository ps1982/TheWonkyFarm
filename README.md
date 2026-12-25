# The Wonky Farm CIC Website

A bright, welcoming and accessible-minded website for **The Wonky Farm CIC**, an animal rescue dedicated to helping, healing and providing boarding care for farm animals in need: **the perfectly imperfect**.

**Company number:** 17616886  
**Contact:** [wonkyfarmlife@gmail.com](mailto:wonkyfarmlife@gmail.com)

## Project overview

This is a small, mostly static website. Its purpose is to introduce the rescue, share its mission and residents' stories, explain how people can support the animals, and direct visitors to the rescue's social channels for day-to-day updates.

The website does **not** publish a physical address or donation payment details. Visitors should contact the rescue before arranging donations or visits.

## Current pages

| Page | File | Purpose |
| --- | --- | --- |
| Home | `index.html` | Introduction, Wonky's story, mission, social links, donations, contact and FAQs. |
| Our Residents | `residents.html` | Six resident portraits, a clickable overview and first-person biographies. |

### Residents included

- **Amelia:** Elder and protector of the flock; loves bananas, pears and apples.
- **Dolly:** One of the original residents; loves head scratches and hay.
- **Boo:** One of the original residents; loves sunshine and chin rubs, avoids rain.
- **George:** Youngest of the flock; enjoys scratches, exploring and bucket hats.
- **Wonky:** The sheep who inspired the rescue's name; loves bananas.
- **Toby:** 25-year-old thoroughbred; enjoys walks, carrots, Stud Muffins and hay.

Profiles are written in a playful first-person voice. Keep the animal's welfare and factual details accurate when editing.

## Project files

```text
index.html          Homepage
residents.html      Residents page
style.css           Shared colours, typography, layout and responsive styles
logo.png            The Wonky Farm illustrated logo
amelia.png          Amelia's photograph
boo.jpg             Boo's photograph
dolly.jpg           Dolly's photograph
george.jpg          George's photograph
toby.jpg            Toby's photograph
wonky.jpg           Wonky's photograph
README.md           This guide
```

All files belong together in the same directory. The standalone preview files previously supplied separately embed images and styles, but the **ZIP project uses the shared files above**.

## Viewing the site locally

1. Extract `The_Wonky_Farm_website.zip` to a folder.
2. Keep the HTML, CSS and image files together in that folder.
3. Double-click `index.html` to open it in a browser.
4. Use the navigation to open the Residents page and test the links.

If the page appears as unformatted text or images are missing, check that `style.css` and the image files are in the **same folder** as `index.html`.

No build process, package manager, database or server-side framework is required.

## Branding and tone

- **Personality:** Cheerful, kind, approachable and professional.
- **Core message:** *A little wonky. A lot of love.*
- **Mission language:** *The perfectly imperfect.*
- **Primary palette:** Deep purple, warm cream, sage green and golden accents.
- **Resident biographies:** Friendly first-person storytelling, with short personality badges.

Keep text readable and navigation simple. Use real animal photographs, not generic stock images.

## Contact and social media

- **Email:** [wonkyfarmlife@gmail.com](mailto:wonkyfarmlife@gmail.com)
- **Facebook:** https://www.facebook.com/share/1MpRZHMeU7/
- **Instagram:** https://www.instagram.com/thewonkyfarmcic?lqvp=amQ2Z3h2OGExcTFs
- **TikTok:** Not included at present.

The email buttons use `mailto:` links. They open the visitor's configured email application; they are **not** a hosted contact form and do not automatically submit messages.

## Donations and privacy

The rescue welcomes vegetable donations and financial donations towards animal care and bedding. Surplus vegetables may be shared with **Fluff and Flock Rescue CIC**.

**Do not publish the rescue's physical drop-off address** in the website. Ask visitors to contact the rescue by email or social media to discuss arrangements. Do not add financial payment details without approval.

The current static site has no analytics, cookies, tracking scripts or server-side data collection implemented. Reassess privacy and cookie requirements before adding analytics, embedded social feeds, contact forms or third-party services.

## Making updates

### Update text or sections

Edit `index.html` for homepage content, or `residents.html` for biographies. Save the file and refresh the browser.

### Add a resident

1. Save the new animal photograph alongside the existing images, using a simple descriptive filename (for example, `new-resident.jpg`).
2. Add a new linked tile to the resident overview grid in `residents.html`.
3. Add a matching biography `<article>` with a unique `id` used by the tile link.
4. Include a descriptive image `alt` attribute and the animal's real story, personality and badges.
5. Test the tile link, photograph and layout on both desktop and mobile.

The existing profiles provide a template. Avoid inventing ages, medical details or backstories.

### Update colours or layout

Edit `style.css`. Check contrast, small-screen layouts and keyboard focus after changes.

### Update social links

Find the existing Facebook and Instagram URLs in the HTML files and replace them as needed. Links to external sites should continue to use `rel="noopener noreferrer"` when opening in a new tab.

## Publishing and maintenance

The site can be hosted on a static website hosting service, with a domain name configured separately. Upload the contents of the extracted project folder, not the ZIP itself, unless the hosting provider specifically supports ZIP deployment.

Before launch:

- [ ] Confirm the organisation's registered name and company number are displayed correctly.
- [ ] Check whether additional UK company disclosures are required for the chosen domain and published pages, including registered office details where legally applicable. This README does not replace legal guidance; **the public address omission should be reviewed before launch**.
- [ ] Review all biographies and photographs with the rescue.
- [ ] Confirm visiting and volunteering arrangements in the FAQs.
- [ ] Test the Facebook, Instagram and email links.
- [ ] Test on a narrow phone screen and a desktop browser.
- [ ] Check keyboard navigation, focus indicators, headings, alternative text and colour contrast against WCAG 2.2 AA where feasible.
- [ ] Check page titles, search descriptions and favicon.
- [ ] Decide on domain, hosting, HTTPS and a backup/version-control process.
- [ ] Recheck privacy requirements if adding any third-party scripts or services.

## Current scope and future ideas

**Included:** Homepage, residents page, mission, Wonky's origin story, donations, FAQs, social links, contact email and CIC company number.

**Intentionally excluded for now:** Homepage photo gallery, TikTok link, public physical address, payment checkout, online contact form, blog/news feed and content management system.

**Potential future work:** More resident profiles, improved photo optimisation, accessibility testing, favicon, custom domain and deployment.

---

*Project README. Content reflects the current website draft and should be kept updated as the site evolves.*
