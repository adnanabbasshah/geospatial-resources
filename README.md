# Geospatial resources

67 repositories on GIS, remote sensing and GeoAI that I find useful, with a short note on what each one is for. They belong to their authors, and each link opens the original.

Press Ctrl + F to search, for example `flood`, `drought` or `Sentinel-2`.

## Topics

- [Land cover and crops](#land-cover-and-crops) (14)
- [Floods, water and coast](#floods-water-and-coast) (7)
- [Fire and smoke](#fire-and-smoke) (4)
- [Buildings, earthquakes and landslides](#buildings-earthquakes-and-landslides) (6)
- [Drought, heat, climate and cities](#drought-heat-climate-and-cities) (9)
- [Vegetation, soil and biodiversity](#vegetation-soil-and-biodiversity) (6)
- [Deep learning and time series](#deep-learning-and-time-series) (7)
- [Earth Engine and data](#earth-engine-and-data) (6)
- [Courses and personal pages](#courses-and-personal-pages) (8)

## Land cover and crops

### Mastering GeoAI

Notebooks that go with an ebook on computer vision and deep learning for satellite and drone images. Good for learning pixel classification and neural networks step by step.

[github.com/joaootavio007/Awesome_GeoAI](https://github.com/joaootavio007/Awesome_GeoAI)

### LULC classification with deep learning

A guide to land use and land cover classification with deep learning on satellite data. It goes with a YouTube tutorial series.

[github.com/BEEILAB/LULC-Classification-Using-Deep-learning](https://github.com/BEEILAB/LULC-Classification-Using-Deep-learning)

### LULC of the UAE

Deep learning segmentation of land use and land cover in the UAE from Sentinel-2 surface reflectance.

[github.com/OfficialAC18/LULC_UAE_DL](https://github.com/OfficialAC18/LULC_UAE_DL)

### LULC datasets

A list of datasets and code for land use and land cover work. Start here when you need training data.

[github.com/r-wenger/land-use-land-cover-datasets](https://github.com/r-wenger/land-use-land-cover-datasets)

### EuroSAT

A well known labelled Sentinel-2 dataset for land use and land cover classification. Useful for training and testing a first model.

[github.com/phelber/EuroSAT](https://github.com/phelber/EuroSAT)

### Landsat classification with a CNN

Scripts that classify mid-resolution Landsat images with a convolutional neural network. They follow a three-part Medium post.

[github.com/PratyushTripathy/Landsat-Classification-Using-Convolution-Neural-Network](https://github.com/PratyushTripathy/Landsat-Classification-Using-Convolution-Neural-Network)

### Sentinel-2 classification in R

A tutorial for pixel based classification of Sentinel-2 images with a deep neural network, using keras in R.

[github.com/JonathanVSV/Satellite-Images-Classification-with-Keras-R](https://github.com/JonathanVSV/Satellite-Images-Classification-with-Keras-R)

### OpenLand

An R package to measure and draw land use change over time. It checks the maps, computes change metrics and makes the plots.

[github.com/reginalexavier/OpenLand](https://github.com/reginalexavier/OpenLand)

### sankee

Draws interactive Sankey plots of how land classes change over time in Google Earth Engine.

[github.com/aazuspan/sankee](https://github.com/aazuspan/sankee)

### BreizhCrops

A satellite time series dataset for crop type mapping, with a Python package and a Colab tutorial.

[github.com/dl4sits/BreizhCrops](https://github.com/dl4sits/BreizhCrops)

### Crop yield prediction

A simple machine learning project in Python that predicts crop yield.

[github.com/611noorsaeed/Crop-Yield-Prediction-Using-Machin-Learning-Python](https://github.com/611noorsaeed/Crop-Yield-Prediction-Using-Machin-Learning-Python)

### Sugarcane yield in São Paulo

Time series of sugarcane productivity in São Paulo State, studied with panel data analysis and machine learning.

[github.com/neli12/time-series-productivity-sp](https://github.com/neli12/time-series-productivity-sp)

### Seaweed classification

A Random Forest that maps seaweed species from drone multispectral images, elevation and field samples.

[github.com/swcoughlan/seaweed-classification](https://github.com/swcoughlan/seaweed-classification)

### Wetland classification, 3DGAN-ViT

Paper code that joins a generative adversarial network with a vision transformer to classify wetlands when there are few training samples.

[github.com/aj1365/3DGAN-ViT](https://github.com/aj1365/3DGAN-ViT)

## Floods, water and coast

### HYDRAFloods

A Python application that downloads, processes and delivers surface water maps from remote sensing data.

[github.com/Servir-Mekong/hydra-floods](https://github.com/Servir-Mekong/hydra-floods)

### Global Flood Database

Code and supporting data behind the Global Flood Database and its paper in Nature on people exposed to floods.

[github.com/bigasmountain/MODIS_GlobalFloodDatabase](https://github.com/bigasmountain/MODIS_GlobalFloodDatabase)

### Water quality in Earth Engine

Google Earth Engine scripts to assess the quality of inland water from Sentinel-2 and Landsat 8.

[github.com/SERVIR/water-quality-gee](https://github.com/SERVIR/water-quality-gee)

### Water indices on Sentinel-2

Python examples that find water in Sentinel-2A images with spectral indices, using rasterio, GDAL and geopandas.

[github.com/Chintan2108/Water-Based-Indices-on-Sentinel-2A-Images-using-Python](https://github.com/Chintan2108/Water-Based-Indices-on-Sentinel-2A-Images-using-Python)

### SWAT-SF

A SWAT based model of water and soil salinity at the scale of a watershed.

[github.com/m1s1m/SWAT-SF](https://github.com/m1s1m/SWAT-SF)

### CoastSat

A Python toolkit that gives the shoreline position of any coast in the world from about 40 years of satellite images.

[github.com/kvos/CoastSat](https://github.com/kvos/CoastSat)

### QSCAT

A QGIS plugin for shoreline change analysis, similar in idea to DSAS.

[github.com/qscat/qscat](https://github.com/qscat/qscat)

## Fire and smoke

### HMS Smoke Explorer

Shows the smoke and fire products of NOAA's Hazard Mapping System, together with aerosol data and GOES images.

[github.com/tianjialiu/HMS-Smoke](https://github.com/tianjialiu/HMS-Smoke)

### Australian wildfires

Paper code that studies what drives wildfires in Australia with machine learning in Google Earth Engine.

[github.com/sulova/AustraliaFires](https://github.com/sulova/AustraliaFires)

### Burned area with Sentinel-1

Unsupervised mapping of burned area in Greece with radar in Google Earth Engine, and the effect of rain on the result.

[github.com/palubad/S1BAM-IGARSS-2023](https://github.com/palubad/S1BAM-IGARSS-2023)

### Wildfire dashboard

A small wildfire dashboard made with Streamlit and Folium. A simple example of a map app in Python.

[github.com/parindapannoon/Streamlit_dashboardwildfire](https://github.com/parindapannoon/Streamlit_dashboardwildfire)

## Buildings, earthquakes and landslides

### xView2, first place

The winning solution of the xView2 challenge, which finds buildings and grades their damage from satellite images.

[github.com/vdurnov/xview2_1st_place_solution](https://github.com/vdurnov/xview2_1st_place_solution)

### ChangeOS

Building damage assessment after disasters with deep object based change detection. Official code of the 2021 paper.

[github.com/Z-Zheng/ChangeOS](https://github.com/Z-Zheng/ChangeOS)

### Earthquake damage detection

Finds buildings in satellite images and gives each one a damage class.

[github.com/JaneKravchenko/EarthquakeDamageDetection](https://github.com/JaneKravchenko/EarthquakeDamageDetection)

### Building damage reporter

A simple web map where people can report damage to a building after a storm or another disaster.

[github.com/bmcbride/building-damage-reporter](https://github.com/bmcbride/building-damage-reporter)

### STGEE

A Random Forest susceptibility tool for Google Earth Engine. It calibrates, tests and predicts for the area you choose.

[github.com/shakyaanice/STGEE](https://github.com/shakyaanice/STGEE)

### Threshold and segmentation toolbox

An ArcGIS tool that takes an NDVI change map, a height model and a photo from after the event, removes flat and unchanged areas, and segments the rest.

[github.com/sabrinanicc/ls_thresholdandsegmentation](https://github.com/sabrinanicc/ls_thresholdandsegmentation)

## Drought, heat, climate and cities

### ml_drought

A full machine learning pipeline for climate science, made to predict and understand drought.

[github.com/ECMWFCode4Earth/ml_drought](https://github.com/ECMWFCode4Earth/ml_drought)

### Drought analysis

A student project from Uppsala University on how vegetation responds to drought, in Google Earth Engine.

[github.com/fsn1995/Drought-Analysis](https://github.com/fsn1995/Drought-Analysis)

### TVDI

An Earth Engine function for the Temperature Vegetation Dryness Index.

[github.com/luanabeckerdaluz/TVDIalgorithm](https://github.com/luanabeckerdaluz/TVDIalgorithm)

### Landsat land surface temperature

Earth Engine code that computes land surface temperature from the Landsat satellites.

[github.com/sofiaermida/Landsat_SMW_LST](https://github.com/sofiaermida/Landsat_SMW_LST)

### CMIP6 model ranking

Ranks CMIP6 climate models by how well they agree with ERA5, for regions of Russia.

[github.com/makboard/Scenarios](https://github.com/makboard/Scenarios)

### Local Climate Zones of the US

Scripts that map Local Climate Zones for the continental US from 1986 to 2020 with a contextual Random Forest.

[github.com/QiMengEnv/CONUS_Longitudinal_LCZ](https://github.com/QiMengEnv/CONUS_Longitudinal_LCZ)

### Urban growth and rainfall

Studies how the future growth of Mexico City may change where the rain falls.

[github.com/sostenibilidad-unam/urban-growth-rainfall](https://github.com/sostenibilidad-unam/urban-growth-rainfall)

### Air quality of Chinese cities

Python scrapers and air quality index data for major cities in China.

[github.com/Geoyi/china-cities-air-quality](https://github.com/Geoyi/china-cities-air-quality)

### Glacier mapping

Computer vision that outlines clean ice and debris covered glaciers in the Hindu Kush Himalaya from satellite images.

[github.com/krisrs1128/glacier_mapping](https://github.com/krisrs1128/glacier_mapping)

## Vegetation, soil and biodiversity

### Awesome Spectral Indices

A ready to use list of spectral indices with their formulas and bands. There is also a Python package, spyndex.

[github.com/awesome-spectral-indices/awesome-spectral-indices](https://github.com/awesome-spectral-indices/awesome-spectral-indices)

### NPP

An Earth Engine function for Net Primary Productivity.

[github.com/luanabeckerdaluz/NPPalgorithm](https://github.com/luanabeckerdaluz/NPPalgorithm)

### ESVIA

A NASA DEVELOP tool that runs NDVI change detection on Landsat to compare past and present plant health.

[github.com/NASA-DEVELOP/ESVIA](https://github.com/NASA-DEVELOP/ESVIA)

### Rao's Q in Earth Engine

A notebook that computes the Rao's Q diversity index with Earth Engine data.

[github.com/rafaelatiengo/Raoq_GEE](https://github.com/rafaelatiengo/Raoq_GEE)

### spectralrao-monitoring

A Python function that computes the Rao's Q index from one or more rasters and saves it as a GeoTIFF.

[github.com/AndreaTassi23/spectralrao-monitoring](https://github.com/AndreaTassi23/spectralrao-monitoring)

### Soil carbon at Rothamsted

Analysis of soil carbon data from the North Wyke platform in the UK, with Sentinel and Landsat data.

[github.com/neli12/project-carbon-RR](https://github.com/neli12/project-carbon-RR)

## Deep learning and time series

### Deep learning techniques

A very complete overview of deep learning for satellite and aerial images, sorted by task. The best first place to look for a method.

[github.com/satellite-image-deep-learning/techniques](https://github.com/satellite-image-deep-learning/techniques)

### Remote sensing foundation models

Papers, datasets, benchmarks, code and weights of foundation models for remote sensing.

[github.com/jeffaudi/Awesome-Remote-Sensing-Foundation-Models](https://github.com/jeffaudi/Awesome-Remote-Sensing-Foundation-Models)

### Deep learning for Earth observation

Course material that explains convolutional networks and how to prepare training data from satellite images.

[github.com/japhethkimeu/deep-learning-for-earth-observation](https://github.com/japhethkimeu/deep-learning-for-earth-observation)

### Earth Engine and TensorFlow

Example notebooks that use TensorFlow deep learning together with Earth Engine.

[github.com/JonathanVSV/ee-tensorflow-notebooks](https://github.com/JonathanVSV/ee-tensorflow-notebooks)

### Machine learning in geospatial data

Notebooks on KNN, regression, k-means, Random Forest and how to prepare a satellite image dataset.

[github.com/iamtekson/geospatial-machine-learning](https://github.com/iamtekson/geospatial-machine-learning)

### Time series ensembles

Paper code for classifying time series with groups of deep neural networks.

[github.com/hfawaz/ijcnn19ensemble](https://github.com/hfawaz/ijcnn19ensemble)

### MiniSom

A small and simple Python library for Self Organizing Maps, a neural network that groups complex data.

[github.com/JustGlowing/minisom](https://github.com/JustGlowing/minisom)

## Earth Engine and data

### Earth Engine Community

Tutorials written by Earth Engine users and maintained with Google.

[github.com/google/earthengine-community](https://github.com/google/earthengine-community)

### EarthEngine scripts

Scripts and snippets ready to paste in the Earth Engine Code Editor.

[github.com/kr-stn/EarthEngine_scripts](https://github.com/kr-stn/EarthEngine_scripts)

### Satellite time series extractor

An interactive Python tool that downloads time series from the sensors in the Earth Engine catalogue.

[github.com/Chintan2108/Satellite-Timeseries-Extractor-Tool](https://github.com/Chintan2108/Satellite-Timeseries-Extractor-Tool)

### AI for Earth Data Sets

Notes and example notebooks for the environmental datasets that Microsoft hosts on Azure.

[github.com/microsoft/AIforEarthDataSets](https://github.com/microsoft/AIforEarthDataSets)

### GeoResource Collection

A list of open data and tools for earth science, such as weather stations, climate and satellite data.

[github.com/fsn1995/GeoResource-Collection](https://github.com/fsn1995/GeoResource-Collection)

### Open Sustainable Technology

A directory of open source projects on climate, energy, biodiversity and natural resources.

[github.com/protontypes/open-sustainable-technology](https://github.com/protontypes/open-sustainable-technology)

## Courses and personal pages

### Python for GIS and Geoscience

Course from Ghent University on working with vector and raster data in Python.

[github.com/plovercode/DS-python-geospatial](https://github.com/plovercode/DS-python-geospatial)

### Automating GIS processes

Source of the course pages of Automating GIS processes, University of Helsinki, with lessons and notebooks.

[github.com/IvanPalm/site](https://github.com/IvanPalm/site)

### Geospatial Data Science

Slides, notebooks and exercises of a course at the IT University of Copenhagen.

[github.com/mszell/geospatialdatascience](https://github.com/mszell/geospatialdatascience)

### Data Science for the Geosciences

Notebooks, homework and open datasets that go with the Cambridge University Press book of 2023.

[github.com/lijingwang/DataScienceForGeosciences](https://github.com/lijingwang/DataScienceForGeosciences)

### Complete JavaScript course

Starter and finished files for the projects of a JavaScript course. Useful for Earth Engine and web maps.

[github.com/pekkipo/complete-javascript-course](https://github.com/pekkipo/complete-javascript-course)

### iamdonovan website

The source of a personal GitHub Pages website.

[github.com/iamdonovan/iamdonovan.github.io](https://github.com/iamdonovan/iamdonovan.github.io)

### Sukant Jain

Profile page of a researcher in remote sensing, GIS, hydrology and Earth Engine. A good example of a profile README.

[github.com/sukantjain/sukantjain](https://github.com/sukantjain/sukantjain)

### GoldPapaya

Profile page of a graduate student at UC Berkeley.

[github.com/GoldPapaya/GoldPapaya](https://github.com/GoldPapaya/GoldPapaya)

---

Collected by [Adnan Abbas Shah](https://adnanabbasshah.netlify.app)
