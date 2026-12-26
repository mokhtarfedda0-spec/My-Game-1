# ECLIPSE CITY: SHADOW & EVIDENCE

A 2D top-down, 3v3 supernatural detective MOBA / stealth-action game in a single HTML file, for desktop and phones. Vanilla JavaScript, HTML5 Canvas and Web Audio, with no frameworks, images, audio files or CDNs. The interface is in Arabic (RTL).

**مدينة الخسوف:** لعبة تحقيق وتخفٍّ، فريق التحقيق ضد فريق الظل.

## Play

Open `index.html` in a browser and choose **PC** or **Mobile** on the first screen. On a phone, hold it horizontally.

## The match

The city is full of wandering civilians. Pick one of six roles; bots play the other five.

| Team | Goal | Roles |
|---|---|---|
| The Order (فريق التحقيق) | Capture all 3 Shadows within 3:30 | Seeker, Detective, Catcher |
| The Syndicate (فريق الظل) | Stay alive until time runs out; kill 30 civilians for a crushing victory | Killer, Thief, Hidden |

Order heroes respawn after 12 seconds. Captured Shadows stay out.

## PC controls

| Action | Default | Arrow-key mode (menu option) |
|---|---|---|
| Move | WASD or arrows | Arrows |
| Abilities | Q, R (or right-click), E | Q, W, E |
| Aim | Mouse | Mouse |
| Attack / inspect clue | Left-click or Space | Left-click or Space |
| Pause / mute | Esc or P / M | Esc or P / M |
| Spectate next teammate (after capture) | Tab | Tab |

## Mobile controls

| Action | Touch |
|---|---|
| Move | Joystick: touch and drag on the left side |
| Attack / inspect clue | ⚔ button: hold to keep attacking, drag to aim |
| Ability with auto-aim | Tap its button |
| Ability with manual aim | Drag its button and release |
| Cancel a dragged ability | Release on ✕ |
| Pause / mute | Buttons at the top right |

## Code layout

Everything is in `index.html`. Match length and kill quota are in `CONFIG`, role stats in `ROLES`, and the phone controls in `TOUCH`.
