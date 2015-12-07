Avalanches are endemic to mountain ranges around the world. Every season, avalanches cause fatalities and destruction. Avalanches are caused by a combination of weather, snow, and terrain conditions. While there are efforts across the US to forecast avalanche danger in certain regions, this is done on a small scale and requires an experienced avalanche forecaster, much like a meteorologist, that continually updates the avalanche danger, similar to the way the Forest Service updates the Fire Danger Scale. 

Terrain factors that influence the likelihood of a slide occurring include slope, aspect, curvature, and land cover. These variables are static and can be measured much less often than would be required to monitor snow or weather conditions. A model can be built that will create an "Avalanche Risk Scale" dependent on these terrain factors.

Three inputs are required for the model. Elevation Data, available from USGS, Land Classification Data, obtainable through the NLCD 2011 Dataset, and an area of interest, a simple ESRI shapefile. An output filepath must also be established.

Within the model, the elevation data and land classification data are clipped to the extent of the area of interest. The elevation data is used as an input for three tools: aspect, slope, and curvature, from which three layers are created: slope, aspect, and profile curvature. Then the four layers: slope, aspect, profile curvature, and land classification, are reclassified to utilize values that can be used within a map algebra equation. These values are representative of the likelihood of a slide occurring.

An output containing values between zero and three will be produced with a value of three being much more likely to slide than a value of zero. 

To create a tooolbox, download the PythonScript. Then using ArcCatalog create a toolbox in the same folder. Name the toolbox appropriately and then create four parameters. The first 3 are inputs and must be created in this order:
1) Elevation Data (Raster Layer)
2) Land Classification Data (Raster Layer)
3) Area of Interest (Shapefile)

Then a fourth parameter must be specified, the output. The output should be a raster layer and set to the direction of 'output'.
To run the tool, select the toolbox from within ArcMap Catalog function. Then input the data as necessary. 
