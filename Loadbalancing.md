# Design
                    _________        _________
    Proxy          | HAProxy |      | HAProxy |
                   |_________|      |_________|
                        ||               ||
    --------------------\/---------------\/-------------
                     ___   ___   ___
    CouchDB cluster | 1 | | 2 | | 3 |
                    |___| |___| |___|
                     ____________   ____________
                    | TileStream | | TileStream |
    MBTiles cluster |     1      | |     2      |
                    |____________| |____________|
# Servers
* proxy1.kosgis.dk
* proxy2.kosgis.dk
* app1.kosgis.dk
* app2.kosgis.dk
* bigcouch1.kosgis.dk
* bigcouch2.kosgis.dk
* bigcouch3.kosgis.dk
* tilestream1.kosgis.dk
* tilestream2.kosgis.dk

Aller servere oprettes som udgangspunkt hos DigitalOcean i region ams2 (Amsterdam 2) image type $20/mo med private network enabled og ssh key: addin.dk

Password ændres på alle servere:

    passwd

Timezone ændres på alle servere:

    dpkg-reconfigure tzdata

Vælg Europe og derefter Copenhagen

# MBTiles cluster
Vi vil lagre MBTiles redundant på to servere.
Der oprettes to servere mbiles1 og mbtiles2 med backup enabled på mbtiles2. Der vælges ubuntu 14.10 x64.

## Firewall
Tillad kun ssh adgang fra din ip-adresse (udskift myip med din ip-adresse).
```
sudo iptables -P INPUT ACCEPT
sudo iptables -P OUTPUT ACCEPT
sudo iptables -P FORWARD ACCEPT
sudo iptables -F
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
Gem firewall opsætningen
```
sudo apt-get install iptables-persistent
```
Hvis du ændrer i firewall opsætningen så brug kommandoerne:
```
iptables-restore < /etc/iptables/rules.v4
ip6tables-save > /etc/iptables/rules.v6
```
## gluster
Installer gluster:

    apt-get install glusterfs-server

Opret navne på servere

    nano /etc/hosts

### /etc/hosts
```
xxx.xxx.xxx tilestream1.kosgis.dk tilestream1
xxx.xxx.xxx tilestream2.kosgis.dk tilestream2
```
Opret forbindelse fra tilestream1 til tilestream2:

    gluster peer probe tilestream2

Check status fra tilestream2

    gluster peer status

Opret bibliotek til at dele filer:

    mkdir /gluster-storage

Opret forbindelse:

    sudo gluster volume create volume1 replica 2 transport tcp tilestream1:/gluster-storage tilestream2:/gluster-storage force

Start volume1:

    gluster volume start volume1

Opret et mount sted på begge servere:
 
    mkdir /mnt/gluster

Test mount på server tilestream1:

    mount -t glusterfs tilestream1:/volume1 /mnt/gluster

Test mount på server tilestream2:

    mount -t glusterfs tilestream2:/volume1 /mnt/gluster

Automount ved genstart af serveren:

    nano /etc/fstab

### /etc/fstab (tilestream1)

    tilestream1:/volume1 /mnt/gluster glusterfs defaults,_netdev 0 0

### /etc/fstab (tilestream2)

    tilestream2:/volume1 /mnt/gluster glusterfs defaults,_netdev 0 0

> ### Automount virker i ubuntu 14.10, men skal hackes lidt 14.04 og 12.04
```
nano /etc/init/mounting-glusterfs.conf
```
### /etc/init/mounting-glusterfs.conf (Ubuntu 12)
```
exec start wait-for-state WAIT_FOR=static-network-up WAITER=mounting-glusterfs
```
### /etc/init/mounting-glusterfs.conf (Ubuntu 14)
```
exec start wait-for-state WAIT_FOR=networking WAITER=mounting-glusterfs-$MOUNTPOINT
```

## TileStream
TileStream kræver node.js version 0.8
```
curl https://raw.githubusercontent.com/creationix/nvm/v0.16.0/install.sh | bash
source ~/.profile
nvm install 0.8.28
```
Hent TileStream
```
apt-get install -y git build-essential 
git clone https://github.com/mapbox/tilestream.git
cd tilestream
npm install
nano config.json
```
### tilestream/config.json
```
{
  "host": ["*.data.kosgis.dk"],
  "tilePort": 8888,
  "uiPort": 8888,
  "tiles": "/mnt/gluster/tiles",
  "subdomains": "a,b,c"
}
```
> bemærk i haproxy skal der indsættes:
```
reqirep ^Host: Host:\ 127.0.0.1
```

Start TileStream automatisk med et upstart script:

    nano /etc/init/tilestream.conf

#### /etc/init/tilestream.conf
```
# tilestream.conf

description "A high performance tile server and simple web viewer for MBTiles files."
env PATH=/root/.nvm/v0.8.28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
start on stopped networking
stop on runlevel [016]

limit nofile 1000000 1000000

script
  chdir /root/tilestream
  NODE_ENV=production exec node ./index.js start --config config.json  
end script

respawn
```

TileStream start nu automatisk ved genstart.

For at starte manuelt:

    start tilestream

Se log fil:

    cat /var/log/upstart/tilestream.log    


# CouchDB cluster
Data lagres redundant i et BigCouch cluster. Der anvendes tre nodes (servere) med standard indstillingerne:
* q=8, databaser splittes op i 8 dele som fordeles i clustered
* n=3, der lagres tre kopier af data, en på hver node
* w=2, der skal lagres to kopier før der returneres OK
* r=2, der skal læses to kopier før der returneres OK

Dette sikre at én node kan lukkes ned uden det påvirker løsningen.

Der oprettes tre servere bigcouch1, bigcouch2 og bigcouch3, ubuntu 12.04.5 x64
## Firewall
Tillad kun ssh adgang fra din ip-adresse (udskift myip med din ip-adresse).
```
sudo iptables -P INPUT ACCEPT
sudo iptables -P OUTPUT ACCEPT
sudo iptables -P FORWARD ACCEPT
sudo iptables -F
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
Gem firewall opsætningen
```
sudo apt-get install iptables-persistent
```
Hvis du ændrer i firewall opsætningen så brug kommandoerne:
```
iptables-restore < /etc/iptables/rules.v4
ip6tables-save > /etc/iptables/rules.v6
```
Opret navne på servere

    nano /etc/hosts

### /etc/hosts
```
xxx.xxx.xxx bigcouch1.kosgis.dk bigcouch1
xxx.xxx.xxx bigcouch2.kosgis.dk bigcouch2
xxx.xxx.xxx bigcouch3.kosgis.dk bigcouch3
```
## BigCouch
Installer BigCouch
```
echo "deb http://packages.cloudant.com/ubuntu `lsb_release -cs` main" | tee /etc/apt/sources.list.d/cloudant.list
apt-get update
apt-get upgrade
apt-get install -y git build-essential
apt-get install bigcouch
```
Rediger konfigurations filer.

    nano /opt/bigcouch/etc/vm.args

Tilføj name på serveren og udskift monster med din egen secret.

### /opt/bigcouch/etc/vm.args
```
# Each node in the system must have a unique name.  A name can be short
# (specified using -sname) or it can by fully qualified (-name).  There can be
# no communication between nodes running with the -sname flag and those running
# with the -name flag.
-name bigcouch@bigcouch1.kosgis.dk

# All nodes must share the same magic cookie for distributed Erlang to work.
# Comment out this line if you synchronized the cookies by other means (using
# the ~/.erlang.cookie file, for example).
-setcookie monster

# Tell SASL not to log progress reports
-sasl errlog_type error

# Use kernel poll functionality if supported by emulator
+K true

# Start a pool of asynchronous IO threads
+A 16

# Comment this line out to enable the interactive Erlang shell on startup
+Bd -noinput
```
Tilføj admin konto, udskift password med dit password, udskift uuid med en ny universal unique identifier:

    nano /opt/bigcouch/etc/local.ini

### /opt/bigcouch/etc/local.ini
```
[admins]
admin = password

[couch_httpd_auth]
secret = uuid

[httpd_global_handlers]
_fti = {couch_httpd_proxy, handle_proxy_req, <<"http://127.0.0.1:5985">>}

[httpd] 
enable_cors = true

[cors]
origins = *
credentials = true
methods = GET, PUT, POST, HEAD, DELETE
headers = accept, authorization, content-type, origin, referer
```

Genstart BigCouch:

    sv restart bigcouch

Tilføj node 2 og 3 til node 1:

    curl -X PUT http://localhost:5986/nodes/bigcouch@bigcouch2.kosgis.dk -d {}
    curl -X PUT http://localhost:5986/nodes/bigcouch@bigcouch3.kosgis.dk -d {}

Test sammenkobling af noder:

    curl -X GET http://localhost:5984/_membership

## Forbered web administation
Opret admin database og sikkerhed så det kun er admin brugere som kan se og rette data.

    curl -X PUT http://localhost:5984/admin -u admin:password
    curl -X PUT http://localhost:5984/admin/_security -d '{ "admins": { "names": [ ], "roles": [ "_admin"  ] }, "members": { "names": [ ], "roles": [ "_admin" ] }}' -u admin:password

Opret www database og sikkerhed så det kun er admin brugere som kan rette.

    curl -X PUT http://localhost:5984/www -u admin:password
    curl -X PUT http://localhost:5984/www/_security -d '{ "admins": { "names": [ ], "roles": [ "_admin" ] }, "members": { "names": [ ], "roles": [ ] }}' -u admin:password

## node.js api webservices
Installer node.js version 0.10.33
```
curl https://raw.githubusercontent.com/creationix/nvm/v0.16.0/install.sh | bash
source ~/.profile
nvm install 0.10.33
```

Opret bibliotek:

    mkdir nodejs
    cd nodejs

Kopier script:

    git clone http://github.com/runetvilum/maproller-api.git
    cd maproller-api
    npm install
    npm install ejs

Ret konfiguration

    nano config.json

Ret transport, porte og passwords

### /root/nodejs/maproller-api/config.json
```
{
    "transport": {
        "host": "send.one.com",
        "auth": {
            "user": "username",
            "pass": "password"
        }
    },
    "couchdb": {
        "user": "admin",
        "password": "password",
        "port5986": "5986",
        "port5984": "5984"
    },
    "kms": {
        "user": "username",
        "password": "password"
    }
}

eller

{
    "transport": {
        "host": "localhost",
        "ignoreTLS": true
    },
    "couchdb": {
        "user": "admin",
        "password": "password",
        "port5986": "5986",
        "port5984": "5984"
    },
    "kms": {
        "user": "username",
        "password": "password"
    }
}

eller

{
    "transport": {
        "service": "Gmail",
        "auth": {
            "user": "username",
            "pass": "password"
        }
    },
    "couchdb": {
        "user": "admin",
        "password": "password",
        "port5986": "5986",
        "port5984": "5984"
    },
    "kms": {
        "user": "username",
        "password": "password"
    }
}

```
Automatisk start af script ved genstart af server:

    nano /etc/init/maproller-api.conf

### /etc/init/maproller-api.conf
```
# maproller-api.conf
description "api web service for maproller"
env PATH=/root/.nvm/v0.10.33/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
start on stopped networking
stop on runlevel [016]
limit nofile 1000000 1000000
script
  chdir /root/nodejs/maproller-api
  NODE_ENV=production exec node ./index.js --config=config.json  
end script
```
# Proxy
Der oprettes to servere så der er en failover, proxy1 og proxy2 med ubuntu 14.10 x64.

Opdater systemet:

    apt-get update
    apt-get upgrade

Opret navne på servere med de private ip-adresser:

    nano /etc/hosts

### /etc/hosts
```
xxx.xxx.xxx tilestream1
xxx.xxx.xxx tilestream2
xxx.xxx.xxx bigcouch1
xxx.xxx.xxx bigcouch2
xxx.xxx.xxx bigcouch3
```

Installer HAProxy:

    apt-get install haproxy

Rediger konfigurationen så HAProxy er aktiveret:

    nano /etc/default/haproxy

### /etc/default/haproxy
```
# Defaults file for HAProxy
#
# This is sourced by both, the initscript and the systemd unit file, so do not
# treat it as a shell script fragment.

# Change the config file location if needed
#CONFIG="/etc/haproxy/haproxy.cfg"

# Add extra flags here, see haproxy(1) for a few options
#EXTRAOPTS="-de -m 16"
ENABLED=1
```

Lav en backup af konfigurations filen:

    mv /etc/haproxy/haproxy.cfg{,.original}

Rediger konfigurations filen:

    nano /etc/haproxy/haproxy.cfg

### haproxy.cfg
```
# Licensed under the Apache License, Version 2.0 (the "License"); you may not
# use this file except in compliance with the License. You may obtain a copy of
# the License at
#
#   http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS, WITHOUT
# WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the
# License for the specific language governing permissions and limitations under
# the License.

global
        maxconn 512
        spread-checks 5

defaults
        mode http
        log global
        monitor-uri /_haproxy_health_check
        option log-health-checks
        option httplog
        balance roundrobin
        option forwardfor
        option redispatch
        retries 4
        option http-server-close
        timeout client 150000
        timeout server 3600000
        timeout connect 500

        stats enable
        stats scope .
        stats uri /_stats

frontend http-in
         # This requires HAProxy 1.5.x
         # bind *:$HAPROXY_PORT
         bind *:80
         #acl couchdb path_beg /couchdb
         #acl www hdr_dom(Host) -i maproller.org
         acl lucene path_beg /_fti
         acl users path_beg /users
         acl api path_beg /api
         #use_backend maproller if www !api !couchdb
         #use_backend couchdblucene if { path_beg /_fti }
         #use_backend couchdbapi if  { path_beg /api }
         acl tilestream hdr_dom(Host) -i tilestream.maproller.org
         #use_backend tilestream if  { path_beg /tilestream }
         use_backend tilestream if  tilestream
         use_backend couchdbapi if  api
         use_backend couchdblucene if  lucene
         use_backend couchdbusers if  users

         default_backend couchdb
         #default_backend tilestream

#backend maproller
#         reqrep ^([^\ :]*)\ /(.*)     \1\ /www/_design/app/_rewrite/\2 
#         server couchdb1 10.129.174.73:5984 check inter 5s
#         server couchdb2 10.129.173.106:5984 check inter 5s
backend couchdb
         #acl isCouchdb path_beg /couchdb
         reqrep ^([^\ :]*)\ /(.*)              \1\ /www/_design/app/_rewrite/\2  unless { path_beg /couchdb  } 
         reqrep ^([^\ :]*)\ /couchdb[/]?(.*)   \1\ /\2  if { path_beg /couchdb }
#         server couchdb1 10.129.174.73:5984 check inter 5s
#         server couchdb2 10.129.173.106:5984 check inter 5s
         server bigcouch1 10.129.147.228:5984 check inter 5s
         server bigcouch2 10.129.147.227:5984 check inter 5s

backend couchdblucene
#         server couchdb1 10.129.174.73:5986 check inter 5s
#         server couchdb2 10.129.173.106:5986 check inter 5s
         server bigcouch1 10.129.147.228:5986 check inter 5s
         server bigcouch2 10.129.147.227:5986 check inter 5s

backend couchdbusers
         reqrep ^([^\ :]*)\ /users[/]?(.*)   \1\ /\2  if { path_beg /users }
#         server couchdb1 10.129.174.73:5986 check inter 5s
#         server couchdb2 10.129.173.106:5986 check inter 5s
         server bigcouch1 10.129.147.228:5986 check inter 5s
         server bigcouch2 10.129.147.227:5986 check inter 5s

backend couchdbapi
#         server couchdb1 10.129.174.73:4000 check inter 5s
#         server couchdb2 10.129.173.106:4000 check inter 5s
         server bigcouch1 10.129.147.228:4000 check inter 5s
         server bigcouch2 10.129.147.227:4000 check inter 5s

backend tilestream
         #reqirep ^Host: Host:\ 127.0.0.1
         #reqrep ^([^\ :]*)\ /tilestream[/]?(.*)   \1\ /\2
#         server couchdb1 10.129.174.73:8888 check inter 5s
#         server couchdb2 10.129.173.106:8888 check inter 5s
         server bigcouch1 10.129.147.228:8888 check inter 5s
         server bigcouch2 10.129.147.227:8888 check inter 5s
```

HAProxy starter automisk ved genstart.

For at Starte HAProxy manuelt

    service haproxy start

## Firewall
Tillad adgang på port 80 og kun ssh adgang fra din ip-adresse (udskift myip med din ip-adresse).
```
sudo iptables -P INPUT ACCEPT
sudo iptables -P OUTPUT ACCEPT
sudo iptables -P FORWARD ACCEPT
sudo iptables -F
sudo iptables -A INPUT -p tcp -s myip --dport 22 -i eth0 -j ACCEPT
sudo iptables -A OUTPUT -p tcp -d myip --sport 22 -o eth0 -m state --state ESTABLISHED -j ACCEPT
sudo iptables -A INPUT -i lo -j ACCEPT
sudo iptables -A OUTPUT -o lo -j ACCEPT
sudo iptables -I OUTPUT -o eth0 -d 0.0.0.0/0 -j ACCEPT
sudo iptables -I INPUT -i eth0 -m state --state ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A INPUT -i eth0 -p tcp --dport 80 -m state --state NEW,ESTABLISHED -j ACCEPT
sudo iptables -A OUTPUT -o eth0 -p tcp --sport 80 -m state --state ESTABLISHED -j ACCEPT
sudo iptables -A INPUT -i eth1 -j ACCEPT
sudo iptables -A OUTPUT -o eth1 -j ACCEPT
sudo iptables -P INPUT DROP
sudo iptables -P OUTPUT DROP
sudo iptables -P FORWARD DROP
```
Gem firewall opsætningen
```
sudo apt-get install iptables-persistent
```
Hvis du ændrer i firewall opsætningen så gem ændringerne med kommandoerne:
```
iptables-save > /etc/iptables/rules.v4
ip6tables-save > /etc/iptables/rules.v6
```
Firewall opsætningen kan restores med kommandoerne:
```
iptables-restore < /etc/iptables/rules.v4
ip6tables-restore < /etc/iptables/rules.v6

```