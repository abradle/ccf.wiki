Welcome to the ccf wiki!

###Set up the environment as root
```
#!bash
apt-get update
apt-get upgrade -y
apt-get install -y wget build-essential libpq-dev python-dev python-numpy git python-setuptools vim flex bison cmake sqlite3 libsqlite3-dev libboost-dev openbabel libboost-python-dev libboost-regex-dev python-matplotlib python-openbabel python-pip nginx libjpeg8 libjpeg62-dev libfreetype6 libfreetype6-dev unzip python-scipy
apt-get install -y python-psycopg2
apt-get install postgresql postgresql-contrib -y
easy_install ipython Django==1.5.0 tornado
pip install gunicorn django-jfu djutils south django_concurrent_server
```
###Now pull the code as the user you wanat to run it as
```
###NEEDS TO INSERT BITBUCKET USERNAME
mkdir /usr/local/CHOC && git clone https://$USERNAME@bitbucket.org/abradley/ccf.git /usr/local/CHOC && cd /usr/local/CHOC
mkdir /usr/local/CHOC/logs/
```
###INSTALL RDKIT
```
#!bash
mkdir /usr/local/RDKit && cd /usr/local/RDKit && git clone https://github.com/rdkit/rdkit.git
```
###ADD THE FOLLOWING ENV VARS
```
#!bash
export RDBASE=/usr/local/RDKit/rdkit
export LD_LIBRARY_PATH=$RDBASE/lib:$RDBASE/Code/JavaWrappers/gmwrapper:$LD_LIBRARY_PATH
export PYTHONPATH=$RDBASE/lib:$RDBASE:PYTHONPATH
```
###NOW DO THIS (AFTER SOURCING THESE ENV VARS)
```
#!bash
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
###Now download these extra setup files - from https://bitbucket.org/abradley/ccf/downloads/extra_files.zip. Make sure all the paths are appropriate (assumes install in /usr/local).
```
cp isotope.js /usr/local/CHOC/src/WebApp/OOMMPPAA/static/OOMMPPAA/isotope.min.js
cp run_gunicorn.bash /usr/local/CHOC/run_gunicorn.bash
cp personalsettings.py /usr/local/CHOC/src/WebApp/WebApp/personalsettings.py
```
### BY DEFAULT RUNS ON 127.0.0.1:8000 -> change in config file
```
cp nginx.conf /etc/nginx/sites-available/Cocoa
ln -s /etc/nginx/sites-available/Cocoa /etc/nginx/sites-enabled/Cocoa
rm /etc/nginx/sites-enabled/default
```
###Now set up the database
```
su - postgres <<EOF
createdb ccf_db
psql<<EOSQL
ALTER USER POSTGRES PASSWORD 'postgres';
GRANT ALL PRIVILEGES ON DATABASE ccf_db TO postgres;
EOSQL
EOF
# run syncdb to set up the database
python djangorun.py /usr/local/CHOC/src/WebApp/djangorun.py syncdb
```
###Now to run the server:
```
sudo bash /usr/local/CHOC/run_gunicorn.bash
```
