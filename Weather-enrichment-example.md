# Weather enrichment example

The example code is located in the [demoenricher](https://github.com/JozefStefanInstitute/ew-shopp-public/tree/master/demoenricher) folder. 

The folder contents are:
* `data/`
    - `jan2015-feb2015.grib` - Weather data downloaded using the weather-data [example](https://github.com/JozefStefanInstitute/weather-data/blob/master/example.py) code.
    - `sales_example.csv` - Input dataset for enrichment. Artificial cellphone sales data.
    - `sales_example_enriched.csv` - Outout dataset after enrichment. Obtained by running the code in the examples folder on the input data.
* `examples/`
    - `weather_example.py` - Example code for enrichment of time-stamped data with weather data.
* `run_example.sh` - Bash shell script invoking the enrichment code.
