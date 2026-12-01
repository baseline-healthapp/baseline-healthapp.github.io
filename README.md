# Baseline

**Install:** open **https://baseline-healthapp.github.io/** in Safari on your iPhone → Share → **Add to Home Screen**.

Baseline is a personal health, training and nutrition app. Everything you log stays on your own iPhone, in the app's
own storage. There is no account, no server with your data, no analytics and no AI service. Google Health (Fitbit)
data is fetched directly from Google to your phone when you tap Sync.

This repository only publishes the app. Development, source code and documentation:
[TimoPlts/Health-dashboard](https://github.com/TimoPlts/Health-dashboard) (see `docs/PWA_INSTALL.md` there).

## How releases work

The workflow `.github/workflows/release.yml` builds a tagged release of the development repository and publishes it
here. It only runs when started by hand, runs every check and test on the exact tag, and then waits for the owner's
approval (protected `github-pages` environment) before anything changes for users. Installed apps notice the new
version and offer a one-tap **Restart** to use it; your data stays.
