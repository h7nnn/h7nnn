Hey, I'm Muhammad Hassan. I live in Lahore, study W.D. Gann market geometry, and build small, fast, local-first web tools that stay honest about their math.

**Website:** [cyphrlabs.net](https://cyphrlabs.net) · **Contact:** `admin@cyphrlabs.net`

### Featured Project: CYPHR Graticule

| Detail | Specification |
| --- | --- |
| **Project** | [CYPHR Graticule (`h7nnn/cyphr-toolkit`)](https://github.com/h7nnn/cyphr-toolkit) |
| **Edition** | Edition 2.0.1 |
| **Instruments** | 53 executable instruments (Square of Nine, angle fans, three-point reversal charts, old-extreme retests, seasonal-extremes registers, attributed historical Sourcebook) |
| **Stack** | TypeScript, Vite, `decimal.js`, Python oracle (`test:oracle`) |
| **Live** | [cyphrlabs.net](https://cyphrlabs.net) |

### Engineering Principles

- **Exact numbers:** Exact decimal arithmetic via `decimal.js` backed by a Python mathematical oracle, avoiding floating-point drift or black-box claims.
- **Static-first security:** Zero serverless handlers, strict CSP (`default-src 'none'; script-src 'self'`), HSTS, automated CodeQL SAST, Dependabot, and Playwright/axe-core browser verification.
- **Offline longevity:** Local-first execution with web worker tape replay, portable checksummed study JSON, and a single-file offline HTML build.
