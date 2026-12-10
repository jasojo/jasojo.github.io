[Home](index.html) | [About](about.html) | [Resume](resume.html) |
[Covid-19](covid.html) | [Kilauea](kilauea.html) |
[Lake District](lake_district.html) | [Wildfires](wildfires.html)

---

# Disease Mapping: Covid-19 Rates and Population Density
**Tools:** ArcGIS Online

**Completed:** September 2026

This a short video of the interactive swipe map initially showing Covid-19 rates then the population density at the time.

<video width="" height="" controls loop="" muted="" autoplay="">
    <source src="https://github.com/jasojo/jasojo.github.io/raw/refs/heads/main/images/Swipe_App_Disease_Mapping.mp4" />
</video>
*Interactive version, live as of September 2026: [Disease Mapping Swipe App](https://rccgis24.maps.arcgis.com/apps/instant/basic/index.html?appid=1a332f1c67824cf9bf687f68df4c0d34)*

## The Question

This map answers the geographic location of Covid-19's spread and effect of the five boroughs in New York. 

## Data

COVID19_ZCTA, GGA_Admin, 2024, [https://rccgis24.maps.arcgis.com/home/item.html?id=c3c352373ab742baa5b753614356001d#overview](https://rccgis24.maps.arcgis.com/home/item.html?id=c3c352373ab742baa5b753614356001d#overview)

COVID19_ZCTA is a publicly accessible data set layer created and uploaded to ArcGIS Online in November 2024 by GGA_Admin. They reference their Covid-19 case data from the John Hopkins Corona Virus Resource Center and zip code boundaries from Census ZIP Code Tabulation Areas.

## Method

Following instructions presented by my professor, I was able to add layers to the five boroughs that made choropleth mapping of Covid-19 rates and population density from the data readily available from COVID19_ZCTA. The two layers observed in the video demonstrate the rates and density from high to low with data ranges created from command inputs. Higher value data is represented as dark hues and lower value data is seen as a lighter hue.

## A design choice I made and why

A design choice I left out while creating a video of these layers changing in real time is not including the data layers tab to identify which layer is being presented before and after. I did this because both layers need to be observable for the swipe transition to show seamlessly and although the named layers could help better identify what is being shown, it still does not directly inform the viewer which is which. The map before the transition is Covid-19 rates and the after is population density.

## A limitation of this map

This map cannot tell the reader how daily commutes could explain why Covid-19 rates were higher in some lesser dense populated areas. A flow map could resolve this issue.

## What I would do differently
I would add an additional layer that could highlight the traffic of people from in an out of the five boroughs to help explain how Covid-19 spread to lesser dense populated areas.

---

[Back to all projects](index.html)
