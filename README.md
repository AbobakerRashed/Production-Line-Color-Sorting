# Production Line Color Sorting

I programmed this line to start with raw material and end with lids and bases sorted by color. Robot arms handle the material at the CNC machines, which make the lids and bases. On the conveyor, vision sensors read each part's color and send a signal to the PLC. The PLC uses that signal to trigger the pneumatic pusher for the correct lane. A remover takes the part off the line at the end of the lane.

I wrote the PLC program in **Siemens TIA Portal V16** and tested the line in **Factory I/O**.

**PLC:** Siemens SIMATIC S7-1500, **CPU 1511-1 PN** (`6ES7511-1AK00-0AB0`).

## Factory I/O demo

The video shows the full process in Factory I/O.

[Download the Factory I/O demo (MP4)](https://github.com/AbobakerRashed/Production-Line-Color-Sorting/releases/download/factory-io-demo/Production-Sorting.mp4)

## How to open the project

1. Download [Production_Line_Color_Sorting_TIA_V16.zip](Production_Line_Color_Sorting_TIA_V16.zip).
2. Extract the entire ZIP.
3. Open `Produtction.ap16` in Siemens TIA Portal V16. Keep the other project files and folders alongside it.
