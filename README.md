# Mapping Migration Data with GIS: A Hands-On Workshop

This document is online at: <https://cornell-gis.github.io/mapping-migration/>

This workshop was created by Keith Jenkins (GIS Librarian, Mann Library) for a 2026-02-25 event with John Zinda (Associate Professor, Global Development) hosted by Migrations Program graduate fellows Kate Foster and Nicole Venker.  The Migrations Program is part of the Einaudi Center for International Studies.

For help after this workshop, contact Keith at kgj2@cornell.edu \
Or set up a Zoom appointment at <https://guides.library.cornell.edu/gis/help>


## Intro

**"GIS"** stands for Geographic Information System (or Science)

**"QGIS"** is a popular GIS programs for mapping and spatial analysis.  It is free, open-source desktop software that runs on Windows, Mac, and Linux.  QGIS is created by developers around the world, supported by municipal and national governments, corporations, user groups, and individual users.  <https://qgis.org/>

QGIS project files (.qgz) contain information about how your maps are styled, but do not contain the mapped data, but rather point out to other files that contain the data.  Therefore, it is important to keep your data files organized, and don't move or rename them after adding them to a QGIS project.  For small projects, we recommend creating a project folder that will contain both your QGIS project file and any data used.

- In your downloads folder, create a new folder called `migration-workshop`


## Downloading the migration data

We will be mapping a dataset of annual net migration by country, which is available from the World Bank website.

- Go to <https://data.worldbank.org/indicator/SM.POP.NETM>
- Download the CSV file and save it into your `migration-workshop` folder
- Unzip the downloaded file (in Windows, right-click the .zip file > Extract All)
- Open the main CSV file (there are also 2 metadata files) in Excel to preview the data

CSV (comma-separated values) is a common tabular data format.  Each row in the table contains a record, in this case a country with net migration estimates for a range of years.  Notice that there are several extra rows at the top, before the actual data begins.  We'll need to tell QGIS to ignore those rows.


## Adding the migration data to QGIS

- Run QGIS (press the Windows key, then type "QGIS" and select QGIS Desktop)
- Layer menu > Add Layer > Add Delimited Text Layer
- In the Data Source Manager dialog, click the "..." at top right, then find and open the `API_SM.POP.NETM_DS2_en_csv_v2_174.csv` file

There are several important settings we'll want to check:
- File Format = CSV
- Record and Fields Options:
    - Number of header lines to discard = 3
    - First record has field names
    - Detect field types
- Geometry Definition = No geometry (attribute ony table)

Examine the sample data to makes sure it looks right.  The year columns should all says "Integer" for the data type.

- Click "Add" and close the dialog

In the list of layers:
- Right-click the layer name > Rename Layer
- Rename it "migration"


## Downloading country boundaries

In order to map this data, we will need to join the data to another dataset of country boundaries.  There is no single official source of country boundaries, but one good source is Natural Earth Data, which provides several options, including variants based on a specific countries' point of view (since there are several contested boundaries around the world).

* Go to <https://www.naturalearthdata.com/downloads/10m-cultural-vectors/>
* Download countries (United States POV) and save it into your `migration-workshop` folder
* Unzip the downloaded file


## Adding the boundaries to QGIS

The boundary data is in a GIS-specific format called a "shapefile", which is probably the most common geospatial data format found on the Internet.  The shapefile format dates from the early 1990s, which is why there are multiple component files (.shp, .dbf, .shx, .prj, and sometimes others).  To add a shapefile to QGIS, we just need to select the .shp file and QGIS will take care of the rest.

To load the boundaries in QGIS:
- Look in the folder containing the shapefile and drag the `ne_10m_admin_0_countries_usa.shp` file onto the QGIS window

Let's rename this layer:
- Right-click the layer name > Rename Layer
- Rename it "countries"

Change the layer style:
- Open the Layer Styling panel – colorful paintbrush icon at top left of the Layers panel
- Change the color to light gray (when done, click the back arrow at top to exit the color selector and return to the other styling options)
- Click "Simple fill" to change other properties, like stroke color and width
- Set the stroke width to 0.1mm

Get information about a country:
* Click "Identify Features" tool, select the layer, then zoom in (with the mouse scroll wheel) and click a polygon

View information about all the polygons as a table:
* Right-click layer in Layers pane > Open Attribute Table
* Click on a column header to sort by that column


## Joining data to the boundaries

Both datasets are based on countries.  We would like to join the annual migration data to the country boundaries so that we can visualize the net migration values for each country.  We can join the table by using a column that has the same values in both layers.  In general, it is best to use a common ID.  There are several possibilities in the polygon layer, but we'll get the best results by using "ISO_A3_EH".

- In the list of layers, double-click the `countries` layer name to open the layer properties
- Select the "Joins" tab on the left
- Click the green "+" at the bottom to add a new join
    - Join layer = migration
    - Join field = Country Code
    - Target field = ISO_A3_EH
    - Check the box for "Custom field name prefix" and set it to "m_"
    - Click OK
- Click OK

Now when you use the "Identify Features" tool and click on a country, the results will include any corresponding data from the migration CSV.  (You'll need to scroll down past all the other attributes to see these fields which will be prefixed with the "m_" that we set above.)


## Save your project!

Save your project into your `migration-workshop` folder.  That way, you can zip up or move this folder around while keeping your map and data intact. The .qgz project file contains your map styles and pointers to your data files, but not the data itself.


## Mapping net migration

Look at the map that appears on the World Bank website at <https://data.worldbank.org/indicator/SM.POP.NETM>

Notice that there are two styles: "Shaded" and "Points".  Think about what works well on these maps, and what could be better. In QGIS, we can recreate these styles and then add our own customizations to make them even better.

The "shaded" map is what is called a choropleth map, in which each polygon is colored based on a numeric value.  We'll make a duplicate copy of the countries layer:

- In the layers pane, right-click the "Countries" layer > Duplicate Layer
- Rename the duplicate layer to "migration choropleth"
- Drag the "migration choropleth" up above the "countries" layer and make sure the box is checked to display it

and modify the style of this new layer to make a choropleth map:

- Open the Layer Styling panel – colorful paintbrush icon at top left of the Layers panel
- At the top of the Layer Styling panel, change "Single Symbol" to "Graduated"
- set Value = "m_2025" (scroll down to find it, or just type it)
- Click the "Classify" button below the blank space
- Change the color ramp (click the small arrow and select "Blues")
- Change the mode to "Natural Breaks (Jenks)"

The map should look similar to what we saw on the World Bank website, although the class breaks are slightly different.  Think about how we might improve this map.  Let's try the following:

- Set the mode to "Equal Interval"
- Enable "Symmetric Classification" around 0
- Change the color ramp to All Color Ramps > RdBu

This gives us a map where countries with net migration negative values are reddish, and positive values are blue.

If you want to look at a different year, change the value being used from "m_2025" to a different year.  Be sure to click the "Classify" button again to ensure that the class ranges are recalculated based on the selected field.

Note that there are a few countries (Western Sahara, Kosovo, Taiwan) where the data did not join, and so these countries are not displayed in the choropleth layer.  If you turn off the "countries" layer, these countries simply disappear from the map (which is why we wanted to keep the "countries" layer underneath).


## Mapping net migration using scaled points

To recreate the "Points" map style from the World Bank map, we'll add a new layer:

- Duplicate the "countries" layer again and call it "migration symbols"
- Move it to the top of the list of layers and make sure it is turned on
- Turn off the "migration choropleth" layer

To style this layer as points sized based on the migration data:
- In the Layer Styling panel, click on "Simple Fill"
- Change the symbol layer type from "Simple Fill" to "Centroid Fill"
- Uncheck the box that says "Draw markers on every part of multi-part features"
- Click "Simple Marker" near the top of the panel

Instead of using the same 2mm size for each point, we will use a "data-defined override" to set the size based on the absolute value of the 2025 net migration:

- Click the data-defined-override icon to the right of the word "millimeters" > Assistant and set the following:
    - Source = abs(m_2025)
    - Click the circling arrows to calculate the min/max values

This should resize the points, but we still need to set the color based on whether the value is positive or negative.

- Click the back-arrow near the top of the Layer Styling panel
- Click the data-defined-override icon to the right of the fill color and set the following:
    - Source = m_2025>0
    - Click the circling arrows to calculate the min/max values
    - Change the color ramp to All Color Ramps > RdBu

To add some transparency to each symbol:
- Click the back-arrow near the top of the Layer Styling panel
- Click "Fill" near the top
- Move the opacity slider to around 50%


## Other customizations

There are countless ways to customize even a simple map.  Time permitting, try the following:

Change the map projection:
- At the bottom right of the QGIS window, click the "EPSG:4326" (which is a code for the current map project, which was set from the country boundary data we used)
- In the "Filter" (search), type "winkel" and select "World_Winkel_Tripel_NGS"

Aggregate data from multiple years:
- Open the assistant for the data-defined-override for the point size
- Source = abs(m_2022 + m_2023 + m_2024 + m_2025)
- Click the circling arrows to calculate the min/max values

Normalize the migration numbers by the population of the country:
- Open the assistant for the data-defined-override for the point size
- Source = abs(m_2022 / POP_EST)
- Click the circling arrows to calculate the min/max values
- Notice that the scaling is thrown off by an island east of Australia
    - Fix it by manually setting the max value to something like 0.03


## Exporting your map to an image file

To export the current map view to an image file:
* Project menu > Import/Export > Export Map to Image...
* Update the extent or leave as is
* Increase the resolution (try 300dpi)
* Save as a .png file


## Exporting your map to a PDF file

Exporting to PDF is useful if you are going to print your map, or if you want to do further work in a program like Inkscape or Adobe Illustrator.  The PDF will keep separate layers for each data layer.

* Project menu > Import/Export > Export Map to PDF...

We won't have time to cover this in the workshop, but it's also possible to set up more complex page layouts, with grid lines, north arrow, scale bar, inset maps, and additional text and images.  This is done using "Print layouts", found under the Project menu.  Once created, print layouts can also be exported to image files or PDFs.
