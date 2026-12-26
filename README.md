[English](README.md) · [简体中文](README_Simplified_Chinese.md) · [繁體中文](README_Classical_Chinese.md)

# Summer Breeze Fan

Everything you want from a desk fan, except the breeze.

<p align="center">
  <img src="fun_v0.1.png" width="320" alt="Mint green desk fan with three speed buttons and separate sound and oscillation switches">
</p>

Download [index.html](index.html) and open it in a browser. The fan runs offline with no installation, build step or server. Both sound effects are built in.

## Controls

| Action | Result |
| --- | --- |
| Press 1, 2 or 3 on the base or keyboard | Start the fan or change speed. A green light marks the current speed. |
| Press the orange power button | Turn off or resume the last speed. The first start uses speed 1. |
| Press 0 on the keyboard | Turn off and let the blades coast to a stop. |
| Toggle 摇头 (oscillation) | Turn the head from side to side or let it return to center. |
| Toggle 音效 (sound) | Mute or restore both the motor and the button clicks without changing speed. |

Use Tab to move between controls and Space or Enter to activate them. The page follows the system color scheme. The reduced motion preference disables oscillation. You can still start the blades manually.

## How it works

- **Artwork** — CSS shapes the blades, housing and buttons. Inline SVG draws the grille and icons. On short landscape screens, the title and switches sit beside the fan.
- **Motor** — The three speeds target 540, 720 and 1350 degrees per second. The rotor angle follows an exponential velocity curve integrated over each frame, with time constants of 0.9 s for acceleration and 2.2 s for deceleration.
- **Oscillation** — The head turns up to 24° each way on a 4.5 s cycle. Animation frames pause when the page is hidden and stop once the blades and head come to rest.
- **Audio** — The motor recording loops with a 100 ms crossfade. Volume, pitch and filter cutoff rise with each speed, then fall as the fan coasts down. Power, speed and toggle controls have distinct clicks. Muting silences both the motor and the buttons. Both sounds are embedded and decoded on demand.

## License

[MIT](LICENSE)
