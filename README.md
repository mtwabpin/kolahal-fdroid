# Kolahal's F-Droid repository

The F-Droid repository of [Kolahal](https://github.com/mtwabpin/kolahal), a touch optimized terminal style launcher. It has the full build of the last three releases: the same APKs as on Kolahal's [releases page](https://github.com/mtwabpin/kolahal/releases), signed with the same key.

## Add it

Open https://mtwabpin.github.io/kolahal-fdroid/repo/ on your phone and tap its link, or add this address in your F-Droid app's repository settings:

```
https://mtwabpin.github.io/kolahal-fdroid/repo?fingerprint=126CA622DE9D1EC0A1188E7418267C81249AA04FAB5C2A5959C5D2918C89A1DD
```

The app shows the repository's fingerprint when you add it. It must be:

```
126CA622DE9D1EC0A1188E7418267C81249AA04FAB5C2A5959C5D2918C89A1DD
```

Kolahal's [Install page](https://mtwabpin.github.io/kolahal/getting-started/install/#from-f-droid) has more.

## How it's made

Each Kolahal release builds the repository and replaces the `gh-pages` branch, which GitHub Pages serves. The workflow, its script and the listing are in Kolahal's repository: [`.github/workflows/fdroid.yml`](https://github.com/mtwabpin/kolahal/blob/master/.github/workflows/fdroid.yml) and [`tools/fdroid-repo.sh`](https://github.com/mtwabpin/kolahal/blob/master/tools/fdroid-repo.sh). Report problems on [Kolahal's issues](https://github.com/mtwabpin/kolahal/issues).

Kolahal is free software under the GPL v3. Its source is at https://github.com/mtwabpin/kolahal.
