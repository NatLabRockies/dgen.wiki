## <a name="utility">Adding Utility Compensation Mechanism </a>

Currently all dGen restored databases reflect existing utility compensation mechanisms for excess generation. It can be useful, however, to model a scenario with a different compensation mechanism to evaluate utility policy effects. Users can do so by modifying the appropriate restored agent SQL table. This section outlines the process for such modification. We will use Wisconsin Light & Power utility to add a "net billing" compensation option. You will need to utilize PgAdmin as well as Jupyter Notebook. 

### **Step 1**: Open a new Jupyter Notebook and Import the necessary modules/packages:
<br>

```
import pandas as pd 
import numpy as np 
import psycopg2 as pg 
import sqlalchemy 
from sqlalchemy import create_engine
```
<br>

### **Step 2**: Check pandas’ version to ensure it is 1.1.5:
<br>

```
print(pd.__version__)
```
<br>
If you have a later version of pandas, downgrade your version by running the following command: <br>
<br>

```
pip install pandas==1.1.5
```
<br>
Once it’s finished installed, restart your kernel. <br>
<br>

### **Step 3**: Launch PgAdmin and connect to your restored DB<br>
<br>
### **Step 4**: In your Jupyter NB connect to the docker OS DB by running the following: <br>
<br>

```
engine2 = create_engine("postgresql+psycopg2://postgres:postgres@127.0.0.1:5432/dgen_db")

con2 = engine2.connect()
```

<br>

***Note***: If you used a port other than 5432 to restore the database or if you named your database something other than "dgen_db", you will need to update the string to reflec that. <br>
<br>

### **Step 5**: In PgAdmin, rename the original "nem_scenario_bau_by_utility_2019" table to "nem_scenario_bau_by_utility_2019_og":<br>
<br>
Open the Query Tool in PgAdmin:

![](https://github.com/khusakuofm/dgen/tree/master/docs/figs/query_tool.png)










