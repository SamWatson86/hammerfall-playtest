# Hammerfall | Windows playtest

[Get the launcher](https://github.com/SamWatson86/hammerfall-playtest/releases/download/v0.7.0/Hammerfall-Launcher.exe) · [Release notes](https://github.com/SamWatson86/hammerfall-playtest/releases/latest) · [Send feedback](https://github.com/SamWatson86/hammerfall-playtest/issues/new?template=playtest.md)

## First flight

1. Accept Sam's GitHub invitation. Download **Hammerfall-Launcher.exe** from the link above while signed in. You do not need Git, Unreal Engine or the source ZIP.
2. Keep the launcher on your PC. Check the filename and SHA-256 with Sam before opening. This is a private, non-Authenticode-signed test executable.
3. Choose **Sign in with GitHub**. Use the invited account at **github.com/login/device**. Enter only the code shown by the launcher you started. Authorize **Hammerfall Playtest SamWatson86** for read access. Never give anyone your login or code.
4. Let the launcher download and verify the game. The first download is about 703 MB. Allow several GB of free space. Future releases download when you reopen this launcher, not in the middle of a game.

**Fly solo** starts the city patrols. **Practice** is the two squad missions on your own. To play with friends, one player selects **Host squad** and sends the HUD code privately to the others. Select **Join squad** to enter that code. Six players total. The host must stay in the game.

## What to try

- Jump with A, press A again to fly. Double-tap A to enter Hyper, B with movement to dash, X to cut thrust. With a keyboard, use Space to jump, Space in the air to fly, W + Space for Hyper and Q to dash.
- Try a ranged weapon and a melee weapon. Hold LB and tap D-pad Left or Right, or scroll the mouse wheel. RT or left click fires. Tap LT or K to switch to missiles.
- Dive into a patrol from rooftop height. Try taking out just one side of a tower. Did the outcome look right?
- Esc exits. Report your version, input device, what felt great, and what went wrong. Keep squad codes, device codes, personal details and recordings out of issues.

## Updates and storage

Use the same launcher every time, even if Sam sent an earlier ZIP. The game menu inside a version folder does not check for updates. The updater checks a signed manifest and keeps the previous installation available if an update fails. A revoked or expired login may need another sign-in. For a co-op session use the same release on every PC.

Files live under `%LOCALAPPDATA%\HammerfallPlaytest`. When the game is closed you can remove older **v...** folders you no longer need. To uninstall, close the game, remove that playtest folder and delete the launcher. Profiles and saves under `%LOCALAPPDATA%\ProjectHammerfall\Saved` are separate.

Keep this playtest private. Please use Issues for feedback, not commits, releases or file uploads.
