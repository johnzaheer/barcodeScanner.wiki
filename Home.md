# details
tkinter GUI barcode scanner that reads from a web cam
it can be used to read multiple barcodes on capture and pulls information from database

# to get this to work...

[execution version]
1. copy everything in the dist folder to one location
2. rename db_config_toShare.ini to db_config.ini
3. open db_config.ini and change the values to your db instance. Do not add quotes around the values it should be something like

[python script version]
1. make sure all three files are in the same folder
2. rename db_config_toShare.ini to db_config.ini
3. open db_config.ini and change the values to your db instance. Do not add quotes around the values it should be something like
* * server=localhost

after that assuming you have everything installed to run, you should be able to run barCodeScanner.py

