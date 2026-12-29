# Jose Ramon Aragon Toledo — Portfolio

Personal portfolio website built with HTML, CSS and vanilla JavaScript. Hosted via GitHub Pages.

🌐 **Live site:** [hudesde.github.io](https://hudesde.github.io)

---

## About

Portfolio of Jose Ramon Aragon Toledo, Computer Engineering graduate from Universidad Tecnologica de la Mixteca. Researcher in Human-Centered AI and creator of LIMA (Linux Intelligent Middleware Assistant).

## Contents

| File | Description |
|------|-------------|
| `index.html` | Main portfolio page (home) |
| `proyectos/` | One page per project: `lima.html`, `plataforma-bi.html`, `sitios-web.html`, `diagnostico-oncologico.html`, `chatbots-ia.html`, `chatbot-facturacion.html` |
| `investigacion/` | One page per research item: `tesis-lima.html`, `botas-iadis-2026.html`, `clihc-2026.html` |
| `reconocimientos/` | `hackathon-clihc-2026.html` |
| `assets/css/site.css` | Shared styles for every page, including the icon set (Lucide, as CSS masks) and the visual layer: animated hero backgrounds, card hover light, page transitions |
| `assets/js/site.js` | Shared script: ES/EN language switch, nav, carousel, lightbox, citation copy, contact form, hero network canvas, LIMA terminal replay, metric counters |
| `assets/img/` | Web-optimized photos, PDF previews and `favicon.svg`; `grupoag/` holds screenshots of the BI platform demo (fictional data only) and `sitios/` the local-business websites |
| `Novedades/` | Thesis PDF, professional exam certificate, IADIS certificate, event photos and video |
| `foto.jpg` | Profile photo |
| `hackathon-clihc-2026.jpg` | 1st place photo — Hackathon CLIHC 2026 |
| `clihc-ponencia.png` | CLIHC 2026 short paper presentation photo |
| `CV_JoseRamonAragonToledo.pdf` | Downloadable CV |
| `cert-google-ai-essentials.pdf` | Google AI Essentials (Coursera, 2025) |
| `cert-ibm.pdf` | IBM SkillsBuild certificate (2025) |
| `cert-scrum-sfc.png` | Scrum Fundamentals Certified — SCRUMstudy (2025) |
| `cert-lifelong-learning.png` | Lifelong Learning — CertiProf (2025, 2026) |
| `UC-b621b285.pdf` | Udemy certificate |
| `UC-e4c19366.pdf` | Udemy certificate |
| `UC-0e9a66c4.pdf` | Udemy certificate |
| `UC-b8c12b46.pdf` | Udemy certificate |

## Deploy (GitHub Pages)

1. Create a repository named `hudesde.github.io`
2. Push the contents of this folder (not the folder itself) to the `main` branch
3. GitHub Pages publishes automatically at `https://hudesde.github.io`

**Cache:** GitHub Pages tells browsers to keep files for 10 minutes, so every page loads `site.css?v=…` and `site.js?v=…`. After changing either file, bump that `v` value in all pages (e.g. `grep -rl "site.css?v=" --include=*.html .`) so visitors don't get new HTML with an old stylesheet.

## Featured Projects

- **LIMA** — Voice assistant for GNU/Linux with HCAI focus · [Website](https://hudesde.github.io/LIMA-Web/) · [GitHub](https://github.com/Hudesde/LIMA-DEMO)
- **RadarAG, BI & AI Platform — Grupo AG** — ERP ETL, reporting portal, dashboards, cash closing, bank reconciliation and AI assistant in production · [Page](proyectos/plataforma-bi.html) (private code; demo on request)
- **Websites for local businesses** (prototypes) — [Ferro Fortis](https://hudesde.github.io/FerroFortis/) · [La Mixtequita](https://hudesde.github.io/LaMixtequita/)
- **Breast Cancer Diagnosis Optimization** — Metaheuristics · [GitHub](https://github.com/aneli1/breast_cancer_mh)
- **CharlesTherapy & Kuiti** — Conversational AI apps · [GitHub](https://github.com/Hudesde/JRATSS)

## Publications

- *LIMA: Middleware de asistencia por voz para GNU/Linux con enfoque en Inteligencia Artificial Centrada en el Humano* — Bachelor's thesis, Universidad Tecnológica de la Mixteca, 2026 (unanimously approved)

- *BOTAS: A Human-Centered Natural Language Interface for GNU/Linux System Management with Multi-Distribution Support* — AIS/IADIS 2026, Valencia, Spain, pp. 100–110, IADIS Press, ISBN 978-989-8704-78-8
- *Hacia la Evolución de la GUI Desktop: IA Centrada en el Humano como Paradigma para Repensar la Interacción con Sistemas Operativos* — CLIHC 2026, Oaxaca, Mexico, pp. 181–185, SBC, [doi:10.5753/clihc.2026.21652](https://doi.org/10.5753/clihc.2026.21652)

## Contact

The site has a "Contact me" button on every page that opens a message form. Messages are delivered by [FormSubmit](https://formsubmit.co) to the email below; the first message sent triggers a one-time activation email that must be confirmed. If sending fails, the form offers a pre-filled `mailto:` link instead.

- Email: aatr010423@gmail.com
- GitHub: [github.com/Hudesde](https://github.com/Hudesde)
- LinkedIn: [linkedin.com/in/jose-ramon-aragon-toledo](https://www.linkedin.com/in/jose-ramon-aragon-toledo/)
