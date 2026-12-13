## IoT anomaly detection

This project is using machine learning approaches to analyse industrial IoT data, by combining 2 methods to detect anomalies. The first machine learning method being used is an autoencoder model for detecting readings which may be unusual and then a LSTM model to forecast future readings. The forecasts and readings which maybe anomalies are being uploaded to Supabase and displayed on a Vercel dashboard.

The notebook is built for refreshing the readings manually with newer readings each time the code is run from start to end, it does not refresh readings automatically.

## Data Source

The data is taken from Ocean Observatories Initiative CEO2SHSM station archive (https://rawdata.oceanobservatories.org/files/CE02SHSM/). The notebook has been built to download and process power sensor logs, network transfer logs and controller logs from available station deployments, which are then stored locally in a SQLite database and is aggregated into hourly readings.

The 6 features on which all the models are being trained on are:

All the data initially do not have any labels.

| Feature | Description |
| --- | --- |
| `voltage_v` | Mean voltage for the hour |
| `voltage_range_v` | Difference between the highest and lowest voltage readings in the hour |
| `voltage_change_v` | Difference between the last and first voltage readings in the hour |
| `transfer_bps` | Mean transfer speed in bytes per second |
| `transfer_count` | Number of recorded transfers |
| `errors_per_1000` | Controller errors per 1,000 recorded log messages |

## Data preparation

the notebook is creating a continuous hourly timeline and marks hours which have features which are missing. The overlapping deployment hours are being resolved by only selecting one record per timestamp. The data is being split chronologically into approximately 64% training, 16% validation and 20% test data, because random splits won't work here as the data is for timeseries. The missing values are being filled with median learnt from the training data and also the standard scaler is being fitted based on the training data.

The forecasting model uses one year (8,760 hours(365*24)) of history, which includes a marker for hours with missing values, for predicting the next 7 days(168 hours). The training, validation and test forecast windows all require complete eligible target hours, i.e. if any of the hours for the 7 days which it is predicting is being filled with median, it is being skipped and moved forward by 1 day and trying to predict from then. This is being done so that the model is better at forecasting any unusual readings, even if the input data will have hours with missing data being filled with median.

## Models and anomaly detection

**Autoencoder:** A dense neural network is being trained to reconstruct the six scaled features. Reconstruction errors are used to identify unusual values. An experiment table is there in the notebook, where the best model was selected based on the lowest validation mean squared error. 10 comparisons were made against the baseline model.

**LSTM:** A recurrent neural network predicts the six features for the next 168 hours. Its forecasting performance is evaluated using validation mean squared error, just like autoencoder model. One change which was done here was that the time taken to train the model was also included in considering which model to train the final model on, as the model with lowest MSE took a long time to train and so was not efficient for training the final model. The model with a low MSE and a relatively lower time taken to train was used as the final model.

An A/B style comparison is being done by testing different variations of both the models against baseline models, these were compared in terms of validation MSE and training time, and were recorded in the notebook's experiment tables.

The validation MSE will change each time the notebook is run, as new data is being fed to the model which changes the values a bit each time.

For actual readings, feature-level warning limits are calculated from the 98th percentile of validation reconstruction errors. Complete eligible readings from the 14 days before the forecast start are checked against these limits. Forecast readings are checked using separate validation-derived limits for each feature and forecast hour.

Warnings are potential anomalies and are not confirmed faults. Forecast warnings describe potentially unusual predicted readings and actual warnings describe readings that have already arrived.

## Dashboard

The notebook uploads forecast readings, actual warnings and forecast warnings to Supabase, which is then being read by Vercel dashboard and being displayed online.

The Supabase tables which are being used by the notebook are `forecast_readings`, `actual_alerts` and `forecast_alerts` and then the dashboard where everything is being displayed are is https://iot-anomaly-detectiondashboard.vercel.app/

Duplicates are never uploaded because the upload key uses matching keys to update records and this requires corresponding unique indexes in Supabase, and also an older forecast will not be removed, even though a later forecast from a different run didn't trigger it.

## Files needed

All the files needed for running the anomaly detector can be downloaded directly from github and selecting code and then dowload zip and then extracting the zip file which contains:

```text
iot-anomaly-detector/
├── M516_IoT Industrial Anomaly Detector_GH1046062_Anuron Mitra.ipynb  # Main notebook
├── Dockerfile                  # Instructions for building the Docker image
├── requirements.txt            # Python packages used by the notebook
├── Readme.md                   # Project explanation and instructions
├── Dashboard/                  # Dashboard files
│   └── index.html              # Dashboard webpage
├── iot_data/                   # Downloaded station logs and prepared data
└── saved_models/               # Saved models, preprocessing tools and limits
    ├── autoencoder.keras       # Trained autoencoder
    ├── lstm.keras              # Trained LSTM
    ├── imputer.joblib          # Training medians for missing values
    ├── scaler.joblib           # Scaling fitted on the training data
    ├── actual_limits.npy       # Warning limits for actual readings
    └── forecast_limits.npy     # Warning limits for forecast readings
```

The notebook will collect the data from the station and train the models. The first time it will take some time since there will be need to download data and train the models. A switch called `TRAIN_MODELS` has been added which when set True will train the models and if set False will used previously saved models from a previous run which will save a lot of time.

## Saved models usage instructions

- Setting `TRAIN_MODELS = True` will do everything from scratch, the imputer will calculate the medians, the scaler will be fitted based on training data and both the autoencoder and LSTM models will be trained again and the warning limits for the features will be set again and all the information including the imputer, scaler, warning limits, both the trained models will be saved.
- Setting `TRAIN_MODELS = False` will load the saved files and will use them without training again, however the training files must exist before using this option.
- When the saved files are being used, the notebook will still prepare the latest data, makes forecasts, checks for warnings and uploads the results.

The `TRAIN_MODELS` will be used each time in imputers, scaling, model training and warning limit setting as an IF condition to see if the switch is on or off.

Even though the saved trained models and warning limits can reproduce results, as new station data becomes available, changes in the readings may reduce their suitability over time, and this would cause the model performance to become worse and the warning limits may not be the same each time. So retraining and recalibration will be needed periodically.

## Everything needed for rerunning and updating the dashboard

- Docker desktop and also Python 3.13 with Jupyter notebook.
- To upload new results, access is needed to the existing Supabase project and its current secret key.
- To change the published dashboard, access is needed to the existing GitHub dashboard repository and the connected Vercel project.

## Notebook sections

1. **Importing the libraries:** All the packages needed for collection, preparation, modelling and uploads are being loaded here.
2. **Collecting data from the station:** The latest station log data are being searched, missing files are being downloaded and files from the last 8 days are being refreshed.
3. **Preparing hourly reading:** The sensor, network and log information data are being extracted and being aggregated to hourly records.
4. **Preparing the data for the models:**  An hourly timeline is being created here, missing values are being filled using training data medians and also the features are being scaled.
5. **Autoencoder training:** The autoencoder model is being trained and evaluated to identify unusual readings.
6. **LSTM training data:** 1 year input windows and 7 day target windows are being created.
7. **LSTM training:** The forecasting model is being trained and then evaluated on test windows.
8. **Forecast:** The latest year of prepared data is being used to predict the next 7 days.
9. **Anomaly Detection:** The actual data along with the forecasted data are being checked using autoencoder reconstruction errors and the limits based from validation data.
10. **Dashboard Upload:** The forecasts and the warnings are being sent to the existing Supabase tables.

All the steps have been thoroughly explained in the notebook. This is just an overview of each step.

## Existing Supabase database

The existing project uses 3 tables which are already created in Supabase:

- **forecast_readings:** hourly forecasts.
- **actual_alerts:** possible anomalies in actual readings.
- **forecast_alerts:** possible anomalies in the forecasts.

The tables and their unique keys have already been created and does not need to be created again, the existing Supabase project URL is https://irxjziswxvqrhpxpijfk.supabase.co and the secret key is: sb_secret_CE9ReIy8IcX44KUj4hm1VA_leSSB955. The notebooks final cell which is used for uploading the data to Supabase will ask for the secret key each time for uploads. 

The vercel dashboard is using the project's publishable key to read the tables.

## Run the notebook with Docker

1. Install and start Docker desktop. On Windows, install WSL 2 if prompted.
2. Open PowerShell in the extracted project folder. Replace the example path with the folder's actual location:

   ```powershell
   cd 'C:\Users\YOUR_NAME\Documents\iot-anomaly-detector'
   ```

3. Build the image:

   ```powershell
   docker build -t iot-notebook .
   ```

4. Start Jupyter:

   ```powershell
   docker run --rm -p 127.0.0.1:8889:8888 -v "${PWD}:/work" -e HOME=/work iot-notebook
   ```

5. Copy the full `http://127.0.0.1:8888/...` link which will be shown in PowerShell into a browser. Change the port from `8888` to `8889`, keeping the token unchanged.
6. Open the notebook and run its cells from top to bottom. At the final upload cell, enter the current Supabase secret key when prompted.
7. The printed counts of the total forecasted hours and the number of warnings sent can be checked, and then open or refresh the existing dashboard.
8. The notebook should then be saved and pressing Ctrl+C will stop Jupyter when everything is done.

The project folder will be mounted into the container, so any edits in the notebook and all the downloaded data in the folder will remain on the computer. The Docker image doesnt need rebuilding each time for editing the notebook, and running the notebook from start to finish will retrain the models or used saved data based on `TRAIN_MODELS` setting and new data will be added and new forecasts will be done.

## Run without Docker

The notebook can also be run without Docker.

Install Python 3.13, open a terminal in the project folder and run:

```powershell
python -m pip install -r requirements.txt
jupyter notebook
```

Open the notebook and run the cells from top to bottom. Enter the existing project's secret key at the upload prompt.

## Update the existing dashboard

The dashboard link is https://iot-anomaly-detectiondashboard.vercel.app/ and the source for it is in the downloaded folder from Git `Dashboard/index.html`, and it is also available in the connected Github repository https://github.com/anuronmitra2001/IOT-Dashboard, where it can be edited. It has been deployed through the existing Vercel project. Changes can also made to the dashboard after locally editing the index.html file locally, but then the edited file must be committed to the connected dashboard GitHub repository for Vercel to deploy it.

After editing, commit the change to its production branch and then Vercel will build a new deployment. Check for Deployments in the existing Vercel project and wait for the new deployment to show Ready and then refresh the dashboard in the browser.

- Change `<h1>...</h1>` to change the heading visible on the page.
- Change `<title>...</title>` to change the browser tab title.
- Change the `messages` list in the JavaScript to change the warning descriptions.
- The dashboard reads `forecast_readings`, `actual_alerts` and `forecast_alerts` from Supabase. It checks for updated database rows every 60 seconds while open.

The notebook uploads new results only when it is run. Refreshing the dashboard does not run the notebook or create new forecasts.

## Common changes in code

- **Station or source files:** The station URL or channels can be updated in the data collection section and a different log format would require changes to extraction patterns and hourly aggregation.
- **Features:** The feature extraction and the features list can be updated, but then the model inputs, outputs, warning messages, Supabase columns and dashboard columns must also be updated. The model would require retraining after changing the features.
- **Forecast length or input history:** The `after_lstm` or `before_lstm` in the notebook can be updated, thus rebuilding the windows and retrain the LSTM, the `before_lstm` window can be increased for better results unless there are memory issues.
- **Dashboard refresh interval:** The `setInterval(loadDashboard, 60000)` in `index.html` can be updated, to set how often the dashboard automatically refreshes. The number is the interval in milliseconds.

## Troubleshooting

These are some problems which were faced while building the project and here are some ways to get out of it:

- **Port 8889 is already in use:** Changing from `127.0.0.1:8889:8888` to `127.0.0.1:8890:8888` helps and also use port 8890 in the browser.
- **No forecasts on the dashboard:** Check if the notebook has succeeded in uploading and the existing Supabase tables have rows and if no warnings are being generated, the tables may be empty.
- **LSTM training runs out of memory:** The 1 year input window uses a lot of memory, so check the notebook error and available Docker memeory before retrying and especially if the input windows are being increased.

## Limitations

- There are a lot of missing readings, which are being filled with medians from training data and are not observed readings.
- All the warnings are possible anomalies are not confirmed anomalies, the sudden spikes may not be predictable from the available inputs.
- The notebook is updating the Supabase tables only when it is being run and is not a continuous real-time service.