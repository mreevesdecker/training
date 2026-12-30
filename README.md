# training.systemandsoul.com

Client pages for System & Soul, served by GitHub Pages at `training.systemandsoul.com`.

| Page | Link |
|---|---|
| Leader Accelerator (general) | https://training.systemandsoul.com/leader-accelerator/ |
| Leader Accelerator, open and private cohorts | https://training.systemandsoul.com/cohorts/ |
| Leader Accelerator for Convene | https://training.systemandsoul.com/convene/ |
| Garcia | https://training.systemandsoul.com/garcia/ |
| Inglett & Stubbs | https://training.systemandsoul.com/inglett-stubbs/ |
| Lead on Level assessment | https://training.systemandsoul.com/lead-on-level/ |
| Lead on Level, CEO edition | https://training.systemandsoul.com/lead-on-level/ceo.html |

## Lead on Level
Moved here from `mreevesdecker/lead-on-level`, which now redirects to this folder. See `lead-on-level/README.md` for the Google Sheet setup.

## Adding a client
Add a lowercase folder with an `index.html` inside. It goes live at `training.systemandsoul.com/<folder>/`.

## Setup
- `CNAME` holds the custom domain. Don't delete it.
- GoDaddy DNS: CNAME record `training` pointing to `mreevesdecker.github.io`.
- The root page redirects to systemandsoul.com. Client pages are `noindex`.
