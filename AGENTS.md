# Project instructions

## Gift wheel: enabled

The owner explicitly requested restoring the gift wheel on 2026-12-11. This supersedes the temporary disable request from 2026-11-23.

- Keep `WHEEL_OF_CHANCE_ENABLED = true` in `src/lib/wheelOfChance.ts` unless the owner asks to disable it again.
- Preserve the existing dismissal cooldown and saved claims. Visitors who have already spun should not receive another spin.
- Saved wheel gifts apply in bookings again while the wheel is enabled.
