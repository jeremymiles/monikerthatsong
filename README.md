# Moniker That Song

A real-time multiplayer **guess-the-song** party game built as a single-file web application (`index.html`) using the official YouTube IFrame Player API and Firebase Realtime Database.

Play live in person on a TV/projector or remotely over Zoom, Google Meet, or Discord.

## Features

- **Quizmaster Console (`#/host`)**: Cue tracks, play/pause/restart audio, judge answers, manage scores, and optionally enable **Blur Spoilers** for single-screen play.
- **Spoiler-Free Share Screen (`#/display`)**: Open a dedicated second tab for screen-sharing or TV casting featuring a large 16:9 YouTube player (blurred until reveal), room code, live buzz order, and scoreboard.
- **Phone & Computer Buzzer (`#/play`)**: Players join with a 4-letter room code and tap the giant buzzer the instant they recognize the song.
- **Queued Buzzing & Reaction Times**: The first buzz immediately pauses the music and records their reaction time, while other players can still buzz in to queue up behind them with exact millisecond split times (e.g. `+0.18s`). Marking a player wrong automatically passes the turn to the next person in queue—or resumes the song if nobody else is queued.
- **Flexible Playlists**: Includes built-in playlists, custom YouTube Playlist URL/ID or JSON track imports, a zero-token **Create with Gemini** prompt helper, and optional **Google Sign-In** to save custom playlists to your account.

## Running Locally

```bash
npm install
npm run dev
```

Or open/serve `index.html` directly from any static web host.

## Self-Hosting & Firebase Setup

To run your own instance backed by your own Firebase project:

1. Create a project in the [Firebase Console](https://console.firebase.google.com/).
2. Enable **Authentication** → **Sign-in method**:
   - Enable **Anonymous** (required for players and quizmasters).
   - Optionally enable **Google** (for saving custom playlists).
3. Create a **Realtime Database** (note its database URL).
4. Replace the `firebaseConfig` object in `index.html` with your own web app credentials.
5. Under **Realtime Database → Rules**, paste the security rules below and click **Publish**:

```json
{
  "rules": {
    "rooms": {
      "$roomCode": {
        ".read": "auth != null",
        ".write": "auth != null && (!data.exists() ? newData.child('hostUid').val() === auth.uid : data.child('hostUid').val() === auth.uid)",

        "buzzQueue": {
          "$uid": {
            ".write": "auth != null && (root.child('rooms/' + $roomCode + '/hostUid').val() === auth.uid || ($uid === auth.uid && !data.exists() && newData.exists() && (root.child('rooms/' + $roomCode + '/state').val() === 'PLAYING' || root.child('rooms/' + $roomCode + '/state').val() === 'BUZZED') && !root.child('rooms/' + $roomCode + '/lockedOutPlayers/' + auth.uid).exists() && newData.child('uid').val() === auth.uid && newData.child('name').isString() && newData.child('name').val().length > 0 && newData.child('name').val().length <= 32))"
          }
        },

        "activeBuzzer": {
          ".write": "auth != null && (root.child('rooms/' + $roomCode + '/hostUid').val() === auth.uid || (!data.exists() && newData.exists() && root.child('rooms/' + $roomCode + '/state').val() === 'PLAYING' && !root.child('rooms/' + $roomCode + '/lockedOutPlayers/' + auth.uid).exists() && newData.child('uid').val() === auth.uid && newData.child('name').isString() && newData.child('name').val().length > 0 && newData.child('name').val().length <= 32))"
        },

        "players": {
          "$uid": {
            ".write": "auth != null && (root.child('rooms/' + $roomCode + '/hostUid').val() === auth.uid || ($uid === auth.uid && newData.child('name').isString() && newData.child('name').val().length > 0 && newData.child('name').val().length <= 32 && (!data.exists() ? newData.child('score').val() === 0 : newData.child('score').val() === data.child('score').val())))"
          }
        }
      }
    },
    "users": {
      "$uid": {
        "playlists": {
          ".read": "auth != null && auth.uid === $uid",
          ".write": "auth != null && auth.uid === $uid"
        }
      }
    },
    "publicPlaylists": {
      ".read": "auth != null",
      "$playlistId": {
        ".write": "auth != null && (!data.exists() ? newData.child('ownerUid').val() === auth.uid : data.child('ownerUid').val() === auth.uid) && (!newData.exists() || (newData.child('ownerUid').val() === auth.uid && newData.child('name').isString() && newData.child('name').val().length > 0 && newData.child('name').val().length <= 120 && newData.child('tracks').exists()))"
      }
    }
  }
}
```

## Author

Created by **Jeremy Miles** ([jeremy@monikerthatsong.app](mailto:jeremy@monikerthatsong.app)).

## License

This project is licensed under the **GNU General Public License v3.0 (GPL-3.0)** — see the [LICENSE](LICENSE) file for details.
