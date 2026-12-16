# Controls

## Native touch (default)

Touch stays on and hides only for a real external gamepad. The native layout is manual, because the port has no reliable signal for menu versus gameplay:

- It starts in the menu/list layout. Tap the **PLAY** pill to switch to gameplay controls.
- Gameplay shows MOVE and CAMERA sticks, JUMP (A), DODGE (B), INTERACT (X), MELEE (Y), AIM, INSTINCT, SPRINT, the weapon chip, HERBS, MAP, PAUSE, and NAV.
- Hold **AIM** for FIRE, RELOAD, SPECIAL, and ZOOM.
- Tap the weapon chip for BOW, PISTOL, SHOTGUN, and RIFLE.
- Hold **HERBS** for the wheel: HEAL, ENDURANCE, FOCUS, and PERCEPTION.
- **NAV**, **MAP**, and **PAUSE** return to the menu layout, so tap **PLAY** again when you go back into gameplay.

Classic Layout A is also retained under **Controls → Touch Layout**.

## Editor

**Controls → Customize Controller Layout** lets you drag controls, change size, and set opacity. Native editor tabs are GAME, AIM, WEAPON, and NAV. **Reset Controller** restores Native, default layouts, and popup on.

## Gamepad

Launcher navigation supports D-pad/stick, A confirm, B back, left/right to change values, and LB/RB to switch screens.

In v1.2.0 hardware pads no longer mirror buttons to keyboard keys, so B is XInput/WGI only instead of also sending Esc. Android L2/R2 keys and trigger axes are merged independently into XInput/WGI alongside SDL analog triggers.

Rappel is **LT or RT**, not an LT+RT chord: tap LT or RT once on a craggy wall to detach/start the rappel, use the left stick for rope length, and hold LT or RT with a direction to swing.

AYN Thor confirmation for issue #2 is still pending, and other pads need reports. Rumble is heavy-actions only; which values the game itself sends remains unproven.

https://github.com/Rinto02/shadow-of-the-tomb-raider-android
