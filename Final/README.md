Grocery Access Across Seattle

Enrique Perea

1. Main Intention and Project Overview

For my final project, I created an interactive map dashboard called "Grocery Access Across Seattle." The main goal of this project is to show how grocery stores are distributed across Seattle neighborhoods and compare grocery store availability between different areas. I wanted to create something that would allow people to explore where grocery stores are located and see how their availability relates to the population of each neighborhood.

Food access is an important part of everyday life, but not every neighborhood has the same access to grocery stores. Some areas may have several stores nearby, while others may have fewer options. I wanted to use GIS and web mapping to make these differences easier to see. Instead of only showing the number of grocery stores, I calculated the number of stores per 10,000 residents. This gives a better comparison between neighborhoods with different population sizes.

2. Target Audience

The main audience for this project is Seattle residents, community members, and people interested in food access and neighborhood differences. It could also be useful for city planners and organizations that work with food access because it provides a visual way to explore grocery store locations.

I wanted the dashboard to be simple enough for someone without GIS experience to use. Users can explore different neighborhoods, look at grocery store locations, and compare statistics without needing to work directly with the original datasets.

3. Design and Idea Sketch

My original idea was to make the map the main focus of the dashboard, with a smaller information panel and chart beside it. I wanted users to be able to see the geographic distribution of grocery stores first, while still having access to additional information.

The final design uses a large map with neighborhood polygons and grocery store points. The neighborhood polygons use different shades of green to represent grocery stores per 10,000 residents. The grocery store locations are displayed as orange points so they stand out against the neighborhood colors.

Beside the map, I included an information panel and a chart. The information panel displays statistics for the selected neighborhood, while the chart allows users to compare grocery store availability between neighborhoods. I also included a title, description, and legend to explain what the map represents and how to interpret the colors and points.

I made the map larger because I felt it was the most important part of the project. I wanted the geographic information to be easy to see without the chart and other dashboard elements taking up too much space.

4. Data

For this project, I used two GeoJSON datasets. The first dataset contains Seattle neighborhood boundaries and information about each neighborhood. It includes fields such as neighborhood name, total population, grocery store count, per capita income, percentage of people of color, and households without vehicles.

The second dataset contains grocery store locations. It includes information such as business names and store addresses. I used the neighborhood dataset to create the choropleth map and the grocery store dataset to display individual store locations.

I also used the population and store count information to calculate grocery stores per 10,000 residents. This was important because simply comparing the total number of stores could be misleading. A neighborhood with a larger population might naturally have more stores than a smaller neighborhood. Using a rate makes it easier to compare availability between areas.

5. Workflow and Development

I started by collecting the neighborhood boundary data and grocery store location data. The original business license data included different types of businesses, so I needed to filter it to identify the grocery stores I wanted to include. I prepared the datasets in QGIS and saved them as GeoJSON files so they could be used in my web map.

After preparing the data, I started building the dashboard using HTML, CSS, JavaScript, and Mapbox GL JS. I loaded the neighborhood polygons and grocery store points as separate layers. I then styled the neighborhood polygons using the grocery store rate and added orange points to represent the individual stores.

I also worked on connecting the map to the chart and information panel. When a user selects a neighborhood, the dashboard updates to show information for that area. I added popups to the grocery store points so users can view additional information about individual stores.

Other interactive features include hovering over neighborhoods to highlight them, clicking on areas to select them, zooming and panning around the map, and controls for showing or hiding grocery store locations. I also included a reset option so users can return to the original map view.

6. Challenges and Reflection

One of the biggest challenges I faced was preparing the grocery store dataset. The original business license data contained different business types, so I had to identify which records should count as grocery stores. This was important because including unrelated businesses could affect the store counts and the final map.

Another challenge was making the different parts of the dashboard work together. I needed the map, chart, and information panel to respond when users selected different neighborhoods. I also spent time adjusting the layout because I wanted the map to be the main focus instead of having the side panel take up too much space.

Throughout this project, I learned more about using Mapbox GL JS to create interactive web maps and how geographic data can be connected to charts and other dashboard elements. I also learned that preparing and organizing data is an important part of GIS work because the quality of the final visualization depends on the data being used.

There are still some limitations to my project. The number of grocery stores does not necessarily show how affordable or accessible food is for residents. For example, the map does not include grocery prices, store size, food quality, or the actual distance people need to travel to reach a store. A neighborhood might have several grocery stores, but that does not automatically mean everyone living there has equal access to affordable food.

If I had more time to continue this project, I would like to include more information about grocery affordability and transportation access. I would also like to improve the data by checking store classifications more carefully. Overall, I think this project helped me understand how web mapping can be used to explore real-world issues and present geographic information in a way that is easier for people to understand.