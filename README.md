<h1 align="center">Tektronix Tekscope - Oscilloscope Waveform Analysis and Measurement on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-f59e0b?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Tektronix Tekscope - waveform viewer, mixed-signal debug, oscilloscope measurement, WFM capture</i></p>

<p align="center"><img src="./assets/cover.png" alt="Tektronix Tekscope on Windows, reference page banner" width="100%"></p>

<h2 align="center">Open the Setup Guide</h2>

<p align="center">
  <a href="https://okanwilliams08.github.io/tektronix-tekscope/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Tektronix Tekscope

Tektronix Tekscope is a Windows desktop application from Tektronix for capturing, viewing, and analyzing oscilloscope waveforms and measurements. It opens saved acquisition files and live instrument data for mixed-signal board debug.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (21H2) | Windows 11 64-bit (23H2) |
| CPU | Dual-core x64, 2.0 GHz | Quad-core x64, 3.0 GHz or faster |
| RAM | 8 GB | 16 GB or more |
| GPU | DirectX 11 capable, 1 GB VRAM | Dedicated GPU, 4 GB VRAM |
| Storage | 2 GB free for install | SSD with 20 GB free for waveform files |
| Instrument link | USB 2.0 or LAN to supported scope | USB 3.0 or Gigabit LAN to 5/6 Series MSO |

## Recipes

### Recipe 1: Open a saved waveform file and add cursors

Load a previously captured acquisition and take voltage and timing readings.

1. Choose **File > Open** and select a `.wfm`, `.wfmx`, or `.isf` file from the dialog.
2. Drag a waveform from the plot list into the main graticule.
3. Click the **Cursors** button in the toolbar and pick **Vertical** or **Horizontal**.
4. Drag each cursor handle onto the edge you want to measure and read the delta in the cursor table.

**Gotcha:** Very large `.wfmx` files load asynchronously, so wait for the progress bar to finish before placing cursors or they snap to stale positions.

### Recipe 2: Capture live data from a connected oscilloscope
​
Pull a fresh acquisition from the scope into a new session.
​
1. Connect the scope over USB or LAN and confirm it appears under **Instrument > Connect**.
2. Select the instrument in the connection dialog and click **Connect**.
3. Open **Acquire > Single** to arm a single-sequence capture.
4. When the trigger fires, the waveform appears in the plot; use **File > Save As** to store it.

**Gotcha:** Changing vertical scale or time base on the scope front panel mid-capture can desynchronize the view until you reconnect.

### Recipe 3: Build a measurement set with statistics

Add automated amplitude and timing measurements and review their statistics.

1. Open the **Measurements** panel from the right sidebar.
2. Click **Add Measurement** and choose a type such as **Rise Time** or **Frequency**.
3. Assign the measurement to a specific channel or math trace.
4. Enable **Statistics** and let the acquisition run to populate min, max, and mean values.

**Gotcha:** Statistics reset whenever you change the source channel or the measurement gate, so record values before editing the setup.

### Recipe 4: Decode a serial bus and search the packet stream

Decode I2C, SPI, or UART traffic and jump to a specific packet.

1. Open the **Bus** panel and click **Add Bus**.
2. Pick the protocol, assign the clock and data channels, and set thresholds.
3. Click **Decode** to populate the packet table below the waveform.
4. Type a value or address into the **Search** field to filter and jump to matching packets.

**Gotcha:** Decoding depends on correct threshold levels, and a threshold set too close to a rail produces empty or garbage packet rows.

### Recipe 5: Create a math trace and apply a filter

Derive a new trace from acquired channels for deeper analysis.

1. Open the **Math** panel and click **Add Math Trace**.
2. Choose an operation such as **FFT**, **Integral**, or **Filter**.
3. Set the source channel and configure the operation parameters in the dialog.
4. Click **Apply** and style the resulting trace from the trace context menu.

**Gotcha:** FFT resolution follows the record length and sample rate of the source, so a short record gives coarse frequency bins.

### Recipe 6: Export measurement results and a screenshot

Produce a report-ready image and a CSV of measurement data.

1. Open **File > Export** and select **Screenshot** or **Data**.
2. For CSV output, tick the measurement columns you want included.
3. Set the destination folder and file name.
4. Click **Export** and confirm the file appears in the target directory.

**Gotcha:** Screenshot export captures only the visible viewport, so zoom to fit before exporting or traces get clipped.

## FAQ

### Which oscilloscope models can Tekscope connect to directly?

Tekscope connects to current Tektronix MSO and DPO families over USB or LAN, including 5 and 6 Series MSO instruments. Older models may require a saved file workflow instead of a live link.

### Can Tekscope open files from other vendors' oscilloscopes?

Native support centers on Tektronix formats such as `.wfm`, `.wfmx`, and `.isf`. Third-party formats generally need conversion to a supported type before import.

### Does Tekscope support protocol decoding for buses other than I2C, SPI, and UART?

Additional decoders depend on the installed options and license tier. Check the **Bus > Add Bus** list in your build to see which protocols are enabled.
​
### How large a waveform file can Tekscope handle?

Multi-gigabyte `.wfmx` captures are supported, but opening them depends on free RAM and disk speed. Close other sessions before loading very large records.

## Notes

Tektronix Tekscope is a product of Tektronix, Inc. Tektronix and Tekscope are trademarks of their respective owner. Feature availability and file format support vary by software version and instrument model.

<!-- m:2da63fb546 -->

