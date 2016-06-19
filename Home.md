# Welcome to the CCF wiki!

## Install under Ubuntu

* Set up the environment as root
```
apt-get update
apt-get upgrade -y
apt-get install -y wget build-essential libpq-dev python-dev python-numpy git python-setuptools vim flex bison cmake sqlite3 libsqlite3-dev libboost-dev openbabel libboost-python-dev libboost-regex-dev python-matplotlib python-openbabel python-pip nginx libjpeg8 libjpeg62-dev libfreetype6 libfreetype6-dev unzip python-scipy
apt-get install -y python-psycopg2
apt-get install postgresql postgresql-contrib -y
easy_install ipython Django==1.5.0 tornado
pip install gunicorn django-jfu djutils south django_concurrent_server
```
* Now pull the code as the user you want to run it as
```
# Change the userid below to reflect your bitbucket it
mkdir /usr/local/CCF && git clone https://$USERNAME@bitbucket.org/abradley/ccf.git /usr/local/CCF && cd /usr/local/CCF
mkdir /usr/local/CCF/logs/
```
* Install RDKit
```
#!bash
mkdir /usr/local/RDKit && cd /usr/local/RDKit && git clone https://github.com/rdkit/rdkit.git
```
* Put the following in the user's .bashrc
```
export RDBASE=/usr/local/RDKit/rdkit
export LD_LIBRARY_PATH=$RDBASE/lib:$RDBASE/Code/JavaWrappers/gmwrapper:$LD_LIBRARY_PATH
export PYTHONPATH=$RDBASE/lib:$RDBASE:PYTHONPATH
```
* After sourcing the .bashrc, run the following:
```
cd $RDBASE
cd External/INCHI-API
bash download-inchi.sh
cd $RDBASE
mkdir build
cd build
cmake -D RDK_BUILD_INCHI_SUPPORT=ON ..
make
make install
```
* Now download extra setup files. Obtain from https://bitbucket.org/abradley/ccf/downloads/extra_files.zip. Make sure all the paths are appropriate (assumes install in /usr/local).
```
cp isotope.js /usr/local/CCF/src/WebApp/OOMMPPAA/static/OOMMPPAA/isotope.min.js
cp run_gunicorn.bash /usr/local/CCF/run_gunicorn.bash
cp personalsettings.py /usr/local/CCF/src/WebApp/WebApp/personalsettings.py
```
* Note that by default, CCF runs ON 127.0.0.1:8000 -> change in nginx config files as necessary
```
cp nginx.conf /etc/nginx/sites-available/Cocoa
ln -s /etc/nginx/sites-available/Cocoa /etc/nginx/sites-enabled/Cocoa
rm /etc/nginx/sites-enabled/default
```
* Now set up the CCF database
```
su - postgres <<EOF
createdb ccf_db
psql<<EOSQL
ALTER USER POSTGRES PASSWORD 'postgres';
GRANT ALL PRIVILEGES ON DATABASE ccf_db TO postgres;
EOSQL
EOF
# run syncdb to set up the database
cd src/WebApp
python djangorun.py syncdb
```
* Now to run the CCF platform:
```
sudo bash /usr/local/CCF/run_gunicorn.bash
```
