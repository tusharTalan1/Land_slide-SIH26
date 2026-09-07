# Frontend Heatmap & Map Integration Guide

This guide clarifies how the frontend should pull map data to render both the District boundaries (GeoJSON) and the high-resolution Heatmap layer (Grid Predictions).

> **TL;DR:** 
> Do not use `GET /api/map/national` for your heatmap grid. That endpoint returns the 78 district boundaries.
> **Instead, use the new `GET /api/risk-data` endpoint to get the ~4600 heatmap grid points.**

---

## 1. District Boundaries (GeoJSON polygons)
Used to draw the static administrative boundaries of the 78 districts in the North-Eastern Region.

* **Endpoint:** `GET /api/map/national`
* **Returns:** A standard GeoJSON `FeatureCollection`
* **Features:** Array of Polygon/MultiPolygon features.
* **Usage:** Pass this directly to React Leaflet's `<GeoJSON />` component to draw the district borders.

**Example Response:**
```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "geometry": { "type": "Polygon", "coordinates": [...] },
      "properties": {
        "id": 1,
        "name": "Aizawl",
        "riskScore": 64.5,
        "riskLevel": "high"
      }
    }
  ]
}
```

---

## 2. High-Resolution Heatmap Layer (Grid points)
Used to draw the ~4600 detailed coordinate points predicted by the AIML pipeline. 

* **Endpoint:** `GET /api/risk-data`
* **Returns:** A flat JSON array of coordinate objects.
* **Format:** Every object represents one grid square with `latitude`, `longitude`, and `riskRating` (from 0 to 1).
* **Usage:** Iterate over this array and pass the `[latitude, longitude, intensity]` to `leaflet.heat` or `react-leaflet-heatmap-layer`.

**Example Response:**
```json
[
  {
    "id": 1,
    "latitude": 25.2,
    "longitude": 91.55,
    "riskRating": 0.1661,
    "computedAt": "2026-09-07T10:30:00.000Z"
  },
  {
    "id": 2,
    "latitude": 25.2,
    "longitude": 91.559951,
    "riskRating": 0.1964,
    "computedAt": "2026-09-07T10:30:00.000Z"
  }
]
```

---

## Example Implementation (React Leaflet)

Here is a pseudo-code example of how your map component should consume both endpoints:

```javascript
import React, { useEffect, useState } from 'react';
import { MapContainer, GeoJSON } from 'react-leaflet';
import HeatmapLayer from 'react-leaflet-heatmap-layer'; // Example library

function LandslideMap() {
  const [geoJsonData, setGeoJsonData] = useState(null);
  const [heatmapData, setHeatmapData] = useState([]);

  useEffect(() => {
    // 1. Fetch District Boundaries
    fetch('https://land-slide-sih26.onrender.com/api/map/national')
      .then(res => res.json())
      .then(data => setGeoJsonData(data));

    // 2. Fetch High-Res Grid Points
    fetch('https://land-slide-sih26.onrender.com/api/risk-data')
      .then(res => res.json())
      .then(data => {
        // Format for react-leaflet-heatmap-layer: [ [lat, lng, intensity], ... ]
        const formattedHeatmap = data.map(point => [
          point.latitude,
          point.longitude,
          point.riskRating * 100 // Scale intensity if required by the layer
        ]);
        setHeatmapData(formattedHeatmap);
      });
  }, []);

  return (
    <MapContainer center={[26.2, 92.9]} zoom={7}>
      
      {/* Renders the boundaries of districts */}
      {geoJsonData && <GeoJSON data={geoJsonData} />}

      {/* Renders the dense red/green heatmap blob over the terrain */}
      {heatmapData.length > 0 && (
        <HeatmapLayer
          points={heatmapData}
          longitudeExtractor={m => m[1]}
          latitudeExtractor={m => m[0]}
          intensityExtractor={m => m[2]}
        />
      )}

    </MapContainer>
  );
}
```
