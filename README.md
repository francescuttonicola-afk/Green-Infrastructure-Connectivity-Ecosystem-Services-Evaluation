# Green Infrastructure Connectivity Ecosystem Services Evaluation
Spatial assessment of green infrastructure, landscape naturalness and ecosystem services to design and optimize ecological corridors between the Torre and Cormor (Udine, NE Italy) using QGIS.

**Tech Stack & Data:** QGIS · GeoPackage · Kernel Density Estimation · AGEA Land Use · Copernicus Small Woody Features · FVG Regional Landscape Plan (Piano Paesaggistico Regionale, PPR)

---

## 1. Overview & Context
* **Context:** Group project developed for the Rural Territory Analysis and Planning course (MSc in Sustainable Sciences and Technologies for the Environment, University of Udine)
* **Study Area:** Peri-Urban and agricultural plain North of Udine (spanning Udine, Tavagnacco, Reana del Rojale, Povoletto), situated at the transition between the morainic amphiteater and the Friulian-Isonzo Upper Plain
* **Authors:** Nicola Francescutto, Roberta Pascolo, Elisa Pauletto, Alberto Targhetta

![Area of Interest](figures/01_AOI.jpg)

While the Friuli-Venezia Giulia Regional Landscape Plan (PPR) outlines a connectivity directive South of Udine, no ecological corridor is planned North of the city where the Cormor (West) and Torre (East) river core areas reach their minimum distance. Intensive agriculture, urban sprawl (~20% soil consumption), and linear infrastructure barriers severely fragment East-West ecological connectivity.  

---

## 2. Data & Spatial Workflow (QGIS)

### Land Use Classification & Naturalness Weighting
* Integrated multiple vector datasets clipped to the study area: **AGEA 2024 Land Use**, **Natural Permanent Meadows Inventory (FVG)**, **Copernicus Small Woody Features (2018)**, and **FVG Forest Inventory (2018)**
* Assigned ecological naturalness weights (0-5) based on habitat complexity, niche diversity and anthropogenic disturbance:
  * `0`: Sealed/ impervious surfaces (urban, roads, railways + 20m buffer)
  * `2`: Agricultural land
  * `3`: Small Woody Features (hedgerows, isolated trees)
  * `4`: Permanent natural meadows (*Prati stabili*)
  * `5`: Forests and riparian woodlands
* Validated polygon classification accuracy via stratified random point sampling (10 random points per class) against high-resolution satellite imagery

![Land Use in AOI](figures/02_landuse.jpg)

### Kernel Density Naturalness Mapping & Impervious Masking
* Generated a regular 20m sampling grid across non-core areas and computed a **weighted Kernel Density Estimation (KDE)** raster to identify continuous naturalness hotspots and stepping stones (values ranging from 0 to 130.85)
* Applied a **boolean raster mask** (`0`= impervious surfaces/infrastructure, `1`= permeable/natural land) via Raster Calculator to explicitly model anthropogenic barriers and fragmenting features

### Corridor Optimization & Ecosystem Services Quantification
* Re-routed and reshaped two baseline PPR Ecological corridors (Corridor A and Corridor B) to maximize overlap with high naturalness clusters while minimizing crossings over urban and major transport barriers
* Quantified three key Ecosystem Services (ES) across both original and optimized corridors using regional raster layers and the [Servizi Ecosistemici FVG](https://serviziecosistemicifvg.it) platform:
    * **Agricultural Land Use Potential** (*Potenzialità d'uso agricolo*)
    * **Vegetation Soil Erosion Protection** (*Fattore protettivo della erosione del suolo*)
    * **Carbon Sequestration Increment** (*Incremento di carbonio*)

![Kernel Density Naturalness map and rerouted corridors](figures/03_naturalness.jpg)

---

## 3. Key Findings & Comparison

### Naturalness Optimization (mean ± SD)
Re-aligning both corridors substantially increased internal ecological quality while reducing spatial heterogeneity (lower standard deviation):

| Corridor | Original Naturalness | Optimized Naturalness | Improvement |
| :--- | :---: | :---: | :---: |
| **Corridor A** | 35.08 ± 18.98 | **42.18 ± 15.98** | **+20.2%** (more homogeneous) |
| **Corridor B** | 32.38 ± 20.84 | **44.40 ± 15.85** | **+37.1%** (highest & most uniform) |

Naturalness has been quantified using the values of the pixels resulting from the weighted Kernel Density Estimation (ranging from 0 to 130.85)

### Ecosystem Services Performance (0-4 scale per ES; 0-11 total sum)

![Total ES map within corridors](figures/04_ecosystem_services_tot.jpg)

| Metric | Corridor A (Optimized) | Corridor B (Optimized) | Key Spatial Pattern |
| :--- | :---: | :---: | :--- |
| **Erosion Protection** | **2.84 ± 0.90** | 2.71 ± 0.80 | >60% of both corridors provide *High* erosion protection |
| **Agricultural Potential** | 1.89 ± 0.99 | **2.07 ± 0.99** | Reflects fertile alluvial soils (potential land-use conflict with conservation) |
| **Carbon Increment** | **0.30 ± 0.70** | 0.16 ± 0.49 | Low across both routes (>80% absence) due to scarce mature tree cover |
| **Total ES Sum (Original → Opt.)** | 4.96 ± 2.29 → **5.04 ± 1.68** | 4.49 ± 2.27 → **4.94 ± 1.33** | Both improved in mean value and spatial consistency |

---

## 4. Conclusions
* **Recommended Route (Corridor B):** Corridor B was selected as the optimal alternative. Although Corridor A shows a marginally higher total ES mean (5.04 vs. 4.94), Corridor B achieves the highest naturalness (44.40) and the lowest spatial variance across both naturalness and ecosystem services, ensuring a more continuous ecological matrix
* **Mitigating Linear Barriers:** Effective implementation requires wildlife underpasses beneath the fenced N-S railway line and small-fauna culverts along the SS13 "Pontebbana" road
* **Synergy with Regional Networks:** Integrating Corridor B into the FVG *Slow Mobility Network* (*Rete della Mobilità Lenta*) and agro-environmental buffer schemes (pesticide/fertilizer restrictions on adjacent farmland) would maximize multi-functional landscape benefits

---

## 5. References
* Balmford, A. (2021). Concentrating vs. spreading our footprint: how to meet humanity's needs at least cost to nature. *Journal of Zoology*, 315(2), 79–109.
* Costanza, R., et al. (2017). Twenty years of ecosystem services: How far have we come and how far do we still need to go? *Ecosystem Services*, 28, 1–16.
* Regione Autonoma Friuli-Venezia Giulia (2018). *Piano Paesaggistico Regionale (PPR) – Vademecum per l'individuazione della Rete Ecologica alla scala locale*.
* SNPA (2024). *Consumo di suolo, dinamiche territoriali e servizi ecosistemici – Edizione 2024*.

* [Servizi Ecosistemici FVG](https://serviziecosistemicifvg.it)

