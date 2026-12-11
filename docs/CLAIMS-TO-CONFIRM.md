# Claims to confirm

- **Built for FRC Team 75 (RoboRaiders).** The app includes a Team 75 reference and RoboRaiders assets. Confirm the original audience with the author or team.
- **The screenshots were captured in the iOS Simulator with sample scouting data and live Blue Alliance data.** The image files establish what the screens show. Confirm the capture environment and the source of the displayed data.
- **Closing the app mid-match loses nothing.** The match pages write answers to AsyncStorage at specific points, and only some pages reload saved answers into the form. Confirm which answers survive an interruption and can be edited after relaunch.
- **Network calls time out after three seconds.** The code applies that timeout to selected team-server requests. Confirm timeout behavior for Firestore, Blue Alliance requests, and the team-server login.
- **Everything else works outside the team network after dismissing the server alert.** The team-server upload and sign-in depend on private network access. Confirm which remaining flows work on a device outside that network.
- **Node.js 18 or later is required.** The package manifest declares no Node version. Confirm the supported versions with a clean install and launch.
- **A phone can connect by scanning the Expo Go QR code after `npx expo start --offline`.** Confirm with an SDK 50-compatible client and a physical device on the same network.
- **The author studied Computer Science and Data Science at Rutgers University-New Brunswick.** Confirm the biographical detail with the author.
