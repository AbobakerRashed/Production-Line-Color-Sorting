# Production Line Color Sorting

I programmed this automated production line in **Siemens TIA Portal V16** and simulated it in **Factory I/O**. The PLC coordinates the robot arms, production cells, and conveyors. Vision sensors identify the color of parts on the outfeed so they can be routed to the corresponding lanes.

**PLC:** Siemens SIMATIC S7-1500, **CPU 1511-1 PN** (`6ES7511-1AK00-0AB0`).

## Factory I/O demo

The recording follows the line from robotic part handling at the production cells to color detection and diversion at the conveyor exits. It also shows the ladder logic being monitored in TIA Portal near the end.

[Download the Factory I/O demo (MP4)](https://github.com/AbobakerRashed/Production-Line-Color-Sorting/releases/download/factory-io-demo/Production-Sorting.mp4)

## How to open the project

1. Download [Production_Line_Color_Sorting_TIA_V16.zip](Production_Line_Color_Sorting_TIA_V16.zip).
2. Extract the entire ZIP.
3. Open `Produtction.ap16` in Siemens TIA Portal V16. Keep the other project files and folders alongside it.
