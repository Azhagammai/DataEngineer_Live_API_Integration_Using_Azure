
# API_TO_AZURE
> This repository explains the **end-to-end process** of connecting, extracting, and manipulating **Live API Data** inside the **Azure Cloud Platform** using **Azure Data Factory (ADF)** and **Azure Data Lake Storage (ADLS)**.



## Get the Live Data

<img width="1920" height="835" alt="API key getting" src="https://github.com/user-attachments/assets/8d0075bf-dac3-4c15-b428-1ad8dc6a27ed" />

---

## Overview of the Process

1. Create and configure **Azure Data Factory**
2. Connect to a **Live REST API (Alpha Vantage)**
3. Create **Linked Services** and **Datasets**
4. Copy the API data into **Azure Data Lake (JSON format)**
5. View and verify data in **Azure Storage Explorer**

---

# STEP 1 — Create the Azure Data Factory

---

1. In Azure Portal → search **“Data Factory”**
2. Click **+ Create**
3. Fill out the required details:

   | Field | Value |
   |--------|--------|
   | **Subscription** | Use your active subscription |
   | **Resource Group** | `APITOAZURE_DATA_FACTORY` |
   | **Region** | Closest region (e.g., *Central India*) |
   | **Name** | `AlphaAPIDataFactory` |
   | **Version** | `V2` |

4. Skip Git configuration → click **Review + Create → Create**
5. Wait for deployment → click **Go to Resource**
6. Click **Launch Studio**

---
<img width="1915" height="906" alt="deployement" src="https://github.com/user-attachments/assets/d6a3aa4d-2720-486a-a60b-318f2778bb9b" />

---

#  STEP 2 — Create a REST Linked Service (API Connection)

---

### 2.1 Navigate to “Manage” Tab

- Click **Manage** on the left panel  
- Select **Linked services → + New**

### 2.2 Select REST

- Search for **REST**
- Choose **REST → Continue**

### 2.3 Configure Connection

| Field | Value |
|-------|--------|
| **Name** | `AlphaVantage_REST` |
| **Base URL** | `https://www.alphavantage.co/` |
| **Authentication type** | `Anonymous` |
| **Enable server certificate validation** |  Checked |

> Alpha Vantage uses API keys as query parameters, so use **Anonymous** authentication.

### 2.4 Test & Create

- Click **Test connection** → should say  *Connection successful*  
- Click **Create**

---

# STEP 3 — Create REST Dataset (Source)

---

### 3.1 Open Author Tab

- Click **Author**
- Expand **Datasets → + New dataset**
- Choose **REST → Continue**

### 3.2 Configure Dataset

- Linked Service → `AlphaVantage_REST`
- Request Method → `GET`
- Format → `JSON`
- Relative URL →  

 ```text
  query?function=TIME_SERIES_DAILY&symbol=MSFT&apikey=YOUR_API_KEY
```
Replace with your own symbol and API key.

### 3.3 Preview

Click **Preview Data** → you should see a JSON output similar to:

```json
{
  "Meta Data": {...},
  "Time Series (Daily)": {
    "2025-11-03": { "1. open": "426.50", "2. high": "430.00" }
  }
}
```

### 3.4 Save Dataset

* Name → `AlphaVantage_Daily_MSFT`
* Description → `Daily stock prices for Microsoft from Alpha Vantage API.`
* Click **OK → Publish All**

---

# STEP 4 — Create Sink Dataset (Azure Data Lake - JSON)

---

### 4.1 Create New Dataset

* Go to **Author → + New dataset**
* Choose **Azure Data Lake Storage Gen2**
* Format → **JSON → Continue**

### 4.2 Configure Linked Service

| Field                        | Value                   |
| ---------------------------- | ----------------------- |
| **Name**                     | `ADLS_LinkedService`    |
| **Account selection method** | From Azure Subscription |
| **Storage account name**     | Your ADLS account       |
| **Authentication type**      | Account key             |
| **Test Connection**          | Successful            |

### 4.3 File Path

Example path:

```
alpha/output/alpha_stockdata.json
```

### 4.4 Save Dataset

* Name → `AlphaVantage_Json_Sink`
* Click **OK → Publish All**

**Sink dataset ready!**

---

<img width="1920" height="923" alt="json" src="https://github.com/user-attachments/assets/7871ffb2-e2c2-437a-bb31-f1b9c756e251" />


---

# STEP 5 — Create the Copy Pipeline

---

### Goal

Copy live data from **REST API → Azure Data Lake (JSON)**

### 5.1 Create a Pipeline

* Click **+ New → Pipeline**
* Name it: `Copy_RestToDataLake`

### 5.2 Add Copy Activity

* From **Move & Transform**, drag **Copy Data** to the canvas

### 5.3 Configure Source

| Setting            | Value                     |
| ------------------ | ------------------------- |
| **Source Dataset** | `AlphaVantage_Daily_MSFT` |
| **Linked Service** | `AlphaVantage_REST`       |
| **Preview Data**   | Verify JSON output      |

### 5.4 Configure Sink

| Setting              | Value                       |
| -------------------- | --------------------------- |
| **Sink Dataset**     | `AlphaVantage_Json_Sink`    |
| **File Name Option** | (Optional) Use dynamic name |

Dynamic file expression 

```adf
@concat('alpha_stockdata_', formatDateTime(utcNow(), 'yyyyMMdd_HHmmss'), '.json')
```

### 5.5 Validate & Publish

* Click **Validate all** → No errors
* Click **Publish all**

---

# STEP 6 — Run and Monitor Pipeline

---

### 6.1 Trigger the Pipeline

* Click **Add Trigger → Debug**
* Monitor execution in bottom pane

### 6.2 Verify Output

Go to:

> Azure Portal → Storage Account → Containers → `alpha/output`

You’ll find a file like:

```
alpha_stockdata_20251103_203400.json
```

**That’s your live API data saved to Azure!**

---

<img width="1920" height="969" alt="Pipeline" src="https://github.com/user-attachments/assets/69addb60-4d5e-46c8-bda2-d2bc8692eafd" />


---

#  STEP 7 — View Data in Azure Storage

---

### Steps:

1. Open **Storage Account → apistockdata001**
2. Go to **Data Storage → Containers**
3. Open **alpha/output/**
4. Click on your JSON file → **View/Edit**
<img width="1920" height="918" alt="storagecenter" src="https://github.com/user-attachments/assets/ca88d5d1-41ac-4b49-8b68-89dbd7ef24a5" />
<img width="1920" height="924" alt="apicontainer" src="https://github.com/user-attachments/assets/de6d8b9a-e53a-493f-88be-0ea812769f1e" />
<img width="1920" height="929" alt="alphaa" src="https://github.com/user-attachments/assets/ce209b23-a3d1-417c-96f1-4c8836218af6" />
<img width="1920" height="920" alt="alpha" src="https://github.com/user-attachments/assets/951d6c0d-19e0-4f5e-912a-bcebba00fcd5" />

---

# STEP 8 — Clean & Transform Data Using Azure Databricks

8.1 Create Databricks Workspace
-

```
In Azure Portal → search Azure Databricks

Click + Create

Select subscription, resource group, region

Workspace name: APIDatabricksWorkspace

Pricing tier: Premium

Create workspace

```

8.2 Create a Databricks Cluster
-
```
In Databricks UI → Compute → Create compute

Name: api-cleaning-cluster

Runtime: Latest LTS

Node type: Standard_DC4as_v5

Create cluster
```

<img width="1920" height="1024" alt="databricks" src="https://github.com/user-attachments/assets/5c1387a3-2ac0-43c0-9af9-81fda9135f1c" />


--- 

8.3 Create a Notebook in Azure Databricks
-
```

Go to the left sidebar → Click “Workspace”.

Inside Workspace, click “Create” → “Notebook”.

Give your notebook a name — for example:
👉 api_data_cleaning_notebook

Choose Default Language: Python

Click “Create”

Attach the Notebook to Your Cluster

Once the notebook opens, you’ll see “Detached” at the top.

Click the drop-down → select your cluster → api-cleaning-cluster.
```
---
8.4 Connect to API from Databricks Notebook
-
```python
import requests
import pandas as pd


api_url = "https://www.alphavantage.co/query?function=TIME_SERIES_DAILY&symbol=MSFT&apikey=YOUR_API_KEY"
response = requests.get(api_url)
data = response.json()
```
---
8.5 Save Cleaned Data to ADLS
-
```python
storage_account = "yourstorageaccount"
container = "alpha"
access_key = "YOUR_ACCESS_KEY"
folder_path = "output/cleaned_data/"


spark.conf.set(f"fs.azure.account.key.{storage_account}.blob.core.windows.net", access_key)


output_path = f"wasbs://{container}@{storage_account}.blob.core.windows.net/{folder_path}cleaned_stock_data.json"


spark_df = spark.createDataFrame(df)
spark_df.write.mode("overwrite").json(output_path)
```
---
8.6 Json to CSV file for Visualization
-
```python
# Step 1: Configure Access Key
storage_account_name = "yourstorageaccount"
container_name = "alpha"
access_key = "Youraccesskey"

spark.conf.set(
    f"fs.azure.account.key.{storage_account_name}.blob.core.windows.net",
    access_key
)

# Step 2: Input folder (contains many part- files)
input_path = f"wasbs://{container_name}@{storage_account_name}.blob.core.windows.net/output/cleaned_data/cleaned_stock_data.json"

# Step 3: Read all JSON files in the folder
df = spark.read.option("multiline", "true").json(input_path)

# Step 4: Check the data
df.printSchema()
df.show(5)

# Step 5: Combine everything into ONE CSV file for Tableau
output_path = f"wasbs://{container_name}@{storage_account_name}.blob.core.windows.net/output/csv_cleaned_data/"

df.coalesce(1) \
  .write \
  .mode("overwrite") \
  .option("header", True) \
  .csv(output_path)

print("✅ Combined JSON parts into a single CSV for Tableau!")

```
---
# Step 9 : Visualization using Tableau
-
<img width="1920" height="1080" alt="Screenshot (619)" src="https://github.com/user-attachments/assets/ad4c4762-616a-4feb-96ee-e9401e1428ac" />

---

# Summary

| Component               | Purpose                    |
| ----------------------- | -------------------------- |
| **REST Linked Service** | Connects to API            |
| **REST Dataset**        | Reads API data             |
| **ADLS Linked Service** | Connects to Azure Storage  |
| **JSON Sink Dataset**   | Stores JSON data           |
| **Pipeline**            | Moves data from API → ADLS |

Note : Every time you must do validate all and Publish all whenever they need.
---
<!--
### Next Steps

* Clean the data using **Data Flow** in ADF
* Transform JSON into tables
* Visualize with **Power BI** or **Synapse Analytics**

---

**Author:** *Azhagammai*
📘 *Project: 

```
Would you like me to also include a **section for Power BI integration (Step 6 — Visualize the data)** at the end of the README?  
I can add it with screenshots and a short guide to connect your Data Lake JSON file to Power BI.
```

-->
