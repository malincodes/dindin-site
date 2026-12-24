# dindin-site: conventions for Claude

- Static page, no build step. Web root is `site/` (Cloudflare Pages build output directory). This repo is public: no secrets, no app source code.
- Never push to `main` after setup. Every change goes through a branch and a pull request.
- The APK is never committed. It's an asset named `dindin.apk` on the latest GitHub release.
- Colours, Figtree and Francis come from the app (`malincodes/dindin`). Fonts and images are self-hosted: no requests to other sites on page load.
