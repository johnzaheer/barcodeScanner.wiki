# details
tkinter GUI barcode scanner that reads from a web cam
it can be used to read multiple barcodes on capture and pulls information from database.

if not found you can insert

if found you can update

successfully ran from Docker Desktop container of image:mcr.microsoft.com/mssql/server tag:2019-latest 

# to get this to work...

## [execution version]
1. copy everything in the dist folder to one location
2. make sure to pull the data_base_table.sql and create the table for the app to pull from 
3. rename db_config_toShare.ini to db_config.ini
4. open db_config.ini and change the values to your db instance. Do not add quotes around the values it should be something like
* server=localhost

after that assuming everything links together you should just be able to double click the .exe file

## [python script version]
1. make sure all three files are in the same folder
2. make sure to pull the data_base_table.sql and create the table for the app to pull from 
3. rename db_config_toShare.ini to db_config.ini
4. open db_config.ini and change the values to your db instance. Do not add quotes around the values it should be something like
* server=localhost

after that assuming you have everything installed to run, you should be able to run barCodeScanner.py

