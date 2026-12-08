# Turing machine on Arduino

A working Turing machine simulator on an Arduino with a 16×2 LCD and five push buttons. Choose one of four built-in programs, write the input on the tape with the buttons, and step through the computation while the LCD shows the current state, the tape, and the head position.

## What it does

The display shows one line of tape and, below it, a caret (`^`) under the cell the head is reading:

```text
q1: 111011##########
      ^
```

Each press of the run button executes one transition. When the machine reaches the final state `qF`, the second line shows `AKCEPT` (accepted). The same trace is printed on the serial monitor at 9600 baud.

### Built-in programs

| # | LCD name | What it computes | Example input |
| --- | --- | --- | --- |
| 0 | `Count` | Adds two numbers in unary, separated by `0` | `1110111` → `111111` (3 + 3 = 6) |
| 1 | `Subtraction` | Subtracts two unary numbers | `1110111` → difference in unary |
| 2 | `0^i 1^j \| i<j` | Accepts strings of 0s followed by 1s where there are fewer 0s than 1s | `00111` accepted |
| 3 | `Palindrome` | Accepts binary strings that read the same both ways | `0110` accepted |

The tape alphabet is `0`, `1`, and the blank `#`. The tape holds 16 cells.

## Hardware

| Part | Connection |
| --- | --- |
| Arduino Uno or Nano | — |
| 16×2 LCD with I²C backpack (PCF8574, address `0x27`) | SDA/SCL (A4/A5 on Uno and Nano) |
| Button 1: left | D3 to GND |
| Button 2: right | D5 to GND |
| Button 3: symbol up | D6 to GND |
| Button 4: symbol down | D9 to GND |
| Button 5: OK / run / step | D10 to GND |

The buttons use the Arduino's internal pull-up resistors, so each one just connects its pin to ground when pressed.

## How to use it

1. **Choose a program.** Buttons 1 and 2 scroll through the four programs. Press button 5 to select.
2. **Write the input.** Buttons 1 and 2 move along the tape. Buttons 3 and 4 cycle the symbol under the cursor through `#`, `0`, `1`. Press button 5 when the input is ready.
3. **Run.** Each press of button 5 performs one step. Watch the state and the head move until the machine accepts (`AKCEPT`) or halts.

Press the reset button on the Arduino to start again.

## Code structure

| File | Contents |
| --- | --- |
| [`turing.h`](turing.h) / [`turing.c`](turing.c) | A small, hardware-independent Turing machine library in C: states, transitions (state, read symbol, write symbol, direction, next state), the tape head, and `machine_step()` |
| [`turing_machine.ino`](turing_machine.ino) | Button handling, LCD output, the tape editor, and the four programs, each defined as a list of `transition_init(...)` calls |

Adding a program means writing its transitions in a new function like `countTwoNumber()`, adding its name to `displayProgramsName()` and `selectedProgram()`, and raising `NUMBERS_OF_PROGRAMS`.

Because `turing.c` has no Arduino dependencies, it also compiles with a regular C compiler if you want to test machines on a computer.

## Uploading

1. Install the [Arduino IDE](https://www.arduino.cc/en/software).
2. Install the **LiquidCrystal I2C** library (Sketch → Include Library → Manage Libraries).
3. Put all three files in a folder named `turing_machine`, open `turing_machine.ino`, select your board and port, and upload.

If the LCD stays blank, check the contrast potentiometer on the I²C backpack and try address `0x3F` instead of `0x27`.

The LCD texts and some comments are in Slovak.
