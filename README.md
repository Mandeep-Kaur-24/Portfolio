# Mandeep Kaur — Developer & Designer Portfolio

A creative and modern portfolio website for Mandeep Kaur, a passionate Graphic Designer with skills in Canva, CorelDRAW, HTML, and CSS.

I have completed BCA from Himachal Pradesh University, Shimla and MCA from Himachal Pradesh Technical University, Hamirpur. I have also completed 6 months of Graphic Designing training from Inimist Technology Company.

I have worked on freelance projects including T-shirt designs, mockups, logos, book covers, posters, thumbnails, and business cards. I have also worked with Taash Entertainment Company as a freelance Graphic Designer.

This portfolio showcases my creative work, design skills, education, experience, and services.
Services
Logo Design
T-Shirt Design
Poster Design
Thumbnail Design
Book Cover Design
Business Card Design
Mockup Design
HTML & CSS Website Design

Tools & Skills
Canva
CorelDRAW
HTML
CSS
Graphic Design
Social Media Design
Branding Design

## Sections

1. **Hero** — name, tagline, magnetic-hover portrait
2. **About** — bio + skills grouped by Languages / Frameworks / Tools / AI
3. **Services** — UI/UX Design, Web Design, Front-end Development, GenAI Integration
4. **Projects** — sticky-stacking cards for AI Tutor, PiLearn, ResumeIQ, Notch
5. **Contact** — Email, WhatsApp, LinkedIn, GitHub

## Run locally

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # production build → /dist
npm run preview  # serve /dist locally
```

## Deploy to Vercel

Push to GitHub → import the repo at [vercel.com/new](https://vercel.com/new) → click Deploy. No environment variables needed.

## Project structure

```
src/
├── App.tsx                    # composes all sections
├── main.tsx                   # React entry
├── index.css                  # global styles + .hero-heading gradient
└── components/
    ├── HeroSection.tsx        # navbar, massive heading, magnetic portrait
    ├── AboutSection.tsx       # bio, animated text, skills grid
    ├── ServicesSection.tsx    # white section, 4 numbered services
    ├── ProjectsSection.tsx    # sticky-stacking project cards
    ├── ContactSection.tsx     # 4 contact methods with icons
    │
    ├── ContactButton.tsx      # gradient pill CTA
    ├── LiveProjectButton.tsx  # ghost outline pill
    ├── FadeIn.tsx             # whileInView animation wrapper
    ├── Magnet.tsx             # mouse-following magnetic hover
    └── AnimatedText.tsx       # char-by-char scroll-driven reveal
```
## Customisation

| Want to change | Open this file |
|---|---|
| Name, nav links, hero text | `src/components/HeroSection.tsx` |
| About paragraph, skills list | `src/components/AboutSection.tsx` |
| Services list | `src/components/ServicesSection.tsx` (`SERVICES` array) |
| Projects, screenshots, live URLs | `src/components/ProjectsSection.tsx` (`PROJECTS` array) |
| Contact methods | `src/components/ContactSection.tsx` (`CONTACT_METHODS` array) |
| Project screenshots | drop new images in `public/` and reference as `/filename.png` |
| Brand gradient, font, dark colour | `src/index.css` and `tailwind.config.js` |
| Page title, meta description | `index.html` |

## Credits

Designed & built by **Manheer Singh Dhillon** · [LinkedIn](https://www.linkedin.com/in/manheer-singh-dhillon-585b00326/) · [GitHub](https://github.com/manheer212)
