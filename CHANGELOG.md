# Changelog

All notable changes to **Pocket Arcade** are documented here.

## [2.0] - Pocket_ArcadeV2

A big quality-of-life release: a much richer home screen, achievements, an in-game pause menu, new accessibility options, and a long list of gameplay fixes and improvements across nearly every game.

### Added

#### Home screen
- **Search bar** to filter games by name, tagline or instructions.
- **Category filter chips**: All, Favorites, Arcade, Puzzle, Board, Skill and Idle.
- **Sort menu**: Default, A-Z, Recent, Unplayed first.
- **Favorites**: tap the star on any game card to pin it to the top.
- **"NEW" badge** on games you have never played.
- Each game card now shows its **achievement progress** (with a star when you have them all) and your **best score**.
- The game count in the header is now calculated automatically instead of being hard-coded.

#### Achievements
- New **🏆 Achievements** screen with collapsible sections for every game.
- Tiered score milestones, play-count milestones (First Steps, Getting Hooked, Arcade Regular, Obsessed) and special challenge achievements per game, such as "Needle Threader" in Flappy Flyer or "Insane Champion" in Pong.
- Toast notifications pop up when you unlock one.
- Achievements are included in the save code.

#### In-game controls
- **Pause**: Pause button, plus Esc or P on keyboard and the Start button on a gamepad. The pause menu offers Resume, Settings, Home and **Copy score** (copies a shareable score message).
- **Fullscreen** button for the game screen.
- **Gamepad support** (D-pad, left stick and A button).
- **On-screen touch controls** for Kart Dash, Blade Duel and Square Parkour on touch devices.
- Game canvas now renders at the device's pixel ratio, so it is **sharper on high-DPI screens**.
- Setup screen now shows **"Your best"** for the selected game.
- **Reset settings** and **Reset best** buttons on each game's setup screen.

#### Main Settings
- **Options tab**: master volume slider, vibration on mobile, reduce motion, colour-blind symbols (Simon and Four in a Row) and follow system light/dark.
- **Stats tab**: rounds played, time played and best score for every game.
- **Reset tab**: reset all game settings, reset theme and sound, or reset everything (with a click-again confirmation).
- **Saves tab**: new **Download file** and **Load file** buttons for backing up and restoring your save.
- Save codes now include achievements.

#### Games
- **Beat Lanes**: 9 new songs (Arcade Rain, Glitch Garden, Skyline Sprint, Jelly Bounce, Thunder Run, Frost Bite, Sugar Rush, Final Boss and a brutal bonus song, H*ll), bringing the total to 19.
- **Beat Lanes**: new **Note speed** setting from x0.25 to x4.
- **Beat Lanes**: new health system, accuracy percentage and a letter rank on the results screen, plus a song-complete screen.
- **Beat Lanes**: Hard difficulty now includes harder note patterns, and stray key presses cost health.
- **Reel Deal**: rebuilt as a full fishing game. Catch different fish (and trash), drag your catch to sell it for coins, and buy better rods in the Shop. Coins and rods are saved.
- **Cookie Clicker**: your progress is now saved, and you earn cookies while you are away ("Welcome back!").
- **Lights Out**: new **hint** (H) and **restart puzzle** (X) keys.
- **Memory Match**: your best move count is now tracked, with a "New best!" message.
- **Reaction**: now shows the **average of your last 5 attempts** alongside your best time.
- **Snake**: your best score is shown in the corner during play.
- **Breakout**: the ball now waits on the paddle until you launch it with a click or Space.
- **Kitchen Rush**: more varied customer requests and new order wording, plus visual updates.

### Changed
- **Reel Deal** tagline updated to "Fish, sell, upgrade" and its instructions rewritten.
- **Block Puzzle**: new colour palette and updated game-over handling.
- **Falling Blocks**: the Down arrow key is now handled for soft drop.
- **Munch Maze**: updated ghost colours, a "READY!" intro and a reworked maze layout.
- **Number Rush** has been removed from the home screen (see below).
- Updated the page's search description to reflect the new features.

### Fixed
- **Snake**: added a short input buffer so quick turns are no longer dropped, and food can no longer spawn on top of the snake.
- **Whack-a-Mole**: moles can no longer spawn on a tile that is already occupied.
- **Dodge**: fixed the spawn timing so blocks drop at a consistent rate.
- **Runner**: added a jump buffer so a jump pressed just before landing still counts.
- **Flappy Flyer**: tuned the pipe gaps and hitbox for fairer collisions.
- **Tic-Tac-Toe**: clicks outside the board are now ignored.
- **Simon**: colour-blind mode now shows a shape on each button.

### Removed
- **Number Rush** is hidden in this version. Its entry remains in the code as a placeholder with no gameplay.

---

## [1.0] - Pocket_Arcade

Initial release.

- 29 quick games in a single offline HTML file: Flappy Flyer, Snake, Pong, Breakout, Dodge, Invaders, Runner, Stack, Whack-a-Mole, Aim Trainer, Memory Match, Simon, Reaction, Tic-Tac-Toe, Lights Out, Color Clash, Cookie Clicker, Maze, Four in a Row, Munch Maze, Kart Dash, Beat Lanes, Falling Blocks, Block Puzzle, Blade Duel, Square Parkour, Number Rush, Reel Deal and Kitchen Rush.
- A setup screen for each game with its own settings.
- 15 colour themes plus a limited-time December Winter theme.
- Sound effects with a mute toggle.
- Copy/paste save code for your theme, best scores and game settings.
