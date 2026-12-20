# apk-stream-scratch

[apk-stream](https://github.com/CostaFot/apk-stream)'s QA workflow used from another repo, on an app that isn't its own (Privacy Friendly Notes, from F-Droid). The whole setup is [.github/workflows/qa.yml](.github/workflows/qa.yml): a build job that hands over the APK as an artifact, then one `uses:` line. `qa/notes.md` is a charter of this repo's own and `qa/about.md` tells the agents about the app.
