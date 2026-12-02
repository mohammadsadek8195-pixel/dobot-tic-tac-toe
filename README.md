# Dobot Tic-Tac-Toe

A robotics project combining minimax game logic, a Tkinter board interface and pick-and-place commands for a Dobot Magician. An Arduino sketch contains the related infrared sensor experiment.

## Start with the virtual version

```bash
python virtual_game.py
```

The virtual version prints pick-and-place steps without opening a robot connection. It needs Python 3 and Tkinter.

## Hardware files

- `hardware_game.py`: Dobot connection, GUI, minimax and suction pick-and-place sequences.
- `arduino/ir_code_arduino/ir_code_arduino.ino`: nine sensor inputs, A0 through A8, streamed at 9600 baud.

Install the Python hardware dependencies with `pip install -r requirements.txt`. Before running `hardware_game.py`, configure its serial port and board, cube and clearance coordinates for the physical setup. It opens the robot connection at startup.

## Integration status

The Arduino sensing experiment is separate from the selected game entry points. Its timing and protocol need reconciliation before an integrated sensor-driven game. The archived motion setup has four robot cubes; a complete game can require a fifth. Hardware operation and GUI behaviour have not been retested during this cleanup.
