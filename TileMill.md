#timezone
    dpkg-reconfigure tzdata
vælg europe og derefter copenhagen

hvis timezone forkert i postgres:

    update ejerlav set published = published - interval '6 hour';

#Pakker
```
apt-get install git
apt-get install nodejs
apt-get install npm
apt-get install postgresql-9.3-postgis-2.1
apt-get install postgresql-server-dev-9.3
apt-get install python-dev
apt-get install python-pip
apt-get install gdal-bin
apt-get install python-gdal
apt-get install python-mapnik
```
#Python moduler
```
sudo pip install python-dateutil
sudo pip install pytz
```
#Imposm
```
sudo aptitude install build-essential python-dev protobuf-compiler \
    libprotobuf-dev libtokyocabinet-dev python-psycopg2 libgeos-c1
sudo pip install imposm
```
#Postgresql
    nano /etc/postgresql/9.3/main/pg_hba.conf
Ret alt til trust
```
sudo /etc/init.d/postgresql restart
psql -U postgres -c "create database osm;"
psql -U postgres -d osm -f /usr/share/postgresql/9.3/contrib/postgis-2.1/postgis.sql
psql -U postgres -d osm -f /usr/share/postgresql/9.3/contrib/postgis-2.1/spatial_ref_sys.sql
````

    nano /etc/postgresql/9.3/main/postgresql.conf

## /etc/postgresql/9.3/main/postgresql.conf
```
max_connections = 140
shared_buffers = 2GB
work_mem = 16MB
maintenance_work_mem = 1GB
wal_buffers = 8MB
checkpoint_segments = 128
effective_cache_size = 6GB
cpu_tuple_cost = 0.0030
cpu_index_tuple_cost = 0.0010
cpu_operator_cost = 0.0005
fsync = off
checkpoint_timeout = 1h
```
#Tilemill
```
sudo add-apt-repository ppa:developmentseed/mapbox
sudo apt-get update
sudo apt-get install tilemill libmapnik nodejs
nano /etc/tilemill/tilemill.config
````
##/etc/tilemill/tilemill.config
```
{
  "listenHost": "0.0.0.0",
  "coreUrl": "188.226.215.240:20009",
  "tileUrl": "188.226.215.240:20008",
  "files": "/usr/share/mapbox",
  "server": true
}
```

    start tilemill

#osm data for danmark
```
wget http://download.geofabrik.de/europe/denmark-latest.osm.pbf
imposm -U postgres -d osm -m /root/mapbox-osm-bright-5f237ac/imposm-mapping.py \
    --read --write --optimize --deploy-production-tables denmark-latest.osm.pbf
```

#osmbright
```
wget https://github.com/mapbox/osm-bright/zipball/master
apt-get install unzip
unzip master
cd mapbox-osm-bright-5f237ac
wget http://data.openstreetmapdata.com/simplified-land-polygons-complete-3857.zip
wget http://data.openstreetmapdata.com/land-polygons-split-3857.zip
unzip simplified-land-polygons-complete-3857.zip
unzip land-polygons-split-3857.zip
cp configure.py.sample configure.py
nano configure.py
config["importer"] = "imposm"
config["postgis"]["user"]     = "postgres"
config["path"] = path.expanduser("/usr/share/mapbox/project")
./make.py
```
#Firewall
udskift mypi med din IP adresse
```
sudo iptables -P INPUT ACCEPT
sudo iptables -P OUTPUT ACCEPT
sudo iptables -P FORWARD ACCEPT
sudo iptables -F
sudo iptables -A INPUT -p tcp -s 0.0.0.0/0 --dport 20008 -i eth0 -j ACCEPT
sudo iptables -A OUTPUT -p tcp -d 0.0.0.0/0 --sport 20008 -o eth0 -m state --state ESTABLISHED -j ACCEPT
sudo iptables -A INPUT -p tcp -s 0.0.0.0/0 --dport 20009 -i eth0 -j ACCEPT
sudo iptables -A OUTPUT -p tcp -d 0.0.0.0/0 --sport 20009 -o eth0 -m state --state ESTABLISHED -j ACCEPT
sudo iptables -A INPUT -p tcp -s myip --dport 22 -i eth0 -j ACCEPT
sudo iptables -A OUTPUT -p tcp -d myip --sport 22 -o eth0 -m state --state ESTABLISHED -j ACCEPT
sudo iptables -A INPUT -i lo -j ACCEPT
sudo iptables -A OUTPUT -o lo -j ACCEPT
sudo iptables -I OUTPUT -o eth0 -d 0.0.0.0/0 -j ACCEPT
sudo iptables -I INPUT -i eth0 -m state --state ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A INPUT -i eth1 -j ACCEPT
sudo iptables -A OUTPUT -o eth1 -j ACCEPT
sudo iptables -P INPUT DROP
sudo iptables -P OUTPUT DROP
sudo iptables -P FORWARD DROP
```

#Font
Brug filezilla til at kopier matrikel font til /usr/share/fonts/truetype/matrikel

    fc-cache -f -v

List alle fonte

    python -c "from mapnik import FontEngine as e;print '\n'.join(e.instance().face_names())"

#Matrikelkort
https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-14-04
```
sudo -i -u postgres
createdb matrikel
psql -d matrikel -c "CREATE EXTENSION postgis;"
```
ctrl+d logout