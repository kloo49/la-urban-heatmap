# Urban heat around Los Angeles '28 Olympics facilities
## About
### Purpose
Los Angeles is set to host the 2028 summer Olympic games. We are interested to see the surface temperature around the facilities that will be hosting these games. The goal of this analysis is to calculate and map the heat anomalies for the facilities. All the analysis is done in Jupyter notebook `urban-heat.ipynb`.

### Data
- `tl_2026_us_uac20.zip`:Los Angeles Urban Area
    - Urban areas is a [TIGER/Line shapefiles](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html#form-dropdown-790442341) by the Census Bureau. The most recent data is from 2020. We filtered for the urban area that covers Los Angeles, Long Beach, and Anaheim.
- Landsat
    - Collection 2 Level-2 satellite data is hosted on the Microsoft Planetary Computer STAC catalog. We used `pystac_client` to access data from June 1 to September 30, 2026. We then isolated the asset `lwir11`, the surface temperature. Load by running the below:
    ```{python}
    # Load Landsat level 2 data
    catalog = pystac_client.Client.open(
        "https://planetarycomputer.microsoft.com/api/stac/v1",
        modifier=planetary_computer.sign_inplace,
    )

    # LA urban areas as our bounding box
    bbox_of_interest = [*la_urban_area.total_bounds]
    # Time range of interest: June 1 to Sept 30, 2026
    time_of_interest = "2026-06-01/2026-09-30"

    # Find rasters that match the search criteria
    search = catalog.search(
        collections=["landsat-c2-l2"],
        bbox=bbox_of_interest,
        datetime=time_of_interest,
        query={"eo:cloud_cover": {"lt": 10}},
    )

    items = search.item_collection()
    ```
- `la28-facilities.csv`: LA28 facilities
    - A CSV file of the 19 permanent LA28 facilities on land with corresponding coordinates. This list is from the official [LA28 venue list](https://www.olympics.com/en/la28/venues).

## Repo structure
```
.
├── README.md
├── data                        # in .gitignore
│   ├── la28-facilities.csv     # LA28 facilities coordinates
│   └── tl_2026_us_uac20.zip    # Urban area shapefile
├── urban-heat.ipynb            # Calculating and plotting the surface temperature deviation per LA28 facility (.ipynb)
└── urban-heat.pdf              # Calculating and plotting the surface temperature deviation per LA28 facility (PDF)
```

## References
Galaz García, C. (n.d.). EDS 220 - Working with Environmental Datasets. https://meds-eds-220.github.io/MEDS-eds-220-course/

U.S. Geological Survey, “Landsat Collection 2 Level-2,” Microsoft Planetary Computer. 2026. doi: 10.5066/P9OGBGM6. Available: https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2. [Accessed: Dec. 4, 2026]

U.S. Census Bureau, “TIGER/Line Shapefiles: 2020 Census Urban Areas (2026).” U.S. Census Bureau, 2026. Available: https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html. [Accessed: Dec. 4, 2026]


LA28, “Venues,” LA28. 2026. Available: https://la28.org/en/games-plan/venues.html. [Accessed: Dec. 4, 2026]

## Acknowledgements
Author: Kelly Loo\
Instructor: Carmen Galaz García\
Teaching Assistant: Fatiq Nadeem\
Course: EDS 220 - Working with Environmental Datasets
