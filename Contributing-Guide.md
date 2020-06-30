Just download the repo, configure firebase locally for the project, build it, and start working on the issues listed. Create a PR and add @padamchopra to review. 

## Firebase configuration
Follow the [official firebase documentation](https://firebase.google.com/docs/flutter/setup?platform=android) to connect firebase to the app locally. The following information, however, is required to set it up successfully.
- Name the firebase project `Habito`.
- Before adding apps, go to `Authentication` under `Develop`, and click on the `Set up sign-in method` button. Enable `Email/Password`, `Google`, `Facebook` and click `Save`.
- Android package name: `me.padamchopra.habito`
- Be sure to enter your SHA key so that authentication can work properly
- iOS Bundle identifier: `me.padamchopra.habito`


### Notes
- Make sure `devTesting = true` in `lib/models/devTesting.dart` when testing. 
- You can also change `showSignIn` in `lib/models/devTesting.dart` to true or false.
- Just pick an issue from [here](https://github.com/padamchopra/habito/issues) and create a PR after a fix.

Refer to the Flutter [online documentation](https://flutter.dev/docs), which offers tutorials, samples, guidance on mobile development, and a full API reference.
