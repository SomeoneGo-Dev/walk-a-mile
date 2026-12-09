# Accessibility Statement

**Walk a Mile — Version 8.3**  
Last updated: December 8, 2026

[Play Walk a Mile](https://someonego-dev.github.io/walk-a-mile/)

## Our commitment

Walk a Mile is a collection of eight short games based on everyday situations. The goal is to make the games approachable to players with different abilities, learning styles, and input preferences while preserving the challenge of each scenario.

Accessibility is an ongoing part of development. Players are encouraged to report barriers, including those that affect reading, memory, attention, vision, movement, or sensory processing.

## Current accessibility features

- **Independent games:** All eight episodes are available from the beginning. Players can choose, skip, and replay episodes in any order.
- **Clear preparation:** Each episode provides a short objective and control instructions before play. A three-second countdown precedes each round; the parking episode uses this time to reveal the target parking spot.
- **Multiple input methods:** Keyboard controls, mouse input, touchscreen controls, and on-screen buttons are provided as appropriate to each episode.
- **Pause and resume:** Players can pause a round, resume it, or leave it and return to the game menu. Rounds also pause when the page becomes hidden.
- **Readable interface:** Text labels, visible keyboard focus indicators, and descriptive accessible names are used throughout the interface. Some status messages are available to assistive technology.
- **No required audio:** Gameplay does not depend on hearing sound or spoken instructions.
- **Responsive layout:** The interface adapts to desktop and mobile screen widths.
- **Reduced-motion preference:** The interface respects the browser's reduced-motion setting for CSS animations and transitions. This does not disable movement within the games themselves.
- **Local progress:** Scores, completion records, and streaks are saved in the browser when storage is available. Players can take breaks between games and reset their records through a confirmation prompt.

## Known limitations

The current release is not fully accessible to everyone. In particular:

- Each game uses a fixed 20–30-second time limit. There is no untimed mode, adjustable difficulty, or extended-time accommodation.
- Several games require fast reading, short-term memory, visual tracking, precise movement, or rapid reactions. These requirements may create barriers for some players.
- The grocery, parking, commute, conversation, and driveway games use visual Canvas graphics. Although the canvases have descriptive labels, their changing spatial information is not fully conveyed to screen readers. A complete nonvisual gameplay alternative is not available.
- Some visual cues rely on color, movement, or subtle changes in appearance, including traffic warnings, eye contact, and wind direction. Equivalent nonvisual cues are not consistently available.
- Keyboard and touch controls are provided, but compatibility with alternative input devices, switch access, voice control, and all assistive technologies has not been established. Controls cannot currently be remapped.
- There are no dedicated in-game settings for text size, high contrast, or gameplay motion. Browser zoom may help with text but could affect the available gameplay area.

## Supported environments

The game is designed for modern desktop and mobile web browsers with JavaScript enabled. No account, installation, or external game software is required. Browser storage is optional for gameplay but necessary for progress to persist across visits.

Compatibility across every browser, device, screen reader, zoom level, and assistive technology has not been formally tested. No formal Web Content Accessibility Guidelines (WCAG) conformance audit has been completed for this release, and this statement does not claim WCAG conformance.

## Reporting an accessibility barrier

Please [open a GitHub issue](https://github.com/SomeoneGo-Dev/walk-a-mile/issues/new) with a short description of the barrier. Helpful information includes:

- The episode or screen where the problem occurred.
- What you were trying to do and what prevented you from doing it.
- Your device, browser, input method, and assistive technology, if relevant.
- Any suggested improvement or screenshot you wish to share.

You do not need to disclose a disability, diagnosis, or other private medical information to report an accessibility problem. GitHub issues are public; please avoid including sensitive information.

## Future improvements

Potential improvements include adjustable time limits, an optional practice mode, more consistent non-color cues, reduced-motion gameplay options, remappable controls, and improved screen-reader support. These are areas for consideration, not guaranteed features or release commitments.

This statement will be reviewed as the game evolves and accessibility feedback is received.

[0]
