# Spanish Word Flip Flash — Playwright E2E & CI/CD Pipeline

Automated End-to-End (E2E) test suite and CI/CD pipelines for **Spanish Word Flip Flash**, a React + TypeScript flashcard web application. Covers unit testing with **Vitest**, cross-browser E2E testing across **Chromium, Firefox, and WebKit** with **Playwright**, and automated pre- and post-deployment verification in **Jenkins (Docker-in-Docker)** and **GitHub Actions**.

## Key Features
- **Cross-Browser Playwright Suite (e2e/):** Covers landing page rendering (home.spec.ts), 15-card deck flipping, counter progression, wrap-around navigation (flip-and-iterate.spec.ts), and randomized deck jumps (random-button.spec.ts).
- **Environment-Driven Target Switching:** Uses E2E_BASE_URL in playwright.config.ts so the same test suite validates both http://localhost:8080 pre-deployment and a live URL post-deployment.
- **Resilient Retry & Flake Diagnostics:** Handles simulated intermittent load errors via gotoHomeWithRetry and CI retries (retries: 2), capturing screenshots, traces, and videos automatically.
- **Dual CI/CD Pipelines:**
  - **Jenkins (Jenkinsfile):** 5-stage containerized pipeline (Checkout SCM -> build -> parallel unit tests + integration tests -> deploy -> e2e) with JUnit trend reporting and Playwright HTML report publishing.
  - **GitHub Actions (.github/workflows/cicd.yml):** Automated push and PR workflows comparing Ubuntu runner browser installation against pre-built Playwright Docker containers, with inline GitHub Annotations and downloadable report artifacts.

## Tech Stack
| Category | Tools |
| :--- | :--- |
| **Application** | React 18, TypeScript, Vite, Tailwind CSS, shadcn UI |
| **Testing** | Playwright (@playwright/test v1.54.2), Vitest |
| **CI/CD & Containers** | Jenkins (Docker-in-Docker), GitHub Actions, Docker, Ubuntu Linux (WSL 2) |
| **Reporting** | Playwright HTML Reporter, JUnit XML, GitHub Annotations & Artifacts |

## Local Setup & Commands
- Install dependencies: 
npm ci and 
npx playwright install --with-deps
- Start dev server (http://localhost:8080): 
npm run dev
- Run Vitest unit tests: 
npm run test:unit
- Run Playwright E2E tests: 
npm run test:e2e
- Open last HTML report: 
npm run test:e2e:report

## CI/CD Pipeline Results

### Jenkins Pipeline (Jenkinsfile)
![Jenkins Pipeline Overview](docs/images/jenkins-pipeline.png)
![Playwright HTML Report](docs/images/playwright-html-report.png)

### GitHub Actions Workflow (.github/workflows/cicd.yml)
![GitHub Actions Workflow](docs/images/github-actions-workflow.png)
![GitHub Actions Annotations](docs/images/github-actions-annotations.png)

## Troubleshooting Fixes Implemented
- **Container Architecture:** Added --platform linux/amd64 to Dockerized Jenkins stages to prevent exec format error on Windows WSL 2 hosts.
- **Parallel Workspace Isolation:** Used isolated 
npm ci steps per parallel Docker agent instead of 
reuseNode true so concurrent stages never collide over 
node_modules.
- **Runner OS Compatibility:** Pinned the non-containerized GitHub Actions integration job to ubuntu-24.04 so Playwright v1.54.2 dependencies install cleanly.
- **Jenkins HTML Report Rendering:** Set useWrapperFileDirectly: false in HTML Publisher and adjusted DirectoryBrowserSupport.CSP so Playwright's inline scripts and styles render properly.

## License
MIT
