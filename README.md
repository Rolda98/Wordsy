# Wordsy

Simple Flutter word puzzle game. Arrange scattered letters to form words.

## Features (Current State)
- Multiple word levels with varying difficulty
- Visual word slots that reveal when solved
- Letter bubbles arranged in circle layout
- Tap letters to build word attempts
- Submit / Clear / Hint buttons
- Optional hint system (supported by ads)
- Progress tracking and statistics
- Background music toggle
- Simple, clean interface

## How to Play
1. Look at the letters arranged in a circle
2. Tap letters to spell words
3. Submit your word when complete
4. Complete all words to advance to next level
5. Use hints if needed (optional ad-supported feature)

## Running the App
```powershell
cd wordsy
flutter pub get
flutter run
```

## Testing
```powershell
flutter test
```

## Privacy & Ads
- Game progress stored locally on device
- Ad system for hints (supports development)
- No personal information collected
- See PRIVACY_POLICY.md for details

## Ads TXT / app‑ads.txt
To verify your AdMob/AdSense account and prevent unauthorized sellers, host an `app-ads.txt` file at the root of your developer website containing your publisher entry. A copy has been added to the repository as `app-ads.txt`. If you deploy a Flutter web build, `web/ads.txt` is also included.

Example line (already present in `app-ads.txt`):

	google.com, pub-2568746822446931, DIRECT, f08c47fec0942fa0

How to host:
- Place the `app-ads.txt` file in the web root (e.g. `https://yourdomain.com/app-ads.txt`).
- For Flutter web, copy `web/ads.txt` to the root of your hosting output or configure your hosting to serve it at `/ads.txt`.
- Wait up to 24–48 hours for Google to detect the file and validate your publisher account.

Why this matters:
- It helps Google verify that `pub-2568746822446931` is an authorized seller of ad inventory for your app, improving ad delivery and reducing fraud.

## Structure
- `lib/main.dart` – main application + UI + game logic
- `lib/level_generator.dart` – level creation logic
- `test/` – unit tests for game logic

## License
Educational/prototype project. Use and modify as needed.
