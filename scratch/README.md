# ProtoBot for Scratch (TurboWarp)

Program the ProtoBot with Scratch blocks over Bluetooth. Works with the official
firmware, nothing to flash.

Needs Chrome or Edge (Windows, macOS, Linux, Android, ChromeOS). iPhone/iPad,
Firefox and Safari have no Web Bluetooth.

## Start

1. Open https://turbowarp.org/editor
2. Extensions (bottom left) -> Custom Extension -> Files -> `protobot-extension.js`
3. Tick **Run extension without sandbox** -> Load
4. Click **Connect ProtoBot** in the orange ProtoBot category and pick your robot

Or open `protobot-example.sb3` (File -> Load from your computer); TurboWarp offers
to load the extension for you.

## Blocks

| Block | What it does |
|---|---|
| Connect ProtoBot / connected? | connect over Bluetooth |
| drive forward/backward for _ s | drive, then stop |
| turn left/right for _ s | spin on the spot, then stop |
| move with x _ y _ | joystick, -100..100 (0, 0 stops) |
| stop | stop driving and drawing (the red stop sign does too) |
| set speed slow/medium/fast | driving speed |
| draw circle/triangle/square/figure 8 size _ and wait | built-in shapes |
| set eyes to (colour) | eye colour, black = off |
| bumper mode on/off | built-in bumper mode |
| heading | compass heading in degrees |
| battery % | battery level |

## Example

`protobot-example.sb3`: green flag sets medium speed, drives a short route and draws a square, the
sprite turns with the robot's heading, space stops the robot.
