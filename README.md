# ⚡ Indonesia Energy Atlas: Power Plants & Capacity
**#30DayMapChallenge 2026 • Day 12: Power**

An interactive WebGIS dashboard exploring the spatial distribution of power plants and installed electricity capacity (MW) across Indonesia's 38 provinces.

🔗 **Live Dashboard:** [https://anddewii.github.io/Indonesia-Energy-Atlas/](https://anddewii.github.io/Indonesia-Energy-Atlas/)  
📂 **Repository:** [https://github.com/anddewii/Indonesia-Energy-Atlas](https://github.com/anddewii/Indonesia-Energy-Atlas)

---

## ✨ Key Features

* **Interactive Spatial Filtering:** Click any province polygon on the map—or use the dropdown menus—to zoom into a specific region and dynamically recalculate installed capacity (MW) and power plant counts.
* **Energy Source Breakdown:** Filter the map and KPIs by primary fuel type (*Coal, Gas, Hydro, Geothermal, Oil, Solar, Wind, Biomass, Waste*). Both the fuel pills and the horizontal bar chart are clickable for two-way filtering.
* **Top 10 & Low 10 Provincial Ranking:** Compare the highest and lowest capacity provinces using the interactive toggle chart, which updates automatically based on the selected energy source.
* **Proportional Symbology & Popups:** Power plant markers scale proportionally to their installed capacity (MW) and display plant details (name, primary fuel, capacity, province, and owner) on click.
* **Multi-Basemap Switcher:** Switch between keyless basemaps via the compact layer icon in the top-right corner (**Esri Satellite Imagery** as default, Topographic Map, OpenStreetMap Standard, and Light Gray Canvas).

---

## 🛠️ Tech Stack & Workflow

* **Data Engineering & ETL (Google Colab / Python):**
  * `pandas` & `geopandas` for online data ingestion, coordinate validation, polygon simplification, and point-in-polygon spatial joins.
  * Self-contained pipeline storing processed datasets directly to Google Drive and embedding them into a standalone web application.
* **WebGIS Frontend:**
  * **Leaflet.js** for interactive mapping, vector layers, and custom basemap controls.
  * **Chart.js** for responsive, clickable analytical charts.
  * Pure **HTML5, CSS3, and Vanilla JavaScript** (deployed via GitHub Pages).

---

## 📊 Data Sources

* **Power Plant Data:** [WRI Global Power Plant Database](https://github.com/wri/global-power-plant-database) (World Resources Institute).
* **Administrative Boundaries:** Indonesia 38 Provinces GeoJSON.
* **Basemaps:** Esri World Imagery, Esri World Topo Map, Esri Light Gray Canvas, and OpenStreetMap.

---

## 🚀 Running Locally

1. Clone this repository:
   ```bash
   git clone [https://github.com/anddewii/Indonesia-Energy-Atlas.git](https://github.com/anddewii/Indonesia-Energy-Atlas.git)
2. Open the project folder in Visual Studio Code.
3. pen index.html using the Live Server extension (Alt + L, Alt + O on Windows/Linux or Cmd + L, Cmd + O on macOS).
   ```bash
   git clone [https://github.com/anddewii/Indonesia-Energy-Atlas.git](https://github.com/anddewii/Indonesia-Energy-Atlas.git)
