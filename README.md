<p align="center"><img src="docs/images/banner.png" alt="RoboWatch, a mobile scouting app for FIRST Robotics Competition"></p>

RoboWatch helps FIRST Robotics Competition (FRC) scouts record match performance and pit observations from their phones.

![JavaScript](https://img.shields.io/badge/JavaScript-ES2020-F7DF1E?style=flat&logo=javascript&logoColor=black) ![React Native](https://img.shields.io/badge/React_Native-0.73-61DAFB?style=flat&logo=react&logoColor=black) ![Expo](https://img.shields.io/badge/Expo-SDK_50-000020?style=flat&logo=expo&logoColor=white) ![License](https://img.shields.io/badge/license-MIT-blue?style=flat)

## Highlights

- **6 match scouting screens** cover Setup, Auto, Teleop, Endgame, Notes, and Final. Scouts tap the field map to log Amp and Speaker attempts in Auto and Teleop, with undo for the last entry.
- **21 fields per match export** capture team and match details, shot locations and outcomes, endgame actions, and scout notes. The Final screen turns the record into a QR code for offline handoff.
- **2 Firestore collections** store match and pit records. The pit form captures robot dimensions, drive train, source and ground pickup, and human player accuracy.
- **Team lookup** shows event history, per-match scores, averages, and score charts from The Blue Alliance.

## Gallery

<table>
  <tr>
    <td width="50%"><img src="docs/images/gallery-1.png" alt="Three phone screens: the Select Scouting Type menu, the Setup page with student ID, match and team number fields, and the Notes page with stability and aggression sliders" /><br /><sub>The scouting menu, Setup page, and Notes page of the six-step match form</sub></td>
    <td width="50%"><img src="docs/images/gallery-2.png" alt="Two phone screens of the Auto page: the Select Outcome dialog with Amp, Speaker, Success, and Failure, and the field map with logged shots and an Undo button" /><br /><sub>Tapping the field map opens an outcome dialog, then the shot appears on the map</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/gallery-3.png" alt="Phone screen of the Final page with a large QR code, a Send Data to Firestore button, and a Clear All Data button" /><br /><sub>The Final page shows the match record as a QR code, with send and clear buttons</sub></td>
    <td width="50%"><img src="docs/images/gallery-4.png" alt="Phone screen of the Pit Scouting form with team number, height, dimensions, and a drive train choice of swerve, tank, mecanum, or other" /><br /><sub>The pit scouting form with team number, size, and drive train fields</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/gallery-5.png" alt="Three phone screens: the RoboRaiders team profile with event list, a Chart of Scores for the Brunswick Eruption event, and average and per-match results" /><br /><sub>The Blue Alliance lookup: team profile, an event score chart, and match results</sub></td>
    <td width="50%"><img src="docs/images/gallery-6.png" alt="Architecture diagram linking the scout and the RoboWatch app to AsyncStorage, Cloud Firestore, the team server, and The Blue Alliance API" /><br /><sub>The app and the data sources it connects to</sub></td>
  </tr>
</table>

## How it works

The match form saves answers to on-device storage as scouts progress. When the Final screen opens, it builds the QR code from the saved answers. The upload button sends the same match record to the team server and Cloud Firestore.

~~~mermaid
flowchart LR
  Scout --> App[RoboWatch app]
  App <--> Local[(AsyncStorage)]
  App -->|addDoc / getDocs| FS[(Cloud Firestore)]
  App -->|POST + bearer token| Server[Team server]
  App -->|GET /api/v3| TBA[The Blue Alliance API]
~~~

## Run it

Get the [RoboWatch repository](https://github.com/alaapjoshi/RoboWatch.git), then install dependencies and copy the environment template from the repository root.

```bash
npm install
cp .env.example .env
```

For team and event lookup, get a [Blue Alliance read API key](https://www.thebluealliance.com/account) and set `EXPO_PUBLIC_TBA_API_KEY` in `.env`.

Use an iOS Simulator or Android emulator with an Expo SDK 50-compatible client.

```bash
npm run ios
# Or, for Android
npm run android
```

Open **Scouting** for the match and pit forms or **TBA → Team data** for a team profile. Try team number `75`.

## Stack

| Area | Technology |
| --- | --- |
| App | JavaScript, React Native 0.73, Expo SDK 50, React Navigation, React Native Paper |
| Data | AsyncStorage, Cloud Firestore, team REST API with bearer-token authentication |
| Lookup and display | The Blue Alliance API v3, react-native-chart-kit, react-native-qrcode-svg |
| Build | EAS Build |

## Notes

- The match form uses the 2024 field and scoring rules.
- Team-server uploads require access to a hard-coded private network address and a valid team sign-in. The app can build a match QR code from local storage while offline.
- The Analysis tab is a placeholder. Uploads are sent on demand, with no offline retry queue.

## Author

**Alaap Joshi** · [GitHub](https://github.com/alaapjoshi) · [LinkedIn](https://linkedin.com/in/alaapjoshi)

## License

MIT. See [LICENSE](LICENSE).
