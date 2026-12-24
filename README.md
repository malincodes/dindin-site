# dindin-site

The landing page for Dindin at [dindin.malinwrites.com](https://dindin.malinwrites.com), and the home of the Android download.

- `site/`: the website, plain HTML without a build step. Cloudflare Pages publishes only this folder.
- **Releases**: the Android file. It's too big for Cloudflare Pages, so the page links to the newest release here.

## A new Android version

1. Build the APK and rename the file to exactly `dindin.apk`.
2. On GitHub, open **Releases → Draft a new release**, choose a new tag such as `android-2`, attach the file and publish.

The button on the page always downloads `dindin.apk` from the latest release, so the page itself doesn't change. If the file size changes a lot, update it in `site/index.html`.

## Changing the page

Work on a branch and open a pull request. Cloudflare adds a preview link to it. Merging into `main` puts it live.
