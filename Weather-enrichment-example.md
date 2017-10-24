# Weather enrichment example
The example code is located in the [demoenricher](https://github.com/JozefStefanInstitute/ew-shopp-public/tree/master/demoenricher) folder. 

The folder contents are:
* `data/`
    - `jan2015-feb2015.grib` - Weather data downloaded using the weather-data [example](https://github.com/JozefStefanInstitute/weather-data/blob/master/example.py) code.
    - `sales_example.csv` - Input dataset for enrichment. Artificial cellphone sales data.
    - `sales_example_enriched.csv` - Output dataset after enrichment. Obtained by running the code in the examples folder on the input data.
* `examples/`
    - `weather_example.py` - Example code for enrichment of time-stamped data with weather data.
* `run_example.sh` - Bash shell script invoking the enrichment code.

## Enrichment data
Weather API can obtain both actual true weather at a given time in the past as well as the weather forecast produced at that time. The example adds three weather features:
* temperature (short name: 2t, measured 2 m from the ground)
* total could cover (short name: tcc)
* total precipitation (short name: tp)

For the data point from day _D_ the features are aggregated for several different relative time ranges. Overall 18 values are added:
* average daily actual weather feature value on day _D_ (3 values)
* average daily actual weather feature value for the two days before _D_ (6 values)
* average daily forecasted weather feature value for the two days after _D_ (6 values)
* average weekly actual weather feature value for the week before _D_ (3 values)

## Geography
Weather data file `data/jan2015-feb2015.grib` contains weather data for Slovenia specified with a latitude/longitude bounding box. During enrichment weather data is aggregated on the country level, meaning it is averaged over the entire area. The weather data extraction API also supports averaging over smaller regions (by specifying their central points) or extracting the original grid point data for custom aggregation.