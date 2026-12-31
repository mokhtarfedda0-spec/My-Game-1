# ECLIPSE CITY: SHADOW & EVIDENCE

A 2D top-down, 3v3 supernatural detective MOBA / stealth-action game in a single HTML file, for desktop and phones. Vanilla JavaScript, HTML5 Canvas and Web Audio, with no frameworks, images, audio files or CDNs. The interface is in Arabic (RTL).

**مدينة الخسوف:** لعبة تحقيق وتخفٍّ، فريق التحقيق ضد فريق الظل.

## Play

Open `index.html` in a browser and choose **PC** or **Mobile** on the first screen. On a phone, hold it horizontally.

## The match

Pick one of 12 heroes. Bots fill out a 3v3 lineup around you, so the teams change from match to match.

| Team | Goal | Heroes |
|---|---|---|
| The Order (فريق التحقيق) | Capture all 3 Shadows (2 in Blitz) | Seeker, Detective, Catcher, Chronist, Listener, Profiler |
| The Syndicate (فريق الظل) | Stay alive until time runs out; filling the kill quota is a crushing victory | Killer, Thief, Hidden, Poisoner, Puppeteer, Forger |

| Mode | Rules |
|---|---|
| Classic (كلاسيكي) | 3:30, quota 30 |
| Blitz (خاطف) | 1:40, quota 16, 2 captures win for the Order, faster energy and events |
| Endless (بلا نهاية) | Waves that strengthen your opponents, 3 lives, play for score |

- **New Shadows:** the Poisoner kills with delayed venom (investigators can cure civilians by attacking next to them), the Puppeteer makes civilians kill each other (get close to cut the strings), and the Forger plants fake crime scenes, wipes real ones and silences investigators.
- **Second chance:** if you play a Shadow, you escape your first capture. The Catcher's seal, and Endless mode, give no escape.
- **Catcher:** the Iron Seal captures only targets below 30% health.
- **Eclipse phases:** Twilight, Deep Eclipse and Final Convergence change light, sight range and energy.
- **World events:** evidence surges, risk caches and anomaly zones appear in different districts.
- **Upgrades:** points from clues, captures, takedowns and kills buy six upgrades, three levels each.
- **Lamps and alleys:** the Syndicate can break streetlamps and the Order can repair them. Darkness and alleys favour stealth.
- **Clues:** fresh ones give an exact heading, older ones a vague one, cold ones only a time.
- High scores, win counts and preferences are saved in the browser.

## PC controls

| Action | Default | Arrow-key mode (menu option) |
|---|---|---|
| Move | WASD or arrows | Arrows |
| Abilities | Q, R (or right-click), E | Q, W, E |
| Aim | Mouse | Mouse |
| Attack / inspect clue | Left-click or Space | Left-click or Space |
| Preview ability range | Hold Shift + ability key, release to cast | Same |
| Upgrades | B, then 1-6 | B, then 1-6 |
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
| Upgrades | ⬆ button |
| Pause / mute | Buttons at the top right |

## Code layout

Everything is in `index.html`, in labelled sections. Role stats are in `ROLES`, ability code in `COMBAT.cast`, modes, phases, events and upgrades in `MODES`, `PHASES`, `EVENTS`, `UPGRADES` and `MATCH`, bot behaviour in `AI`, and phone controls in `TOUCH`.

## Story city
Press **N** (mobile: 🗺) for the city map; tap a district to read its effect and secret. The map pauses the match.

| District | Effect |
|---|---|
| Order HQ | Investigators slowly heal |
| Neon Market | Energy regenerates faster |
| Dark Alleys | Shorter vision |
| Fountain Park | Civilian panic fades sooner |
| Central Square | Extra upgrade points when a team wins an event there |
| Chimney District | Exposure lasts longer |
| Gothic Quarter | Echo reveals last longer |
| Cyber Towers | +22% vision range |
| Abandoned Dock | Water slows movement |

Two story events were added: Blackout (lamps go out) and Civilian Gathering (a crowd to hide in).

## Skins
Each hero has five looks, picked on the hero screen and saved: Original, Screaming Ink, Golden Opera, Lightning Scarf, Color Mirage. They are cosmetic only and never show on a disguised Shadow. Code: `46_story.js`.
