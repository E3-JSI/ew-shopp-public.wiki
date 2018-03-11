Weather analytics consists of the following steps:
1. **Downloading** actual weather and forecast data from [ECMWF](https://www.ecmwf.int/) for a period of interest
2. **Transformation** of weather data and import to [QMiner](https://github.com/qminer/qminer)
3. **Import** of prediction data to [QMiner](https://github.com/qminer/qminer)
4. **Training** a support vector model to predict a target variable (sales spike, ...) from weather features

## 1. Downloading weather data
Weather data can be downloaded from [ECMWF](https://www.ecmwf.int/) archive using weather API provided by JSI. Installation instructions and other information about the API can be found [here](https://github.com/JozefStefanInstitute/weather-data). 

Example of data downloading can be found [here](https://github.com/JozefStefanInstitute/weather-data/blob/master/example.py).

## 2. Transforming and importing weather data to QMiner
Downloaded weather data is stored is ***.grib*** format has to be converted to ***.tsv*** format in order to import it in [QMiner](https://github.com/qminer/qminer). Example of ***.grib*** to ***.tsv*** conversion can be found [here](), example of importing a ***.tsv*** weather file to QMiner database can be found [here]().

## 3. Importing prediction data to QMiner
In order to do the analytics we first have to import our prediction data to QMiner database. 
We can define a simple schema for our data and import it as shown in analytics example.

## 4. Training the model
Now everything is ready for model training.

