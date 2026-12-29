# 🚉 Ali Huzaifa: portfolio

[![ci](https://github.com/iwhozaifa/portfolio/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/iwhozaifa/portfolio/actions/workflows/ci.yml)
[![pages](https://github.com/iwhozaifa/portfolio/actions/workflows/pages.yml/badge.svg?branch=main)](https://github.com/iwhozaifa/portfolio/actions/workflows/pages.yml)
[![Live site](https://img.shields.io/badge/live_site-open-F4CE23?logo=githubpages&logoColor=white)](https://iwhozaifa.github.io/portfolio/)
[![GitHub](https://img.shields.io/badge/iwhozaifa-0E1217?logo=github&logoColor=white)](https://github.com/iwhozaifa)
[![Email](https://img.shields.io/badge/email-C9120D?logo=gmail&logoColor=white)](mailto:alihuzaifa7204@gmail.com)

Personal portfolio of Ali Huzaifa: cloud systems, the pipelines that ship them, and the receipts.

**Live: <https://iwhozaifa.github.io/portfolio/>**

## 📦 Featured work

| Project | What it is |
| --- | --- |
| [DevOps Tutor](https://github.com/iwhozaifa/devops-tutor) | A DevOps course that runs on the infrastructure it teaches |
| [CloudAttend](https://github.com/iwhozaifa/cloudattend) | Serverless attendance on AWS CDK, with QR codes that expire in 45 seconds |
| [Aaj Kya Pakayen](https://github.com/iwhozaifa/aaj-kya-pakayen) | An offline, Urdu-first Flutter app that decides dinner |
| [DAA Study Hub](https://github.com/iwhozaifa/daa-study-hub) ([live](https://iwhozaifa.github.io/daa-study-hub/)) | Algorithms notes whose worked numbers are checked by tests |

## 🧰 Built with

![Astro, TypeScript, Node.js, AWS and GitHub Actions](https://skillicons.dev/icons?i=astro,ts,nodejs,aws,githubactions)

- **Site:** [Astro](https://astro.build) and MDX, with GSAP and Lenis for motion
- **Checks:** Playwright (Chromium, Firefox, WebKit), axe, Lighthouse, and colour contrast
- **Hosting:** GitHub Pages today. An AWS stack (S3, CloudFront, Route 53, ACM) is defined in CDK and tested in CI, but not deployed yet

The design follows the "Platform" theme, a Pakistan Railways station board. The colours and type are in place;
the new layouts and railway photos are still to come ([#22](https://github.com/iwhozaifa/portfolio/issues/22)).

## 🚀 Run it

Requires Node 22.12+ (see `.nvmrc`).

```bash
npm ci
npm run dev        # http://localhost:4321
npm run build      # static output in dist/
```

## ✅ Check it

```bash
npm run contrast      # colour pairs against WCAG ratios
npm run taste:lint    # house-style scan of src/
npm run setup:chrome  # once: Chromium on WSL/Ubuntu without sudo
npm run test:e2e      # Playwright, after a build
npm run lighthouse    # Lighthouse, after a build
npm run taste:inspect # real-browser check at 1440/768/390, after a build
```

## 📚 Docs

| Doc | Covers |
| --- | --- |
| [`PLAN.md`](docs/PLAN.md) | The build plan and design direction |
| [`GIT_WORKFLOW.md`](docs/GIT_WORKFLOW.md) | Branches, commits and merging |
| [`DEPLOYMENT.md`](docs/DEPLOYMENT.md) | Deploying the AWS stack |
| [`QA.md`](docs/QA.md) | Browser, accessibility and Lighthouse results |

Every change reaches `main` through a squash-merged pull request with green `ci` and `browsers` checks.

## 📷 Photo credits

- "Nathiagali Town Road Decorated truck" by Ymblanter, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), via [Wikimedia Commons](https://commons.wikimedia.org/w/index.php?curid=141834711). Cropped, resized, number plate blurred.
- "Decorated bus in Karachi" by Mishari Muqbil, [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/), via [Wikimedia Commons](https://commons.wikimedia.org/w/index.php?curid=4806655). Resized.
