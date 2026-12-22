# Changelog

## v1.2.8 - 2026-12-22

- Added support for Mortal Shell II Steam build `27498299`, fixing the incompatible-version message after the game update.

## v1.2.7 - 2026-12-05

- Added support for Mortal Shell II Steam build `26640691`, fixing the incompatible-version message after the game update.

## v1.2.6 - 2026-11-13

- Updated game compatibility.
- Added **Report an issue** so you can send feedback directly from the trainer.

## v1.2.4 - 2026-09-28

- Added support for the September 25 Mortal Shell II hotfix (Steam build `25478144`).

## v1.2.3 - 2026-09-15

- Added support for the September 15 game update (Steam build `25265616`).
- Improved compatibility with minor game updates when the required game code and resources remain unchanged.
- Changed the main update link to Patreon.

## v1.2.2 - 2026-09-06

- Added support for Steam build `25133113` (`++Sparta-Depot+Main+CL93241+1339-CL-0`).
- Updated automatic defense and dodge compatibility for the current game build.
- Preserved Lock Health, normal and red-mark-only Dodge, and combined defense behavior.
- Verified through in-game single-player testing.

## v1.2.1 - 2026-09-03

- Added support for the Mortal Shell II build `++Sparta-Depot+Main+CL92935+1300-CL-0` while retaining the previously verified `CL92935+1279` build profile.
- Added a compact unsupported-game-version status indicator in the bottom bar.
- Added persistent GitHub and 3DM update links in the session panel.
- Preserved the existing Lock Health, Automatic Perfect Defense, Automatic Perfect Dodge, red-mark-only Dodge, Active Block, and Harden behavior.

## v1.2.0 - 2026-08-31

- Added support for the Mortal Shell II Week 1 build (`++Sparta-Depot+Main+CL92935+1279-CL-0`).
- Added health recovery for both the body and the currently active shell.
- Added an optional red-mark-focused Dodge mode that leaves confirmed guardable attacks untouched.
- Fixed remote-dispatch ownership during rebinding to reduce crash risk when a rebind overlaps menu transitions.
- Improved the combat-assistance interface while preserving the existing full-Dodge, Active Block, and Harden behavior.

## v1.1.2 - 2026-08-21

- Added automatic dodge coverage for additional radial and explosion attack routes.
- Improved hook lifecycle handling when supported area-damage sources are created, destroyed, or refreshed.
- Preserved defense-first handling for Active Block and Harden, with automatic dodge used for attacks those defense routes cannot handle.

## v1.1.1 - 2026-08-21

- Improved combat-assist recovery after equipment and player-object changes.
- Reduced cases where automatic defense or dodge required a manual memory rebind.

## v1.0.0 - 2026-08-20

- Initial public release.
- Added Automatic Perfect Defense for Active Block and Harden.
- Added Automatic Perfect Dodge for verified melee, projectile, and unblockable attack routes.
