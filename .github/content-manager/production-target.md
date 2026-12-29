# Production target discrepancy — 29 December 2026

## Verified evidence

- Repository `ksdigitalservices/in`: [successful GitHub Pages deployment](https://github.com/ksdigitalservices/in/actions/runs/52515844336) for commit `a72d87bb4696f58644b822c719a911c0fdcc392d`. Deployment job log reports environment URL `https://ksdigitalservices.github.io/in/`.
- The project site's [guide index](https://ksdigitalservices.github.io/in/guides.html) rendered correctly in a browser. The project homepage also contained the added guides section. Its existing root-relative links are not suitable for a /in/ subdirectory.
- Production custom domain `https://ksdigitalservices.in/` rendered an older homepage without the new guides section; `/guides` and `/guides.html` returned verified HTTP 404.
- Public deployment metadata for repository `ksdigitalservices/ks`: [successful deployment run](https://github.com/ksdigitalservices/ks/actions/runs/52124467051), deploy log explicitly reports environment URL `https://ksdigitalservices.in/`.

## Decision required

The user explicitly supplied `ksdigitalservices/in` for editing, but `ksdigitalservices/ks` supplies the custom-domain production website. Do not silently move the automation or custom domain. The reviewer is gated from merging new public-content candidates until the user confirms the intended production target and deployment alignment is checked.

Recommended: after explicit permission, audit `ksdigitalservices/ks`, migrate only reviewed infrastructure/content if compatible, keep the domain and existing Pages configuration unchanged, and retire duplicate publishing on `in`. Alternative: intentionally migrate the domain to `in` only after explicit approval, a deployment/content parity audit and a reversible cutover plan. The current scheduled Actions workflow may generate a review branch but does not push main.

No configuration, domain, DNS, or content changes to `ks` have been made.
