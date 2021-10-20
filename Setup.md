## Manually create directories that are not under version control

### data

```bash
cd /var/www/aquila
mkdir data
```

The `data` folder is a lookup directory for pre-rendered HTML pages for DDB texts and HGV translations, and it serves as the source directory for database inputs and manipulations:

* `DDB_EpiDoc_HTML` DDB texts
* `HGV_trans_EpiDoc_HTML` HGV translations
* `hgv.xml` HGV dump file for the initial import (legacy)
* `hgvDelete.csv` file for inserting new and updating existing HGV records
* `hgvUpdate.xml` file containing fully qualified HGV ids (i.e. TM number + HGV texLett + Mehrfachkennung) that are to be deleted from the database
* `mentionedDate.xml` (legacy)

see [[here|Cronjobs]] how to generate the HTML files

see [[here|Database]] how to update the database