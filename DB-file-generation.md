Files required for `.db` or sqlite3 file generation are inside the scripts folder. Below is a short description for each of the files.

## setup.js

This file calls the readCSV function from `readcsv.js` and starts the execution for `.db` file setup.

## readcsv.js

This file gets the previous day's date and fetches the released csv isin file from [captain nemo isin github repo](https://github.com/captn3m0/india-isin-data). The release happens from monday-saturday and except on national holidays. The reason for getting the previous day date is because its expected that this file would be executed post midnight as the release file is generated at the same time.

## insertdata.js

Inserts a single csv entry into sqlite3 database as row.

## db.js

Returns an sqlite3 db connection as instance. If the file does not exists from any past runs then a new table will be created otherwise the existing `.db` file is taken but the table is dropped and created again to include the latest changes.

## csv

This folder contains the csv file downloaded and stored as `isin.csv` to be read in `readCSV` function in readcsv.js.

## db

This folder will contain the database file (`.db` extension file) which can be converted to `.sql` file to be exported

## sql

This folder will contains `.sql` format file.

Post the execution of setup.js (This will take time depending on the number of records to be read and inserted) we can convert the sqlite3 database file to .sql file format using the given below command

```
sqlite3 <path to db folder>/isin.db .dump > ../sql/isin.sql
```

### References

- [Export data to sql file for D1](https://developers.cloudflare.com/d1/build-with-d1/import-export-data/#convert-sqlite-database-files)