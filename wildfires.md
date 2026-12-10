[Home](index.html) | [About](about.html) | [Resume](resume.html) |
[Covid-19](covid.html) | [Kilauea](kilauea.html) |
[Lake District](lake_district.html) | [Wildfires](wildfires.html)

---

# US Wildfires Dashboard
**Tools:** ArcGIS Online

**Completed:** November 2026

This is short video displaying a dashboard of active wildfires in the United States.

<video width="750" height="600" controls loop="" muted="" autoplay="">
    <source src="https://github.com/jasojo/jasojo.github.io/raw/refs/heads/main/images/US_Wildfires_Dashboard.mov" />
</video>
*Interactive version, live as of [November 2026]: [https://www.arcgis.com/apps/dashboards/692174da91d345b9ac1ce72c626dbaa2](https://www.arcgis.com/apps/dashboards/692174da91d345b9ac1ce72c626dbaa2)*

## The Question
This map answers the geographic question of location by displaying active wildfires only in the United States.

## Data

**USA Current Wildfires**

Source: US Department of the Interior, Office of Wildland Fire. Wildfire points are sourced from Integrated Reporting of Wildland-Fire Information (IRWIN) and perimeters from National Interagency Fire Center (NIFC).

Data is updated daily and was publicly accessible through ArcGIS Online


## Method
Following project directions, a map was created with a layer that included data of Live Wildfire Data. This was possible through the use of an Application Programing Interface (API) tool that used the URL of the server that gathered the specific information needed for the dashboard to be created. The dashboard was then created and set to refresh every 15 minutes with any updated information with use of the API. This information included what can be observed on the left and right side of the interactive map as well as the pop ups.

## A design choice I made and why
There was conflicting project directions on font color for 'Total Fires'. It was clear with the darker theme that the font should stand out to display well with the rest of the maps information, so it was changed to white for ease of reading.

## A limitation of this map
This map is great at providing daily updates on current wildfires in the US but it's limited in projecting a polygon displaying the area of the fire.

## What I would do differently
If I could add something to this map it would be to include a polygon for each wildfire incident that displays the area of the fire's spread.

---

[Back to all projects](index.html)
