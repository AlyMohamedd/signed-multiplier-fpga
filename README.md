# Signed 8x8 Multiplier on FPGA (Verilog)

A digital design course project: a sequential signed 8-bit by 8-bit multiplier for the Basys 3 FPGA board. The inputs come from the board's switches and the result is shown on the four-digit seven-segment display.

The file headers credit the team: Adham El-Asfar, Tarek Kassab, Omar Hesham and Farida Amin (The American University in Cairo, May 2023).

## How it works

1. **Sign handling:** `Sign_Calculator` XORs the two sign bits and converts each operand to its absolute value.
2. **Multiplication:** `Unsigned_Multiplier` (in `SM.v`) uses shift-and-add. It adds the shifted multiplicand to an accumulator for every 1 bit of the multiplier, and raises `done` when finished.
3. **Display:** `Binary_to_BCD` converts the 16-bit result to decimal digits. `Shift_Register` lets you scroll through the digits with the left and right buttons, and `SS_Driver` drives the display and shows the sign.
4. **Input conditioning:** `clock_divider`, `Synchronizer`, `Debouncer`, `rising_edge_detector` and `pushbutton_detector` turn button presses into clean single pulses.

## Files

| Path | Purpose |
|---|---|
| `src/main.v` | Top-level module that connects everything |
| `src/SM.v` | `Unsigned_Multiplier` |
| `src/Sign_Calculator.v` | Sign and absolute values |
| `src/Binary_to_BCD.v`, `src/Shift_Register.v`, `src/SS_Driver.v`, `src/7SD.v` | Decimal conversion and display |
| `src/Counter.v`, `src/clock_divider.v` | Counter and slow clock |
| `src/Synchronizer.v`, `src/Debouncer.v`, `src/rising_edge_detector.v`, `src/pushbutton_detector.v` | Button handling |
| `main_constraints.xdc` | Basys 3 pin constraints |

## Run

Create a Vivado project for the Basys 3 (Artix-7), add everything in `src/`, set `main` as the top module, add `main_constraints.xdc`, then synthesise and program the board.

- Switches `num1` and `num2` set the two 8-bit operands.
- The centre button loads them and starts the multiplication.
- The left and right buttons scroll the displayed result.
