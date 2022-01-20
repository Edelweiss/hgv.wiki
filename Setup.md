# Get the project code

Get the source code from github and move it to a location where it can be handled by the webserver:

```bash
git clone git@github.com:Edelweiss/hgv.git
git remote rename origin edelweiss
git checkout --track -b symfony5_aquila edelweiss/symfony5
git submodule update --init --recursive
composer install
sudo cp -r hgv /var/www/aquila
cd /var/www
sudo chown -R $USER:$USER /var/www/aquila
```

## Manually create files and directories that are not under version control

### .env

In the project’s root directory create a configuration file called `.env`

```bash
cd /var/www/aquila
vi .env
```

There you can set the environment and the server secret, and configure the database connection:

```dosini
APP_ENV=<dev|test|prod>
APP_SECRET=crypticlongsecretnumber
DATABASE_URL="mysql://<USER>:<PASSWORD>@localhost:3306/<DATABASE>?serverVersion=15&charset=utf8"
```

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

### vendor

Load and create vendor packages and bundle files by initialising the project using composer:

```bash
cd /var/www/aquila
composer install
```

# Setup database and database user

Import table defintions and data and log into dbms:

```bash
mysql -u root -p < hgv.sql
mysql -u root -p
```

Create user and grant privileges:

```sql
SELECT User FROM mysql.user;
CREATE USER '<USERNAME>'@localhost IDENTIFIED BY '<PASSWORD>';
GRANT ALL PRIVILEGES ON <DATABASE>.* TO '<USERNAME>'@'localhost' WITH GRANT OPTION;
```

# Recurring tasks

## Update system

Install updates and remove packages

```bash
sudo apt full-upgrade
sudo reboot
```

## Update application

Get latest source code from git for [Aquila HGV](https://github.com/Edelweiss/hgv) and the update HTML files for [HGV Texte](https://github.com/Edelweiss/hgv.texte)

```bash
cd /var/www/aquila
git fetch
git merge edelweiss/symfony5
composer update
```
Do not run Composer as root/super user! See [Composer documentaion](https://getcomposer.org/root) for details

(for dev cd into /var/www/aquila_dev)

## Update git submodule HGV.Texte

first update in dev, commit and push; then pull in prod and update again (!?)

```bash
cd /var/www/aquila_dev
git submodule update --remote
git add public/texte
git commit -m 'update HGV.Texte'
git push edelweiss symfony5_papy:symfony5

cd /var/www/aquila
git fetch
git merge edelweiss/symfony5
git submodule update --remote
```

## Clearing the application cache

```bash
cd /var/www/aquila
sudo php bin/console cache:pool:clear cache.global_clearer
```

(for dev cd into /var/www/aquila_dev)

## Show all available commands

```bash
cd /var/www/aquila
php bin/console
```
