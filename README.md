<p align="center">
  <img width="100%" src="https://repository-images.githubusercontent.com/1341297557/e6668fa8-aded-4871-b514-933648f9f62d" alt="Summer Breeze Fan · Anan Island pixel art">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Built%20with-HTML-32699a?style=flat-square&amp;labelColor=1e3553" alt="Built with · HTML">
  <img src="https://img.shields.io/badge/Speed-3%20settings-137768?style=flat-square&amp;labelColor=1e3553" alt="Speed · 3 settings">
</p>

<p align="center">
  <strong><a href="https://game.anan666.cn/Small-fan/">Try it</a> · <a href="#user-content-guide">Guide</a> · <a href="index.html">Source</a> · <a href="LICENSE">License</a> · <a href="https://github.com/Anan-up#user-content-01-studio">Anan Island</a></strong><br>
  <sub>English · <a href="README_Simplified_Chinese.md">Simplified Chinese</a> · <a href="README_Classical_Chinese.md">Traditional Chinese</a></sub>
</p>

> **Design note** · The fan feels most like a real desk fan just after you switch it off. The blades coast for longer than they take to spin up, giving the rotor a sense of weight.

<a name="guide"></a>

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
