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
  Beta targets: <b>Windows 11 x64</b> and <b>Ubuntu 24.04 x64 desktop</b>.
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
| **Optimize Length** | What borehole length meets the predicted minimum mean-fluid temperature target, under the search assumptions? |
| **Estimate Potential** | What annual extraction meets that predicted temperature target, under the search assumptions? |

## Inputs and results

The user describes the borehole and pipe geometry, the pipe, grout and heat transfer fluid, the flow rate, the ground's thermal properties and conditions, and the annual energy with its monthly distribution. Kelmi includes presets for ground conditions, bedrock properties and fluids. They are representative regional or material averages, so site-specific values should replace them when they are known.

For each design, Kelmi shows:

- The fluid temperature over the whole period, with its minimum.
- A **qualitative confidence badge**. A red applicability warning flags a model-support concern, which can reflect either a training-data selection criterion or elevated validation errors. The accompanying explanation identifies the reason.
- **Design warnings** about predicted temperatures, laminar flow or high pressure drop. These are separate from numerical feasibility and model applicability.
- The Reynolds number and the pressure drop of the pipe.

A design can be saved as a `.kelmi` file. The results can be exported as a PDF or Word report, and the data as a spreadsheet. The user interface is available in English and Finnish.

## Getting started

**Kelmi v1.1-beta · 14 December 2026 / 14.12.2026**

**Linux desktop testing / Linux-työpöydän testaus**

Linux testing uses automated checks and Ubuntu 24.04 under WSL2 with WSLg.
Testing on a native Ubuntu 24.04 desktop is still pending, including desktop
integration and launching from the file manager.

Linux-testaus perustuu automaattisiin tarkistuksiin ja Ubuntu 24.04:n
käyttöön WSL2-ympäristössä WSLg:n avulla. Testaus natiivilla Ubuntu 24.04
-työpöydällä on vielä kesken. Tämä koskee myös työpöytäintegraatiota
ja käynnistystä tiedostonhallinnasta.

**Report pagination / Raporttien sivutus**

Microsoft Word may split a confidence assessment across pages or leave a
page with only the header. Use PDF when stable pagination is important.

Microsoft Word voi jakaa luotettavuusarvion kahdelle sivulle tai jättää
sivulle pelkän ylätunnisteen. Käytä PDF-muotoa, kun sivutuksen on tärkeää
säilyä muuttumattomana.

Download the zip file for your system from the [latest release](https://github.com/gtkfi/kelmi-release/releases/latest): `win-x64` for Windows, `linux-x64` for Linux.
The beta targets Windows 11 x64 and Ubuntu 24.04 x64 desktop. The .NET runtime is included. Extract the complete ZIP to a new folder where your organisation permits applications to run. The first launch extracts native libraries and can take longer.

Windows 11 x64 requires the [Microsoft Visual C++ v14 Redistributable for x64](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170). If startup mentions MSVCP140, VCRUNTIME140 or an ONNX Runtime loading error, check the extraction and install or repair the [official x64 runtime](https://aka.ms/vc14/vc_redist.x64.exe) through your approved software channel. Restart if prompted and retry. Never fetch individual DLLs or disable application controls. Ask IT about a blocked executable.

Ubuntu 24.04 x64 desktop requires X11 or XWayland, font libraries and Liberation fonts for PDF export. Install the prerequisites through your package manager.

```bash
sudo apt install unzip libx11-6 libice6 libsm6 libfontconfig1 fonts-liberation
```

On Windows extract `Kelmi-1.1-beta-win-x64.zip` and start `Kelmi.exe` inside the extracted folder.
On Linux use `unzip Kelmi-1.1-beta-linux-x64.zip`, then run `./Kelmi-1.1-beta/Kelmi`.
If the file is not executable, verify the archive, extraction tool and filesystem permissions.

Film correction defaults to on for both geometries and is stored per user. Reopen projects using the same setting when comparing results. F7 is disabled in this release.

On the first start, Kelmi shows a disclaimer, which must be accepted before the program can be used. Settings and the last design are kept in `%LOCALAPPDATA%\Kelmi\` on Windows and in `~/.local/share/Kelmi/` on Linux. Keep a backup before changing any saved state.

`CHANGELOG.txt` in the download lists the changes in each version and the known limitations of the models. Please read the limitations before relying on a result.

## Scientific interpretation / Tulosten tieteellinen tulkinta

### English

Kelmi's confidence assessment is qualitative and does not represent a statistically calibrated error bound or probability of design success. If the predicted minimum mean-fluid temperature is at or above the specified target, the numerical temperature criterion is met. This does not demonstrate actual thermal performance. No engineering safety margin is added.

The −8 °C applicability screen uses the minimum of the raw surrogate mean-fluid temperature over all 50 years, including year-end samples and before any separate coaxial wall-film temperature correction. A prediction passing this screen may nevertheless correspond to a substantially colder reference simulation, particularly under demanding thermal or hydraulic conditions. Passing the screen does not establish membership in the original training domain.

The predicted mean-fluid temperature does not necessarily represent the coldest local fluid temperature. Consequently, the absence of a freezing warning does not guarantee that freezing cannot occur. Freezing points may also be unknown for custom fluids.

Designs with low confidence or applicability warnings should be verified using a suitable independent numerical calculation before final engineering decisions are made.

### Suomi

Kelmin luotettavuusarvio on laadullinen, eikä se kuvaa tilastollisesti kalibroitua ennustevirheen rajaa tai mitoituksen onnistumisen todennäköisyyttä. Kun ennustettu lämmönsiirtonesteen keskilämpötilan minimi on vähintään asetetun tavoitelämpötilan suuruinen, laskennallinen lämpötilakriteeri täyttyy. Tämä ei osoita todellista lämpöteknistä toimivuutta. Mitoitukseen ei lisätä suunnittelun turvamarginaalia.

−8 °C:n soveltuvuustarkistus perustuu neuroverkkomallin suoraan ennustaman lämmönsiirtonesteen keskilämpötilan minimiin koko 50 vuoden simulointijaksolla, mukaan lukien vuosien viimeiset näytteet, ennen mahdollista erillistä koaksiaaliporareiän seinämän kalvokorjausta. Tarkistuksen läpäisevää ennustetta vastaava numeerinen vertailusimulointi voi kuitenkin antaa huomattavasti alhaisemman lämpötilan erityisesti vaativissa termisissä tai hydraulisissa olosuhteissa. Tarkistuksen läpäisy ei osoita, että mitoitus kuuluu alkuperäisen opetusaineiston kattamaan alueeseen.

Ennustettu lämmönsiirtonesteen keskilämpötila ei välttämättä vastaa nesteen alhaisinta paikallista lämpötilaa. Jäätymisvaroituksen puuttuminen ei siten takaa, ettei jäätymistä voisi tapahtua. Käyttäjän määrittelemän lämmönsiirtonesteen jäätymispiste ei myöskään välttämättä ole tiedossa.

Matalan luotettavuusarvion tai soveltuvuusaluetta koskevan varoituksen saaneet mitoitustulokset tulee varmistaa soveltuvalla riippumattomalla numeerisella laskennalla ennen lopullisia suunnittelupäätöksiä.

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
