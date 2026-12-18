# Air Quality Prediction

[**Open live demo**](https://sanjai944.github.io/demos/air/)

Try three sample observations or enter measurements. The browser uses the forest trained on the embedded sample. Results are for demonstration only.

[Open in Google Colab](https://colab.research.google.com/github/SANJAI944/Air-Quality-Prediction/blob/main/Air_Quality_Prediction.ipynb) · [View notebook](Air_Quality_Prediction.ipynb)

A Python classification project by [Sanjai T.](https://sanjai944.github.io/). A random forest with 100 trees uses PM2.5, PM10, NO2, CO, O3, SO2, temperature and humidity to classify an observation as **Good**, **Moderate** or **Unhealthy**.

## Run the example

Open the Colab link and select **Runtime → Run all**. The notebook includes ten sample observations and displays a classification report and a confusion matrix.

To run locally, download the repository, open a terminal in the project folder and run

```sh
python -m pip install -r requirements.txt
python -m jupyterlab Air_Quality_Prediction.ipynb
```

## Use another dataset

Place `air_quality_machine_learning.csv` in the working directory before running the notebook. In Colab, use the Files panel to upload it. Match these column names exactly.

```csv
PM2.5,PM10,NO2,CO,O3,SO2,Temperature,Humidity,Air_Quality_Level
```

The notebook drops rows missing a required measurement or label and uses a fixed random seed of 42 for the 80/20 split.

## Interpreting the results

The example uses the ten rows embedded in the original notebook. Its separate 15-row CSV is not included. Only two observations are held out, and neither is Moderate. This illustrates the workflow but cannot establish real-world accuracy. The model classifies current measurements and does not forecast future conditions.
