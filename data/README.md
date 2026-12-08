# Data

The notebook uses **Hourly Electricity Consumption and Production in Romania** from Kaggle:
https://www.kaggle.com/datasets/stefancomanita/hourly-electricity-consumption-and-production

The file is not stored in this repository. The notebook gets it in one of three ways, in this order:

1. If `electricityConsumptionAndProductioction.csv` is in this `data/` folder (or next to the notebook), it uses that file. The spelling is the publisher's.
2. Otherwise it tries to download the data set with `kagglehub`.
3. In Google Colab, if the download does not work, it asks you to upload the CSV file you downloaded from the Kaggle page.

Columns: `DateTime`, `Consumption`, `Production`, `Nuclear`, `Wind`, `Hydroelectric`, `Oil and Gas`, `Coal`, `Solar`, `Biomass` (all in megawatts).
