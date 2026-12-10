<p align="center"><img src="docs/images/icon.png" width="96" alt=""></p>

<h1 align="center">AT5 Chart Maker</h1>

<p align="center">Make your own charts for <b>Simrad, Lowrance and B&amp;G</b> chartplotters, from depth contours, satellite pictures or bathymetric maps.<br>
Works anywhere in the world. Free and offline.</p>

<p align="center">
  <img alt="Version 1.5.0" src="https://img.shields.io/badge/version-1.5.0-0f766e">
  <img alt="Windows 10 and 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4?logo=windows&logoColor=white">
  <img alt="For Simrad, Lowrance and B&G MFDs" src="https://img.shields.io/badge/for-Simrad%20%C2%B7%20Lowrance%20%C2%B7%20B%26G%20MFDs-1f6feb">
  <img alt="GPL-3.0-only licence" src="https://img.shields.io/badge/licence-GPL--3.0--only-blue">
</p>

<p align="center"><img src="docs/images/14-depth-survey.png" width="820" alt="AT5 Chart Maker with a depth survey loaded: colours, colour depths, line depths and what to make"></p>

## What it does

- **Depth charts from contour lines.** 1 m, 5 m or any spacing, with or without depth areas. They come in a soft chart style: pale yellow land, a green drying strip, blue getting lighter with each contour, and white deep water. The colour edges sit exactly on the contour lines.
- **Satellite photos and coloured bathymetry.** These become the plotter's imagery / shaded-relief layer.
- **Bathymetry surveys on your sounder.** Open a depth GeoTIFF (for example from BathyPicker) and get a coloured, hillshaded depth picture, with contour lines on top if you like. You choose the colours, the depth range and the shading: see [Bathymetry charts on your sounder](#bathymetry-charts-on-your-sounder).
- **Satellite photo on the land.** Give a depth survey a satellite picture of the same area (BathyPicker saves one next to the depths) and the islands and shore show as the photo, with the depth colours on the water, in one picture layer.
- **Built-in world coastline.** Land is drawn and the water is coloured right up to the shore, with extra detail around Australia. It switches off by itself for lakes and dams.
- **Fast.** All of Australia's 5 m contours convert in about 15 minutes; a bay takes seconds.
- **Same `.at5` format as Insight Map Creator,** so plotters that read Insight Map Creator charts should read them (tried on one Simrad unit so far). You copy the files to an SD card.

> **Not for navigation.** These are home-made charts. Always carry official charts.

> **Before you use a chart on your plotter**
> - Back up your plotter's memory card and the charts already on it first.
> - Using these files on a plotter is at your own risk. They could upset the plotter or its charts.
> - AT5 Chart Maker is not made, approved or tested by Navico, Simrad, Lowrance or B&G.
> - It is free software with no warranty, to the extent the law allows. Your rights under the Australian Consumer Law are not affected.
> - Only convert depth data and pictures you have the right to use: not other people's paid charts, screenshots or exports of chart apps (Navionics, C-MAP, Garmin and others), licensed ENCs, or map imagery whose terms don't allow it.
> - Full terms: [seabathy.com/terms](https://seabathy.com/terms)

**New here?** The [how-to guide](https://seabathy.com/guide) shows the whole path in a few minutes: get a free depth file with BathyPicker, open it on your phone or PC, and put it on your chartplotter with AT5 Chart Maker.

## Download

1. Go to the **[Releases](../../releases)** page and download `AT5-Chart-Maker-1.5.0.zip`.
2. Unzip it anywhere and open the folder.
3. Double-click **`AT5 Chart Maker.exe`**.

You need Windows 10 or 11 (64-bit). The first time, Windows may say *"Windows protected your PC"*, because the program isn't signed by a big company. Click **More info**, then **Run anyway**.

## Make a chart in 4 steps

| | |
|---|---|
| **1. Choose your map.** Drag the file onto the window, or press Browse. The program works out what kind of map it is, and fills in where to save it and the chart's name. | <img src="docs/images/03-depth-chart.png" width="420"> |
| **2. Pick the look.** The defaults suit almost every file. Every setting has a **?**: hover for a hint, click for the full explanation. | <img src="docs/images/04-help.png" width="300"> |
| **3. Press Convert.** Progress shows on the right, and the button turns into **Stop** while it works. | <img src="docs/images/06-converting.png" width="420"> |
| **4. Copy the `.at5` files to the top of the SD card** (FAT32, 32 GB or smaller). On the plotter, choose **Lowrance / Insight** as the chart source. | <img src="docs/images/07-done.png" width="420"> |

The program also has a step-by-step guide built in (**How to use**, top right). The full guide with every setting explained is in **[docs/HOW-TO.md](docs/HOW-TO.md)**.

## What files work

| Your file | Becomes |
|---|---|
| **Vector MBTiles** (`.mbtiles` with contour lines and/or depth areas), for example made with QGIS, GDAL or tippecanoe, or downloaded survey data | A coloured depth chart: `Large.at5` (detail) + `Medium.at5` (zoomed-out overview) |
| **Depth GeoTIFF** (`.tif` of depths or heights, for example from BathyPicker or a survey download) | A coloured, shaded depth picture for the imagery layer, plus contour lines as a depth chart, or either one on its own (**Make**) |
| **Picture MBTiles** (jpg/png tiles), **GeoTIFF** (`.tif`), or **JPG/PNG with a world file** (`.jgw` / `.pgw`) | The plotter's imagery layer: `_3DTexture_16.at5`, `_3DTexture_32.at5` … |

Contour values can be depths (5, 10, 15) or heights (−5, −10, −15). It works out which on its own.

## Bathymetry charts on your sounder

<p align="center"><img src="docs/images/13-survey-both-layers.webp" width="720" alt="Hardy Reef made from one GeoTIFF: the shaded depth picture on the left, the contour chart on the right"></p>

Have a high-detail depth survey? Put it on your plotter. Open the GeoTIFF straight in AT5 Chart
Maker: for example one made with [BathyPicker](https://github.com/SeaBathy/BathyPicker) (10 m detail,
anywhere in Australian waters) or downloaded from a survey portal. It is recognised as a
**depth survey**, and you get two layers in one folder:

| | |
|---|---|
| **A coloured, shaded depth picture.** Pick the colours (Spectrum, Lagoon, Thermal, Chart blues or Grey), the depths the colours are spread over (**Colour depths**), and how strong the **hillshade** is (Off to 50x, on the same scale as the SeaBathy apps). A small range such as 0–30 m shows the reefs in fine detail; 0–2000 m shows the whole drop-off. The plotter shows it as its imagery / shaded-relief layer. | <img src="docs/images/11-depth-survey-picture.png" width="360" alt="A reef survey coloured by depth with hillshade"> |
| **Contour lines** every metre in the shallows (the default), at another spacing you pick, or at depths you list. Zoomed out, the plotter shows the lines every 5 m; the ones in between appear as you zoom in. The water between the lines gets a colour step at every line (Soft chart style), or the paper-chart bands. They're drawn into the picture, so they show with the photo overlay on, and also come as a depth chart with labels and coloured water for when it's off. | <img src="docs/images/12-depth-survey-contours.png" width="360" alt="Contour lines made from the same survey"> |

**Satellite photo on the land.** Put a satellite picture in **Satellite on land** (it fills in by itself when BathyPicker's `_satellite.tif` sits next to the depth file; dropping the picture on the window after the depth file puts it there too, and dropping just the picture opens the depth file beside it) and the land that stays dry shows as the photo: the mainland and islands of the built-in coastline, which follows about the high-water line, less any pixels that look like water in the photo itself (bays and wet beaches at the coastline's edge). Everything the tide covers (drying reef, banks, sand flats) keeps the depth colours, so the photo never spreads over the shallows. Where the survey has no depths (rivers, shores and islands it left out), the photo shows as it is, so there are no holes (`--land-gaps-clear` shows only its land there). The photo never reaches past the depth file: it stays inside the GeoTIFF's own rectangle, and when the GeoTIFF was reprojected (its data sits as a turned rectangle with empty corners), those empty corners stay clear too. Already have a depth GeoTIFF? BathyPicker's *Only the satellite picture* (or `--satellite-for <file>`) downloads the matching picture next to it.

**Land map.** BathyPicker 1.2.7 also saves `<name>_land.tif` beside the picture: land that stays dry, ground the tide covers and uncovers, and water, at about 10 m (Digital Earth Australia Intertidal in Australia, ESA WorldCover elsewhere). When it's there, AT5 uses it by itself: the photo shows only on its land, its tidal ground shows in the shallowest depth colour where the survey has no depths, and its water never gets the photo, however muddy the water looks. Survey gaps over its water stay clear. Where it has no answer, the coastline and the photo's colours decide as before. `--land-map <file>` picks another one, `--no-land-map` ignores it. The picture is cut to the survey: a bigger one is trimmed, a smaller one is used as far as it reaches. On the command line: `--land-picture <file>`; `--land-above 4` also puts the photo on ground 4 m or more above chart datum (sand cays the coastline misses; pick more than the tide range), and `--land-shallow 2` over water shallower than 2 m (clear-water reef tops). Both are off unless you ask. Use pictures whose terms allow it: EOX's Sentinel-2 cloudless is free for non-commercial use with its credit.

Ground the depth file puts above its zero level (drying reef, banks, sand flats) is drawn in the shallowest depth colour, with its shape shaded, like the rest of the seabed; `--drying-green` gives the charts' drying green instead, `--above-water-sand` the old sand colour, and `--hide-above-water` leaves it clear.

**Show what you want.** **Make** gives you both layers, the shaded picture only, or the contour chart only. **Colour depths** and **Line depths** are separate, so you can have contours from 0 to 150 m over a picture coloured for 0 to 50 m. Tick **Leave out water outside these depths** to leave the rest out of both: the plotter's own chart shows there instead.

The picture is made one step sharper than the survey itself, so zooming in on the plotter stays smooth; **Detail** sets it finer still (for example 1 m), with bigger files.

Both examples are Hardy Reef, off the Whitsundays (about 19.75°S 149.22°E), from a BathyPicker GeoTIFF. Most
GeoTIFFs work: longitude/latitude, Web Mercator, UTM / MGA zones and Australian Albers; 16-bit,
32-bit and 64-bit values; uncompressed, LZW, Deflate or PackBits; BigTIFF too.

**The other way, with GDAL:** you can still make the MBTiles yourself, for full control over the
colour ramp or a depth chart with the water coloured between the contours. Those MBTiles also
open in [SeaBathy](https://github.com/SeaBathy/seabathy-android) on your phone or PC.

<details>
<summary><b>How to make the MBTiles (GDAL commands)</b></summary>

| Depth chart from contours, water coloured between the lines | Coloured bathymetry picture with your own colour ramp |
|---|---|
| <img src="docs/images/10-bathymetry-chart.png" width="360" alt="A depth chart of Whitsunday and Hook Islands made from contours"> | <img src="docs/images/09-bathymetry-imagery.png" width="360" alt="The same area as a coloured bathymetry picture"> |

These use [GDAL](https://gdal.org), which comes free with QGIS and OSGeo4W (and BathyPicker
installs a copy). Depths below sea level are negative in IMAS and most surveys.

**Depth chart (contours):**

```bash
gdal_contour -a depth -fl -120 -100 -80 -60 -50 -40 -30 -25 -20 -15 -10 -5 -2 0 survey.tif contours.gpkg -nln contours
ogr2ogr -f MBTILES contours.mbtiles contours.gpkg -dsco MINZOOM=8 -dsco MAXZOOM=14
```

Open `contours.mbtiles` in AT5 Chart Maker; it is recognised as a depth chart. Pick your
contour levels to suit the area: closer together where it matters to you. On the command
line, add `--land auto` for the built-in coastline (the window does this by itself).

**Shaded-relief picture:** write a colour ramp file, `ramp.txt` (depth in metres, then red,
green, blue, alpha):

```text
nv 0 0 0 0
200 0 0 0 0
0.01 0 0 0 0
0 179 0 45
-3 255 59 48
-8 255 149 0
-14 255 224 0
-20 52 199 89
-26 0 200 180
-33 10 132 255
-45 27 42 107
-150 12 18 55
```

```bash
gdalwarp -t_srs EPSG:3857 -r bilinear survey.tif survey_3857.tif
gdaldem color-relief survey_3857.tif ramp.txt coloured.tif -alpha
gdal_translate -of MBTILES -co TILE_FORMAT=PNG coloured.tif bathymetry.mbtiles
gdaladdo -r average bathymetry.mbtiles 2 4 8 16 32
```

Open `bathymetry.mbtiles` in AT5 Chart Maker; it is recognised as a picture map. The same
two MBTiles files also open in [SeaBathy](https://github.com/SeaBathy/seabathy-android) on
your phone or PC.
</details>

## On the plotter

- **Chart source:** in the chart settings, choose **Lowrance / Insight** (not Navionics or C-MAP), or your chart's name.
- **Pictures** (satellite or depth pictures) are the plotter's photo / imagery layer. On **Simrad** (NSS, NSO, GO …): **Chart options → Photo overlay → Full**. *Land only* hides the picture over water. **Photo transparency** lets the chart show through the picture. On Lowrance and older units the setting is called **Imagery** or **Shaded relief**.
- **SD card:** FAT32, 32 GB or smaller. Newer units are reported to read bigger cards formatted NTFS; exFAT is reported not to work.
- **Keep the credits file:** next to the `.at5` files is `<name>_credits.txt`, listing who made the depths, satellite picture and coastline in the chart (from BathyPicker's `_sources.txt`, the GeoTIFF's Copyright tag or the MBTiles' attribution). The plotter doesn't need it. Send it along if you share a chart: the data's licences ask for the credits, and EOX's satellite picture is for non-commercial use only.
- **Copy the files, not a folder:** **Also put the name in the file names** is ticked by default, so every file carries the chart's name (`Whitsundays_Large.at5` …) and several charts can sit together at the top of the card. On the Simrad this was tested on, charts in their own folders on the card weren't found; named files at the top of the card were.
- **Nothing shows?** Check the chart source is Lowrance / Insight and the files are at the top of the card. Try a small chart first.

## Questions

**Does it send anything anywhere?** It works offline and sends nothing anywhere. Each chart file stores only its own file name, the date and the chart name. Pick a neutral chart name before sharing charts.

**Does it unlock paid charts?** No. It makes charts from your own files and maps only. It only opens charts marked unrestricted (the kind it makes); it never opens or unlocks paid, locked or encrypted charts.

**How was the format worked out?** From charts made with Navico's free Insight Map Creator, for interoperability; no Navico software or code is included. See [How the format was worked out](docs/TECHNICAL.md#how-the-format-was-worked-out).

**Which plotters?** Simrad, Lowrance and B&G units that read Insight / AT5 charts. The charts use Atlas version 12 with true-colour fills; units that don't support that may show different colours. Tested on a Simrad unit, where the charts load and show. Other models haven't been tried yet, so try a small chart on your own unit first.

**Can it run from the command line?** Yes. `program\sat2at5.exe` does everything the window does, for batch jobs. See **[docs/TECHNICAL.md](docs/TECHNICAL.md)**.

## Building from source

You need Visual Studio 2022 or its free Build Tools ("Desktop development with C++"), and Python 3 for the coastline data.

```bat
build.bat
python tools\fetch_coastlines.py
sh tools\make_package.sh
```

- **`build.bat`** makes `bin\sat2at5.exe` (the converter) and `bin\sat2at5_gui.exe` (the window program).
- **`fetch_coastlines.py`** downloads and packs the free coastlines (about 170 MB of downloads, once).
- **`make_package.sh`** builds the release folder and zip in `dist\`.

The code uses only what Windows already has: WIC for images, the built-in SQLite for MBTiles. There's nothing else to install.

## Credits and licences

- **Code:** GNU GPL-3.0-only ([LICENSE](LICENSE)): free to use, change and share; anyone who shares a copy or a changed version must keep it free and open source under the same licence.
- **Example pictures** of reefs on the central Great Barrier Reef use IMAS bathymetry: Flukes, E. (2026), *Multi-resolution bathymetry composite surface for Australian waters*, IMAS, [doi:10.25959/Y9VF-V723](https://doi.org/10.25959/Y9VF-V723), CC BY 4.0.
- **World coastline:** [GSHHG](https://www.soest.hawaii.edu/pwessel/gshhg/) 2.3.7, Wessel & Smith (University of Hawaii / NOAA), LGPL 3.
- **Australian coastline:** [GEODATA COAST 100K 2004](https://pid.geoscience.gov.au/dataset/ga/61395), © Commonwealth of Australia (Geoscience Australia), CC BY 4.0.
- **random() table:** 4.4BSD, © The Regents of the University of California, BSD 3-Clause.

Navico, Simrad, Lowrance, B&G, Insight, Navionics, Garmin and C-MAP are trademarks of their owners. AT5 Chart Maker is not affiliated with or endorsed by any of them; the names are used only to say which devices and formats it works with.

Also from SeaBathy: [SeaBathy for Android](https://github.com/SeaBathy/seabathy-android), [SeaBathy Desktop](https://github.com/SeaBathy/seabathy-desktop) and [BathyPicker](https://github.com/SeaBathy/BathyPicker).
