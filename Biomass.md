---
cover-image: https://www.esa.int/var/esa/storage/images/esa_multimedia/images/2023/02/biomass_satellite_over_forest/24725063-1-eng-GB/Biomass_satellite_over_forest_pillars.jpg
date: 2026-11-20
theme: biomass
tags: BIOMASS, P-band, SAR, Mangroves, Sundarbans, ScienceHub
official: false

---

# Biomass mission for water dynamics under forest <!--{ as="img" mode="hero" src="https://www.esa.int/var/esa/storage/images/esa_multimedia/images/2023/02/biomass_satellite_over_forest/24725063-1-eng-GB/Biomass_satellite_over_forest_pillars.jpg" }-->
#### <span style="color: white; font-size: 0.9em;">Authors: Inga Lammers¹, Emilian Tietze² and Niels Dedring¹</span><br><span style="color: white; font-size: 0.8em; font-weight: normal;">¹Ruhr University Bochum ²TU Wien</span>

##
*This story is based on results from the Science Hub Challenges organised and hosted by ESA's ESRIN Science Hub in **November 2026**. It was developed by a team from **Ruhr University Bochum** and **TU Wien**.*

##
<p align="center" style="margin: 40px 0;">
  <img src="https://raw.githubusercontent.com/ESA-eodashboards/eodashboard-narratives/cb063564046a2aa8df8d315372a12bc6a7fedad9/assets/JSiethoff/Ruhr-Universitaet-BochumLogoBlauscreenrgb-1795096537261.png" alt="Ruhr University Bochum" height="80" style="margin: 0 60px;"/>
  <img src="https://upload.wikimedia.org/wikipedia/commons/a/a1/TU_Wien-Logo.svg" alt="TU Wien" height="80" style="margin: 0 60px;"/>
</p>

## Challenge
The challenge involves observing hydrological processes like inundation and moisture in dense canopy layers. While traditional optical and shorter-wavelength SAR methods often struggle with such thick vegetation, the Biomass mission introduces P-band radar technology, which is specifically optimized for deeper penetration through complex biomass structures.

## Objective
Our objective is to leverage the unique capabilities of the Biomass mission's P-band radar to accurately quantify subsurface water dynamics. To validate these findings, we cross-reference our data with Sentinel-1 observations, allowing us to assess the performance advantages of P-band radar in forest-covered environments.
##### Guiding questions
- **What scatters, and how?** Polarimetric decompositions split the radar return into physical scattering mechanisms. Water under trees is expected to strengthen double-bounce scattering (trunk → smooth water surface → sensor). Exposed mud or a dry floor gives more surface scattering and less double-bounce.
- **Where does something change?** Interferometric coherence between the 3-day repeat acquisitions shows where the scene stays stable and where it decorrelates. Areas with low coherence under forest are candidates for changing water conditions; an area with high coherence is the stable reference.
- **Is the change linked to water?** The scattering components inside these areas are tracked over the seven dates and compared with the tide at each acquisition time. Sentinel-1 (C-band) is used as a contrast to show what a shorter wavelength sees over the same forest.


## Earth observations <!--{ as="eox-map" mode="tour" position="left" }-->

### <!--{ zoom=9 center=[89.355626,21.989834] layers='[{"type":"Tile","properties":{"id":"s2cloudless"},"source":{"type":"WMTSCapabilities","url":"https://tiles.maps.eox.at/wmts/1.0.0/WMTSCapabilities.xml","layer":"s2cloudless-2025_3857"}}]' animationOptions='{"duration":500}' }-->
#### Harinagar, Bangladesh
The Sundarbans region presents a complex hydrological landscape. SAR data allows us to observe water levels even beneath the dense canopy.

## Data and Methods
#### Dataset

| **Data name** | **Variable** | **Description** | **Region** | **Time range** | **Resolution** |
| --- | --- | --- | --- | --- | --- |
| [BIOMASS L1C](https://earth.esa.int/eogateway/missions/biomass/biomass-data) | Backscatter (HH, HV, VH, VV) | Fully polarimetric P-band SAR measurements | Sundarbans near Harinagar, Bangladesh | 25 Jul – 12 Aug 2026, every 3 days (7 acquisitions) | ~40 m after multilooking |
| [BIOMASS L2A](https://earth.esa.int/eogateway/missions/biomass/biomass-data) | Forest / non-forest mask | Forest mask from the L2A `annotation` folder, used to keep forest pixels only | Sundarbans near Harinagar, Bangladesh | 2026 | ~50 m grid (0.0005°) after regridding |
| [Copernicus Marine Global Ocean Physics Analysis and Forecast](https://data.marine.copernicus.eu/product/GLOBAL_ANALYSISFORECAST_PHY_001_024/description) | Total sea level | Hourly total sea level at the nearest valid cell to 21.6456° N, 89.5396° E | Sundarbans coast | 25 Jul – 12 Aug 2026 | Hourly |
| [Sentinel-1 SLC bursts](https://dataspace.copernicus.eu/data-collections/copernicus-sentinel-missions/sentinel-1) (Copernicus Data Space Ecosystem, openEO) | Coherence (VV) | C-band interferometric coherence for comparison with BIOMASS | Same areas of interest as the BIOMASS analysis | BIOMASS window ± 12 days | 6- or 12-day pairs, regridded to 0.0005° |

- **Sources**: BIOMASS L1C and L2A, Sentinel-1 SLC and Copernicus Marine sea level data.
- **Temporal coverage**: BIOMASS acquisitions every 3 days from 25 July to 12 August 2026, giving 7 SAR acquisitions.
- **Spatial resolution**: The raw data have an initial resolution of 39 m in azimuth and 6 m in range. After multilooking, the resolution is about 40 m per pixel.
- **Scene size**: The initial data file is 1,363 pixels wide and 3,425 pixels high.

#### Methodology workflow
Our methodology consists of seven main steps, starting with the reconstruction of the polarimetric SAR data and ending with the development of a potential wetness indicator:

1. Scattering matrix reconstruction
2. Polarimetric multilooking
3. Polarimetric visualization and decomposition
4. Temporal coherence analysis
5. Selection of areas of interest
6. Temporal pixel-wise decomposition of signal power
7. Copernicus sea-level comparison and wetness indicator

The results of each step are shown below.

## Results

##### 1. Scattering Matrix Reconstruction

The amplitude and phase information from the Biomass Level 1C measurement files are combined to reconstruct the complex scattering matrix:

<p align="center">
  <i>S</i><sub>pq</sub> = |<i>S</i><sub>pq</sub>| e<sup>j&phi;<sub>pq</sub></sup>
</p>

This matrix contains the complex scattering coefficients for the four polarimetric channels (HH, HV, VH and VV), preserving both amplitude and phase information.

##### 2. Polarimetric Multilooking

To reduce speckle and better characterize distributed targets such as mangrove forests, spatial averaging is applied to neighbouring pixels.

Two polarimetric matrices are generated:

- **Covariance Matrix (C3):** Calculated using the lexicographic target vector.
- **Coherency Matrix (T3):** Calculated using the Pauli target vector.

These matrices provide complementary representations of the polarimetric information and form the basis for the subsequent decomposition techniques.
<p align="center"><img src="https://raw.githubusercontent.com/ESA-eodashboards/eodashboard-narratives/8b9abbddd42a6edf2e39667f0a9de4b2ed1d9377/assets/TrufE400/PauliRGB1-1795104288425.png" alt="PauliRGB" width="400"/></p>
<div style="text-align: center;">Figure 1: Pauli RGB showing distribution of power</div>

##### 3. Polarimetric Visualization and Decomposition


 The Freeman-Durden method is applied to separate the signal into odd-bounce, double-bounce and volume scattering contributions. The Yamaguchi decomposition further refines this approach by adding a helix scattering component, which is essential for characterizing complex, non-symmetric forest structures where canopy orientation and geometric interaction create non-standard radar reflections.


These methods help to distinguish the radar responses associated with vegetation, water and the underlying surface.
<figure style="text-align: center;">
  <img src="https://raw.githubusercontent.com/ESA-eodashboards/eodashboard-narratives/b76e756fbf2baba7413b126be171ed058ad6820c/assets/TrufE400/20260725yamaguchinativelinear-1795097898110.png" alt="Polarimetric decomposition">
  <figcaption style="text-align: center;">Figure 2: Yamaguchi decomposition of the polarimetric signal.</figcaption>
</figure>

##### 4. Temporal Coherence Analysis

Temporal coherence is calculated for the seven SAR acquisitions (25 July–12 August 2026) using two approaches:

- **Consecutive comparison:** Each acquisition is compared with the following one to identify short-term changes.
- **Reference comparison:** All acquisitions are compared against the first timestamp to investigate changes relative to a common reference.

The resulting coherence maps reveal areas of different temporal stability.
<figure style="text-align: center;">
  <img src="https://raw.githubusercontent.com/ESA-eodashboards/eodashboard-narratives/2e3020c1d07c3edd9404fce8d847de862167cc25/assets/TrufE400/coherenceHHallpairs-1795096788920.png" alt="Coherence HH all pairs map">
  <figcaption style="text-align: center;">Figure 3: Coherence maps / Consecutive comparison.</figcaption>
</figure>
<figure style="text-align: center;">
  <img src="https://raw.githubusercontent.com/ESA-eodashboards/eodashboard-narratives/f1bb8d85076e7ed809af1e2beedb301218f5f735/assets/TrufE400/coherencemapsfirstHH-1795098249822.png" alt="Coherence maps">
  <figcaption style="text-align: center;">Figure 4: Coherence maps / Reference comparison.</figcaption>
</figure>


##### 5. Selected Areas
Three approaches are considered to find specific areas of interest: 
<ul>
  <li><strong>First:</strong> Mean of all pairs relative to the first image (t0→t1, t0→t2, …).</li>
  <li><strong>Consecutive:</strong> Mean of all image-to-image pairs (t0→t1, t1→t2, …).</li>
  <li><strong>All:</strong> Mean of every pair from both groups.</li>
</ul>
 A square is slid over the mean coherence (forest only). The 3 squares with the lowest coherence and 1 with the highest (a stable reference) are picked, without overlapping. A square is only allowed if at least VALUE TO CONFIRM WITH AUTHORS % of it is forest. Only the AOIs of the consecutive approach are saved as shapefiles and considered in the following steps.
 Within these chosen areas, the temporal evolution of the polarimetric scattering powers and decomposition parameters is analysed.

<figure style="text-align: center;">
  <img src="https://raw.githubusercontent.com/ESA-eodashboards/eodashboard-narratives/6e87bb45ca40b9a54f235289a5b8a44df3ecdec7/assets/TrufE400/coherenceaoisallapproachesHH-1795097272516.png" alt="AOI selection">
  <figcaption style="text-align: center;">Figure 5: AOIs selected based on different approaches.</figcaption>
</figure>
 A comparison with Sentinel-1 data is also created for the same timeframe consisting of 3 timestamps.
 
 
 
<figure style="text-align: center;">
  <img src="https://raw.githubusercontent.com/ESA-eodashboards/eodashboard-narratives/4a98bb695b5247bfbbef159500c64c6c21f1a1a8/assets/TrufE400/s1meancoherenceVVaois-1795101962784.png" alt="Sentinel-1 coherence mean map">
  <figcaption style="text-align: center;">Figure 6: Sentinel-1 coherence mean map over 3 time stamps.</figcaption>
</figure>

The objective is to identify which scattering contributions change most significantly throughout the observation period and how these changes relate to the underlying water conditions.

<figure style="text-align: center;">
  <img src="https://raw.githubusercontent.com/ESA-eodashboards/eodashboard-narratives/d48131c741352dc445ef2689fab7a479a24b987b/assets/TrufE400/yamaguchifractionsbarplotsmean-1795098645108.png" alt="Yamaguchi 4-component scattering fraction for AOI 3">
  <figcaption style="text-align: center;">Figure 7: Yamaguchi 4-component scattering fraction for AOI 3.</figcaption>
</figure>

##### 6. Temporal Pixel-wise Decomposition of Signal Power

<p>
To investigate tidal movement and its influence on radar backscatter, a pixel-wise decomposition of signal power was generated across the entire time series. This allows temporal changes in the individual scattering contributions to be tracked at each pixel, helping to identify areas where variations in water levels affect the radar response.
</p>

<p>
By examining the evolution of signal power over time, potential tidal-driven changes in scattering behaviour can be identified and compared with observed sea-level variations. This provides a basis for assessing the sensitivity of different scattering mechanisms to underlying water dynamics.
</p>

<figure style="text-align: center;">
  <img src="https://raw.githubusercontent.com/ESA-eodashboards/eodashboard-narratives/4ea7ae7d816f79a31d53d6f15da36cdf2744f833/assets/TrufE400/GIFCoherenceAOI1-1795101153710.gif" alt="Coherence map AOI 1">
  <figcaption style="text-align: center;">Figure 8: Coherence map HH of selected area (AOI 1) over time.</figcaption>
</figure>
<figure style="text-align: center;">
  <img src="https://raw.githubusercontent.com/ESA-eodashboards/eodashboard-narratives/ecb58e35a41a7a3346d5ce8cd74325c48256828c/assets/TrufE400/GIFCoherenceAOI2-1795101252570.gif" alt="Coherence map HH of selected area (AOI 2) over time.">
  <figcaption style="text-align: center;">Figure 9: Coherence map HH of selected area (AOI 2) over time.</figcaption>
</figure>
<figure style="text-align: center;">
  <img src="https://raw.githubusercontent.com/ESA-eodashboards/eodashboard-narratives/96211248334dd13d996af663169f2be38cbc5855/assets/TrufE400/GIFCoherenceVVAOI1-1795102201034.gif" alt="Coherence map VV of selected area (AOI 1)">
  <figcaption style="text-align: center;">Figure 10: Coherence map VV of selected area (AOI 1) over time.</figcaption>
</figure>
<figure style="text-align: center;">
  <img src="https://raw.githubusercontent.com/ESA-eodashboards/eodashboard-narratives/71d0bd29cba2eabffc763ec6ba1c5144c6f1a7b4/assets/TrufE400/GIFCoherenceVVAOI2-1795102397636.gif" alt="Coherence map VV of selected area (AOI 2)">
  <figcaption style="text-align: center;">Figure 11: Coherence map VV of selected area (AOI 2) over time.</figcaption>
</figure>
<figure style="text-align: center;">
  <img src="https://raw.githubusercontent.com/ESA-eodashboards/eodashboard-narratives/8facd38fa3dc2e8a1b15757f6ce198d546266ef3/assets/TrufE400/GIFYamaAOI1-1795101283727.gif" alt="Yamaguchi AOI 1">
  <figcaption style="text-align: center;">Figure 12: Yamaguchi 4-component scattering fraction (AOI 1) over time series.</figcaption>
</figure>
<figure style="text-align: center;">
  <img src="https://raw.githubusercontent.com/ESA-eodashboards/eodashboard-narratives/ed29a59e6ad400612a73d005ff6163f48368d6ce/assets/TrufE400/GIFYamaAOI2-1795101379791.gif" alt="Yamaguchi AOI 2">
  <figcaption style="text-align: center;">Figure 13: Yamaguchi 4-component scattering fraction (AOI 2) over time series.</figcaption>
</figure>



##### 7. Copernicus Sea-Level Comparison and Wetness Indicator

Finally, the temporal changes in the SAR-derived parameters are compared with marine sea-level measurements from the Copernicus Marine Service.

By investigating the relationship between sea-level variations and changes in the polarimetric scattering contributions, we aim to identify the radar parameter most sensitive to changing water conditions.

Based on this relationship, we explore the development of an empirical **wetness indicator** to investigate the potential of P-band SAR for monitoring water dynamics beneath mangrove forests.

<div style="display: flex; gap: 10px;">
  <figure style="flex: 1; text-align: center;">
    <img src="https://raw.githubusercontent.com/ESA-eodashboards/eodashboard-narratives/3f5087b6f60442a823ad2ea16146ceb5feb8a968/assets/TrufE400/sealevelabsolute3daybarplot-1795094689011.png" alt="Sea level changes" style="width: 100%; height: auto;">
    <div style="text-align: center;">Figure 14: Sea level changes over the observation period.</div>
  </figure>
  <figure style="flex: 1; text-align: center;">
    <img src="https://raw.githubusercontent.com/ESA-eodashboards/eodashboard-narratives/32db49dff656979627fcce84642779b24182a29a/assets/TrufE400/yamaguchi-power-aoi-3-1795099856008.png" alt="AOI 3 yamaguchi power" style="width: 100%; height: auto;">
    <div style="text-align: center;">Figure 15: Yamaguchi scattering power for AOI 3.</div>
  </figure>
</div>

## Conclusions
This study investigated the potential of ESA's Biomass P-band SAR data to observe water dynamics underneath a mangrove canopy in the Sundarbans near Harinagar, Bangladesh. Although no reliable wetness indicator could be identified, as no clear correlation was observed between sea-level variations and the Yamaguchi scattering components or total signal power, temporal changes in the radar signal were nevertheless detected.

Variations in signal power and scattering contributions were observed both at individual pixel level and when analysing mean values across selected areas of interest. This demonstrates the potential of P-band SAR to capture temporal variability within dense mangrove environments and highlights its promise for investigating hydrological processes beneath forest canopies.

However, further investigation is required to determine whether these observed changes can be directly attributed to tidal movement and to identify the scattering mechanisms most sensitive to changing water conditions. The results therefore represent a first step towards the development of a potential wetness indicator using P-band SAR data.

#### Limitations
Several limitations must be considered when interpreting the results of this study.

- **Limited temporal coverage:** The analysis is based on only seven acquisitions between 25 July and 12 August 2026. This limited number of observations restricts the ability to capture the full tidal cycle, assess temporal variability in detail, and identify consistent patterns in the radar response.
- **Sea-level data availability:** Sea-level measurements from the Copernicus Marine Service were available for offshore locations rather than directly within the mangrove forest. Consequently, these measurements may not accurately represent local water levels beneath the canopy, where tidal propagation can be influenced by channels, vegetation, and local hydrological conditions.
- **Temporal mismatch in sea-level measurements:** The available sea-level data were averaged over time because measurements corresponding to the exact acquisition times of the Biomass observations were not available. This may have obscured short-term tidal variations and reduced the ability to establish a direct relationship between sea level and radar scattering.
- **Lack of in-situ measurements:** Apart from the sea-level data, no ground-based measurements, such as water depth, soil moisture, or inundation observations, were available for validation. Therefore, the observed temporal changes in radar signal could not be directly linked to measured water conditions beneath the mangrove canopy.
- **Limited data maturity:** The Biomass mission and its data products are still in their early stages. Further calibration, validation, and characterization of the data may improve the reliability and interpretation of polarimetric measurements in complex forest environments.
- **Spatial resolution and mixed pixels:** With a multilooked resolution of approximately 40 m, individual pixels may contain a mixture of vegetation, water, soil, and other surface features. This can complicate the interpretation of scattering contributions and mask smaller-scale hydrological variations.

Overall, the results highlight the potential of Biomass P-band SAR for observing temporal changes in complex mangrove environments. However, longer time series, more precise sea-level data, and in-situ measurements will be necessary to better understand the relationship between radar scattering and water dynamics and to establish a reliable wetness indicator in the future.

## <!--{ as="div" }--> Open Science

| **Name** | **Type** | **Agency / Provider** | **Description / Usage** |
| --- | --- | --- | --- |
| **[BIOMASS L1C](https://earth.esa.int/eogateway/missions/biomass/biomass-data)** | Dataset | ESA | P-band fully polarimetric SAR (HH, HV, VH, VV) over the Sundarbans near Harinagar, Bangladesh: seven acquisitions every 3 days from 25 July to 12 August 2026. Used to reconstruct the scattering matrix and for the Pauli RGB, the Freeman-Durden and Yamaguchi decompositions and the temporal coherence analysis. |
| **[BIOMASS L2A forest / non-forest mask](https://earth.esa.int/eogateway/missions/biomass/biomass-data)** | Dataset | ESA | Forest mask from the L2A annotation folder, regridded to ~50 m (0.0005°). Used to keep forest pixels only when selecting the areas of interest. |
| **[Sentinel-1 SLC](https://dataspace.copernicus.eu/data-collections/copernicus-sentinel-missions/sentinel-1)** | Dataset | ESA / Copernicus | C-band VV interferometric coherence from 6- or 12-day pairs within ±12 days of the BIOMASS window. Used for comparison with BIOMASS P-band coherence over the same forest. |
| **[openEO on the Copernicus Data Space Ecosystem](https://dataspace.copernicus.eu/analyse/openeo)** | Data Access / Processing Platform | ESA / Copernicus | Used to access and process the Sentinel-1 SLC bursts. |
| **[Copernicus Marine Global Ocean Physics Analysis and Forecast (GLOBAL_ANALYSISFORECAST_PHY_001_024)](https://data.marine.copernicus.eu/product/GLOBAL_ANALYSISFORECAST_PHY_001_024/description)** | Dataset | Copernicus Marine Service | Hourly total sea level (dataset `cmems_mod_glo_phy_anfc_merged-sl_PT1H-i`) at the nearest valid cell to 21.6456° N, 89.5396° E, 25 July – 12 August 2026. Compared with the BIOMASS scattering components to test for a tidal signal. |
| **[Freeman-Durden decomposition](https://doi.org/10.1109/36.673687)** | Method | Freeman & Durden (1998) | Three-component decomposition separating the radar return into surface, double-bounce and volume scattering. |
| **[Yamaguchi decomposition](https://doi.org/10.1109/TGRS.2005.852084)** | Method | Yamaguchi et al. (2005) | Four-component decomposition adding helix scattering. Used to track scattering fractions and powers in each area of interest over time. |
| **[EOX Maps WMTS (s2cloudless 2025)](https://tiles.maps.eox.at/wmts/1.0.0/WMTSCapabilities.xml)** | Basemap / Mapping Service | EOX | Background layer for the interactive map tour of Harinagar, Bangladesh. |
| **[EO Dashboard](https://eodashboard.org)** | Platform / Web Tool | ESA, NASA, JAXA | Hosts the interactive map tour of the study area. |

#### Notebook
Access the notebook to reproduce the study workflow.
<iframe width="100%" height="600" src="https://esa-eodashboards.github.io/eodashboard-notebooks/notebooks/science-hub-challenge-november-2026/sciencehubchallengenov2026-notebook-team-biomass/" frameborder="0"></iframe>

#### References

1. Freeman, A., & Durden, S. L. (1998). A three-component scattering model for polarimetric SAR data. *IEEE Transactions on Geoscience and Remote Sensing*, 36(3), 963–973. https://doi.org/10.1109/36.673687
2. Yamaguchi, Y., Moriyama, T., Ishido, M., & Yamada, H. (2005). Four-component scattering model for polarimetric SAR image decomposition. *IEEE Transactions on Geoscience and Remote Sensing*, 43(8), 1699–1706. https://doi.org/10.1109/TGRS.2005.852084


### Contributors
Inga Lammers, Niels Dedring (Ruhr University Bochum) and Emilian Tietze (TU Wien)

*Hero image: © ESA.*
