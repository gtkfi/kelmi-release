<p align="center">
  <img src="kelmi-logo.png" width="220" alt="Kelmi logo">
</p>

<h1 align="center">Kelmi</h1>

<p align="center">
  <b><ins>Ke</ins>skisyvien <ins>l</ins>ämpökaivojen <ins>mi</ins>toitustyökalu</b><br>
  <b>A design tool for medium-deep borehole heat exchangers</b><br><br>
  Geological Survey of Finland (GTK)
</p>

<p align="center">
  Kelmi is available for both <b>Windows</b> and <b>Linux</b> operating systems.
</p>

<p align="center">
  <a href="https://github.com/gtkfi/kelmi-release/releases/latest">⬇&nbsp;Download the latest release&nbsp;⬇</a>
</p>

---

## What Kelmi does

Kelmi designs a single borehole heat exchanger (BHE) with a U-pipe or a coaxial pipe. A design normally needs a numerical simulation of the borehole and the surrounding ground, which takes time and expertise. Kelmi replaces that simulation with deep neural network models trained on detailed finite-element simulations. It therefore predicts the mean fluid temperature over 5 to 50 years of operation as soon as the inputs are entered.

Kelmi works in three modes:

| Mode | Question it answers |
|---|---|
| **Simulate Temperatures** | How does the fluid temperature develop for a given borehole and energy demand? |
| **Optimize Length** | How long must the borehole be to keep the minimum fluid temperature at a target? |
| **Estimate Potential** | How much annual energy can a given borehole deliver while keeping the minimum fluid temperature at the target? |

## Inputs and results

The user describes the borehole and pipe geometry, the pipe, grout and heat transfer fluid, the flow rate, the ground's thermal properties and conditions, and the annual energy with its monthly distribution. Kelmi includes presets for ground conditions, bedrock properties and fluids. They are representative regional or material averages, so site-specific values should replace them when they are known.

For each design, Kelmi shows:

- The fluid temperature over the whole period, with its minimum.
- A **confidence badge**, which tells how far the result can be trusted. A red badge means that the design lies outside the range of the training simulations, and it comes with a text line that gives the reason and what to change.
- **Design warnings** for designs that work but are questionable, for example laminar flow, a fluid temperature close to freezing or a high pressure drop.
- The Reynolds number and the pressure drop of the pipe.

A design can be saved as a `.kelmi` file. The results can be exported as a PDF or Word report, and the data as a spreadsheet. The user interface is available in English and Finnish.

## Getting started

1. Download the zip file for your system from the [latest release](https://github.com/gtkfi/kelmi-release/releases/latest): `win-x64` for Windows, `linux-x64` for Linux.
2. Extract it to any folder.
3. Run `Kelmi.exe` on Windows or `./Kelmi` on Linux.

Kelmi runs on 64-bit Windows and Linux and needs no installation: the .NET runtime is included in the executable. The first start takes longer than later ones, because Kelmi unpacks its libraries once. Because the file comes from the internet, Windows may ask for confirmation before the first start.

On Linux, Kelmi uses the desktop's X11 and font libraries, and the PDF report needs the Liberation fonts. On Debian and Ubuntu they are installed with
`sudo apt install libx11-6 libice6 libsm6 libfontconfig1 fonts-liberation`. Extract the zip file with `unzip`, which keeps the permission to run `Kelmi`. The Linux version has been tested on Ubuntu.

On the first start, Kelmi shows a disclaimer, which must be accepted before the program can be used. Settings and the last design are kept in `%LOCALAPPDATA%\Kelmi\` on Windows and in `~/.local/share/Kelmi/` on Linux. Deleting that folder returns Kelmi to its first-start state.

`CHANGELOG.txt` in the download lists the changes in each version and the known limitations of the models. Please read the limitations before relying on a result.

## Disclaimer

Kelmi is a preliminary design and estimation tool. Its results are estimates produced by neural network models, which approximate finite-element simulations and may deviate from them and from actual thermal performance, particularly near or outside the range of the training data. Kelmi does not replace detailed engineering analysis, a site-specific geological investigation or professional design. A design intended for implementation should be reviewed independently by a qualified professional. The full disclaimer is shown when Kelmi starts for the first time.

Third-party software included in Kelmi is listed, with its licences, in `THIRD_PARTY_NOTICES.txt` in the download.

---

<p align="center">
  Kelmi is developed by the Geological Survey of Finland (GTK)
</p>

<p align="center">
  The development of Kelmi was co-funded by<br>
  The European Union, Keski-Pohjanmaan liitto, Pohjois-Pohjanmaan liitto, Kymenlaakson liitto
</p>

<p align="center">
  <img src="funder-eu.png" height="90" alt="Co-funded by the European Union">
  &nbsp;
  <img src="funder-keski-pohjanmaa.png" height="90" alt="Keski-Pohjanmaan liitto">
  &nbsp;
  <img src="funder-pohjois-pohjanmaa.png" height="90" alt="Pohjois-Pohjanmaan liitto">
  &nbsp;
  <img src="funder-kymenlaakso.png" height="90" alt="Kymenlaakson liitto">
</p>
