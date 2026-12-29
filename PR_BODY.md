## Summary

On macOS, dead keys were mangled in Root search and other text fields: with `Spanish - ISO`, typing `explicándomela` produced `explicá´´ó´é´á`.

Root cause: only Translate activated the IME cursor on macOS. `shell_mac.m` only routes keyDown through `interpretKeyEvents` when `ime_cursor.active != 0`, so a dead-key press was forwarded to AppKit once and every following key was read as raw text; the dead-key state never advanced.

## Fix

- Use the existing text-input cursor helper on macOS for all text-accepting modes, not just Windows/Linux and Translate.
- Deactivate it when the panel hides on macOS too.
- Extend the IME cursor lifecycle test to cover macOS.

## Verification

Tested with real `CGEventPost` key events on the `Spanish - ISO` layout (11 cases): 9 fail on base, all 11 pass with the fix.

- `explicándomela`, `àèìòù`, `âêîôû`, `äëïöü`, `ãõñ`, `ÁÉÜ`, `´`, `Hola ñ S123`, `canción niño pingüino`, `´n`, Backspace
- Full matrix: https://raw.githubusercontent.com/em4go/switchblade/pr-evidence-dead-key-ime/matrix.txt

| Before | After |
| --- | --- |
| ![before](https://raw.githubusercontent.com/em4go/switchblade/pr-evidence-dead-key-ime/before.png) | ![after](https://raw.githubusercontent.com/em4go/switchblade/pr-evidence-dead-key-ime/after.png) |

- `./scripts/test.sh src/main_tests.blood` — 29/29
- `./scripts/build.sh --dev --unsigned`, `./scripts/style-lint.sh`, `./scripts/store.sh dead`, `./scripts/store.sh lint` — pass
- `--demo --motion-trace` — all PASS
- Full `./scripts/test.sh`: 2638/2639; the remaining failure is the Confetti Metal shader compile check on this macOS 27/Xcode environment, unrelated to this change.
