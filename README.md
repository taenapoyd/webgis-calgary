# Calgary WebGIS Project

## Overview

This project is a web-based Geographic Information System (WebGIS) developed using **Leaflet.js** to visualize selected spatial data from Calgary, Canada. The application displays GeoJSON layers with interactive popups, multiple basemaps, legend, scale bar, and mouse coordinate tracking.

## Features

* Interactive web map using Leaflet.js
* Multiple basemap options:

  * OpenStreetMap
  * Satellite Imagery
  * Carto Light
* GeoJSON data visualization
* Popup attribute table for spatial features
* Clipping boundary display
* Dynamic legend
* Mouse coordinate tracker
* Scale bar
* Layer control panel

## Data Used

The project uses selected Calgary spatial datasets clipped to an Area of Interest (AOI) using bounding box:

* Education Facilities Dataset
* Clipping Boundary

## Technologies

* HTML, CSS, JavaScript
* Leaflet.js
* GeoJSON
* GitHub Pages / Vercel for Deployment

## Project Structure

```plaintext
webgis-calgary/
│
├── index.html
├── README.md
│
└── data/
    ├── calgary.geojson
    └── clipping_boundary.geojson
```

## Live Demo

WebGIS URL:
[https://webgis-calgary.vercel.app/]

## Repository

GitHub Repository:
[https://github.com/taenapoyd/webgis-calgary]

## Author

Created by: Naira Nafisah

## Notes

This project was developed for academic purposes as part of a WebGIS / GIS coursework assignment.
