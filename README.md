# دموع الليل | Tears of the Night

**Tears of the Night (دموع الليل)** is the working title of this adapted game project.

## Project direction
A dark, atmospheric 2D precision-platformer, adapted from the upstream Witch's Trial codebase. The goal is to preserve and build on its movement, physics, rendering, level, audio, and testing systems while evolving the identity, presentation, and mobile experience.

## Target experience
- Android-first touch controls, with responsive layouts for phone screens.
- Arabic and English language support, including correct Arabic shaping and right-to-left UI.
- A readable Arabic typeface for body text and a pixel-style display face where legibility permits.
- Refined menus, settings, pause flow, and in-game HUD.
- Retain the original movement depth: coyote time, jump buffering, wall-jump, dash, variable jump, and form-based abilities.
- Expand the level structure and visual identity without presenting unfinished content as complete.

## Upstream project and license
This adaptation is based on **Witch's Trial** by **KirinToru**:
https://github.com/KirinToru/witchs-trial

The upstream repository declares **GNU GPL-3.0**. Preserve required copyright and license notices, and review third-party asset licenses before redistribution. This repository must include the applicable license and attribution materials when the upstream source is imported.

## Development status
This repository was created as the clean destination for Tears of the Night. The upstream source import and adaptation are not yet complete. Do not treat this README as evidence that the game has been built or tested here.

## Engineering rules
1. Preserve working gameplay systems unless a change is deliberate and tested.
2. Make focused changes and review each subsystem before moving on.
3. Run automated tests after code changes; record exactly what was run and its result.
4. Verify mobile input, Arabic rendering, aspect ratios, and UI scaling on actual target devices or emulators before claiming support.
5. Keep source assets, attribution, and build instructions in the repository.

## Initial priorities
1. Import the complete upstream source and assets with license notices.
2. Establish a reproducible build and test baseline.
3. Audit the rendering, input, and platform layers for Android readiness.
4. Implement Arabic/English localization and RTL layout.
5. Add touch controls and responsive mobile UI.
6. Replace placeholder presentation assets and expand the world in planned, testable increments.
