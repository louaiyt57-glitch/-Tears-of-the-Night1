# Arabic localization and mobile implementation plan

## Source audit findings

The upstream project is a Rust 2024 application using `winit 0.30`, `wgpu 30`, and `rodio 0.23`. Its current input manager maps physical keyboard keys to a bitmask. The menu renderer draws text through a custom debug-font path and calculates centered text width as a fixed 8 pixels per byte/character. The existing menu is therefore not yet ready for Arabic shaping or right-to-left layout, and the current input path is keyboard-oriented.

The project uses a fixed logical UI viewport (640x360) and a 16:9 game viewport. Preserve the logical coordinate system while scaling and letterboxing for mobile screens.

## Arabic language requirements

- Use UTF-8 localization keys; do not scatter translated strings through rendering code.
- Keep English and Arabic in separate locale files.
- Add a language setting and persist it with the other settings.
- Arabic UI must set RTL direction at the layout/text-run level, not by reversing UTF-8 bytes.
- Use a shaping-capable text renderer (for example, Rustybuzz for Arabic shaping plus a glyph-atlas renderer) so joining forms, diacritics, ligatures, and glyph positioning are correct.
- Do not feed Arabic strings into the current fixed-width debug bitmap font. Its current centering calculation is not suitable for Arabic.
- Recommended readable UI font: Noto Sans Arabic (OFL). Keep the existing pixel font for short decorative Latin headings only unless a complete Arabic pixel font with adequate legibility is licensed and bundled.
- Check font licensing and include the font's license file when bundling it.
- Verify mixed Arabic/Latin strings, numerals, punctuation, and menu navigation direction.

## Mobile input requirements

Add a platform-neutral virtual input layer that feeds the existing gameplay actions rather than implementing a second movement system.

- Left-side floating virtual joystick with dead-zone and normalized axis.
- Right-side buttons: jump, dash, interact, and any combat action actually supported by the game.
- Buttons need pressed, just-pressed, and released semantics so jump buffering and dash timing remain deterministic.
- Support simultaneous joystick + jump/dash input; prevent UI controls from stealing each other's pointer IDs.
- Add configurable button size, opacity, and placement; keep safe margins from screen edges and system gesture areas.
- Pause/settings controls must be touch accessible.
- Keep keyboard input for desktop builds and merge it with touch input through one action state.
- Do not add an attack button unless the gameplay code actually implements an attack action.

## Screen and performance requirements

- Android landscape is the initial target because the game world and UI are designed around 16:9.
- Handle cutouts, navigation gesture insets, and different aspect ratios without stretching sprites.
- Render at a stable logical resolution and scale uniformly; use letterboxing/pillarboxing where required.
- Provide 30/60 FPS options and avoid unnecessary high-refresh defaults on mobile.
- Test GPU backend/device-loss behavior, audio focus/pause/resume, suspend/resume, and app lifecycle.
- Profile memory, shader compilation, texture upload, and audio on low/mid-range Android devices.

## Acceptance checklist

- [ ] Arabic glyphs shape and join correctly in every menu and HUD string.
- [ ] RTL alignment and navigation are consistent; numbers and mixed-language text remain readable.
- [ ] Language choice persists after restart.
- [ ] Touch joystick and action buttons work simultaneously and do not create stuck inputs.
- [ ] Keyboard remains functional on desktop.
- [ ] UI fits common 16:9 and taller phone displays with safe areas.
- [ ] Android debug and release builds launch and survive pause/resume.
- [ ] Automated tests cover localization lookup, RTL text runs, touch action transitions, and viewport scaling.
- [ ] A real device/emulator test report is attached before claiming mobile readiness.

## Status

This file records the implementation requirements only. The upstream source tree and binary assets have not yet been imported into this repository, and no Android build has been produced.
