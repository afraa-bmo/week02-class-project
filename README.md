# Week 02 Class Project: Ohm's Law Calculator

## Purpose
A small C++ terminal program that computes electric current from Ohm's law, I = V / R.
It was built as the solved example (Part A) of EECE 2140 Mini Project 01 to practise
input validation, acceptance tests with redirection and `diff`, and GitHub Actions.

## Input format
Two numbers on standard input, separated by whitespace:

```
<voltage in volts> <resistance in ohms>
```

- If both values are numbers and the resistance is greater than zero, the program prints
  `Current: <I> A`.
- Otherwise (non-numeric input, or resistance zero or negative) it prints `Invalid input`.

## Build and run
Requires `g++` with C++17 support.

```bash
mkdir -p build
g++ -std=c++17 -Wall -Wextra -pedantic src/main.cpp -o build/app
./build/app            # then type: 12 4
```

Run all acceptance tests (compiles, runs every test, compares with diff):

```bash
bash test.sh
```

## Example output

```
$ echo "12 4" | ./build/app
Current: 3 A
$ echo "12 0" | ./build/app
Invalid input
$ bash test.sh
All acceptance tests passed
```

## Tests
| Test | Input | Expected output |
|------|-------|-----------------|
| 1 | `12 4` | `Current: 3 A` |
| 2 | `12 0` | `Invalid input` |

GitHub Actions (`.github/workflows/cpp.yml`) runs `bash test.sh` on every push and pull request.

## Limitations
- Only the first two values are read; any extra input is ignored.
- Results are printed with the default `std::cout` precision (6 significant digits) and no rounding control.
- Units are fixed (volts and ohms); no prefixes such as kΩ or mV are understood.
- Negative voltages are accepted (they give a negative current), which is physically valid but not validated further.

## Debugging reflection
The trickiest part was the `if` condition. `std::cin >> volts >> ohms` returns the stream,
and the stream converts to `false` when a read fails, so `!(std::cin >> volts >> ohms)` catches
non-numeric input. The `|| ohms <= 0` part is only evaluated when both reads succeeded, which is
why `12 0` prints `Invalid input` instead of dividing by zero. When a test failed, `diff -u`
showed the exact character difference (for example a missing newline), which was faster than
reading the output by eye. Because `test.sh` uses `set -eu`, the first failing test stops the
script with a nonzero exit code, which is also what makes the GitHub Actions run turn red.
