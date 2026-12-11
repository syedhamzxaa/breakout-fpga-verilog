# Breakout (Brick Breaker) on an FPGA - Verilog

Open-ended lab for **Digital System Design Lab** (Spring 2026). A complete Breakout game built only in hardware (Verilog),
with no processor or operating system. It runs on a Xilinx Spartan-6 FPGA and draws to a VGA monitor.

- **Board:** Numato Lab Mimas V2 (Spartan-6 XC6SLX9, CSG324, speed grade -2)
- **Tools:** Xilinx ISE Design Suite (Project Navigator)
- **Output:** 640x480 @ 60 Hz VGA, 8-bit colour (3 bits red, 3 bits green, 2 bits blue)

The full lab report (design, simulation, implementation results) is in [`docs/breakout-lab-report.docx`](docs/breakout-lab-report.docx).

## How the game works
- A 5x10 wall of coloured bricks (five rows, red to teal), a cyan paddle at the bottom and a white ball
- Move the paddle left and right with two push buttons, a third button resets the game
- The ball bounces off the walls, the paddle and the bricks, and a brick disappears when it is hit
- If the ball falls past the paddle, or all bricks are cleared, the game restarts from the beginning

## Design
| File | What it does |
|------|--------------|
| `top.v` | Top module. Divides the 100 MHz board clock to a 25 MHz pixel clock, synchronizes the buttons and connects everything |
| `vga_sync.v` | VGA timing generator: horizontal and vertical counters, sync pulses, the current pixel position and a `frame_tick` pulse once per frame |
| `game_core.v` | The game: paddle, ball, brick array, collision logic and the colour of every pixel |
| `debounce_sync.v` | Two flip-flop synchronizer for the push buttons (avoids metastability) |
| `breakout_1const.ucf` | Pin constraints for the Mimas V2 (clock, buttons, VGA pins) |
| `breakout_1.xise` | ISE project file |

Everything runs in one clock domain (the 25 MHz pixel clock). The game state (paddle position, ball position and speed,
which bricks are alive) is stored in flip-flops and updated once per frame on `frame_tick`. For the picture, the colour of each
pixel is decided by comparing the current VGA position against the paddle, the ball and every brick that is still alive.

## Buttons
| Signal | Board input | Action |
|--------|-------------|--------|
| `rst` | Switch[5] | Reset |
| `btn_left` | Switch[1] | Paddle left |
| `btn_right` | Switch[0] | Paddle right |

The board inputs are active-low, `top.v` inverts them.

## Build and run
1. Open `breakout_1.xise` in ISE Project Navigator (the device is already set to xc6slx9-2csg324).
2. Run *Generate Programming File* and load the bit file on the Mimas V2, for example with Numato's configuration tool.
3. Connect a VGA monitor and play with the buttons.

## Limitations
- No score, lives or sound
- The ball speed and the paddle size are fixed
- Collision with bricks is checked using the ball's position at the start of the frame
