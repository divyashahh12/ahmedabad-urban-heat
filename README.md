# Surface heat and vegetation in Ahmedabad

On 3 May 2025, a Landsat 8 pixel on Sardar Patel Ring Road in Odhav registered **49°C**. A greener pixel near Singarva registered **42°C**. A third pixel in Paldi had a vegetation index close to the Odhav sample and a surface temperature of **43°C**.

| Site | Surface temperature | Vegetation index (NDVI) |
|---|---:|---:|
| A · Odhav Ring Road | 49°C | 0.205 |
| B · Near Singarva | 42°C | 0.647 |
| C · Paldi, near Parshwa Nagar Society Lane | 43°C | 0.182 |

The Odhav–Singarva comparison is consistent with a cooler, greener surface on this date. The Odhav–Paldi comparison shows why vegetation alone gives an incomplete explanation. The three locations were selected for comparison. The measurements represent individual daytime land-surface pixels. Estimating ward-wide temperatures, air temperatures or the cooling attributable to vegetation would require different data or sampling.

## Explore the observations

- [View the three sample locations on a map](data/sample-locations.geojson). GitHub can display the GeoJSON directly. Open a marker to see its measurements.
- [Download the measurements](data/landsat-samples.csv). Coordinates and temperatures use the precision displayed by Landsat Explorer. Rounded coordinates may identify a neighbouring pixel when entered again.
- [Read the map correction and source details](notes/map-provenance.md). The original Odhav-labelled exports came from a different location and a dynamic mosaic.

## Repeat the comparison

1. Open the [Odhav and Singarva scene](https://livingatlas.arcgis.com/landsatexplorer/#mode=find+a+scene&mainScene=2025-05-03%7CNDVI+Colorized+for+Visualization%7C9843682%7C&mapCenter=72.67386%2C23.02628%2C14.000) or the [Paldi scene](https://livingatlas.arcgis.com/landsatexplorer/#mode=find+a+scene&mainScene=2025-05-03%7CNDVI+Colorized+for+Visualization%7C9843682%7C&mapCenter=72.55537%2C23.01191%2C17.401).
2. In **Find a scene**, confirm **3 May 2025**, path **149**, row **044**, product `LC08_L2SP_149044_20250503_20250512_02_T1`. Toggle **NDVI Colorized** and **Surface Temp** while keeping the extent fixed.
3. Click a point to read its surface temperature and NDVI. Record the two values from the same popup. The reported differences use the whole-degree Celsius readings displayed by the viewer.

## Paldi map pair

| Vegetation index | Land surface temperature |
|---|---|
| ![Paldi NDVI around Manubhai Jodhani Marg and Parshwa Nagar Society Lane](maps/paldi-ndvi.png) | ![Paldi surface temperature over the same streets](maps/paldi-surface-temperature.png) |

The two images show the same street block. Read numerical values from the scene popup because the exported images omit the legends. The fixed-scene Odhav link above opens the corrected comparison area.

**Imagery and location credits.** Landsat 8 imagery from USGS and NASA, viewed through Esri Landsat Explorer. The Gujarat government lists the Odhav Ring Road reference location in row 30 of its Ahmedabad City table. [Location reference](https://gil.gujarat.gov.in/tendercms/TenderDocs/2023525134554520.pdf#page=2)
