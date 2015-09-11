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
                     _______________   _______________
                    | elasticsearch | | Elasticsearch |
    Elasticsearch   |       1       | |       2       |
    cluster         |_______________| |_______________|
                     ___________
    Email           |   email   |
                    |___________|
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
* elasticsearch1.kosgis.dk
* elasticsearch2.kosgis.dk
* email.kosgis.dk

Aller servere oprettes som udgangspunkt hos DigitalOcean i region ams2 (Amsterdam 2) image type $20/mo med private network enabled og ssh key: addin.dk

Password ændres på alle servere:

    passwd

Timezone ændres på alle servere:

    dpkg-reconfigure tzdata

Vælg Europe og derefter Copenhagen

Update

    apt-get update

# Email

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

    nano /etc/hosts
    10.129.xxx.yyy proxy.kosgis.dk proxy
    10.129.xxx.yyy proxy.kosgis.dk proxy
    10.129.xxx.yyy tilestream1.kosgis.dk tilestream1
    10.129.xxx.yyy tilestream2.kosgis.dk tilestream2

Opret et mount sted på alle tre servere:
 
    mkdir /mnt/gluster

Test mount:

    mount -t glusterfs tilestream1:/volume1 /mnt/gluster

Opret bibliotek:

    mkdir /mnt/gluster/tiles

Test at biblioteket kan ses på de andre servere:

    ls /mnt/gluster

Automount ved genstart af serveren:

    nano /etc/fstab

### /etc/fstab

    tilestream1:/volume1 /mnt/gluster glusterfs defaults,_netdev 0 0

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

    apt-get install -y git build-essential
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

    nano /etc/init/follow.conf

### /etc/init/follow.conf
```
# follow.conf
start on (started networking)
stop on shutdown
respawn
description "email service for maproller"
env PATH=/root/.nvm/v0.10.33/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
script
  chdir /root/nodejs/maproller-api
  NODE_ENV=production exec node ./index2.js --config=config.json
end script
```

Start api service:

    start follow


# ElasticSearch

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

    nano /etc/hosts
    10.129.xxx.yyy proxy.kosgis.dk proxy
    10.129.xxx.yyy proxy.kosgis.dk proxy
    10.129.xxx.yyy elasticsearch1.kosgis.dk elasticsearch1
    10.129.xxx.yyy elasticsearch2.kosgis.dk elasticsearch2

    wget -qO - http://packages.elasticsearch.org/GPG-KEY-elasticsearch | sudo apt-key add -

Add the following to your /etc/apt/sources.list to enable the repository

    echo "deb http://packages.elastic.co/elasticsearch/1.6/debian stable main" | sudo tee -a /etc/apt/sources.list.d/elasticsearch-1.6.list


Run apt-get update and the repository is ready for use. You can install it with :

    apt-get update && apt-get install elasticsearch

Oracle JDK

    sudo add-apt-repository ppa:webupd8team/java
    sudo apt-get update
    sudo apt-get install oracle-java8-installer

Vælg Oracle version
    
    update-alternatives --config java

Test version    

    java -version

Installer CouchDB plugin:

    /usr/share/elasticsearch/bin/plugin -install elasticsearch/elasticsearch-river-couchdb/2.6.0

Installer head plugin:

    /usr/share/elasticsearch/bin/plugin --install mobz/elasticsearch-head

Start som en service:

    sudo update-rc.d elasticsearch defaults 95 10

Ret konfiguration

    nano /etc/elasticsearch/elasticsearch.yml

    node.name: "elasticsearch1"
    network.host: _eth1:ipv4_
    discovery.zen.ping.multicast.enabled: false
    discovery.zen.ping.unicast.hosts: ["elasticsearch1:9300", "elasticsearch2:9300"]
    bootstrap.mlockall: true

    nano /etc/default/elasticsearch

    ES_HEAP_SIZE=4g
    MAX_LOCKED_MEMORY=unlimited

Start
    
    sudo /etc/init.d/elasticsearch start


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

    add-apt-repository ppa:semiosis/ubuntu-glusterfs-3.5
    apt-get update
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
  "tiles": "/gluster-storage/tiles",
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
respawn
script
  chdir /root/nodejs/maproller-api
  NODE_ENV=production exec node ./index.js --config=config.json  
end script
```

Start api service:

    start maproller-api

På én af serverne:

    npm install -g grunt-cli
    grunt

## Mount tilestream

    apt-get install python-software-properties
    add-apt-repository ppa:semiosis/ubuntu-glusterfs-3.5
    apt-get update
    apt-get install glusterfs-client

Opret et mount sted på alle tre servere:
 
    mkdir /mnt/gluster

Test mount:

    mount -t glusterfs tilestream1:/volume1 /mnt/gluster

Opret bibliotek:

    mkdir /mnt/gluster/tiles

Test at biblioteket kan ses på de andre servere:

    ls /mnt/gluster

Automount ved genstart af serveren:

    nano /etc/fstab

### /etc/fstab

    tilestream1:/volume1 /mnt/gluster glusterfs defaults,_netdev 0 0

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

# Proxy
Der oprettes to servere så der er en failover, proxy1 og proxy2 med ubuntu 14.10 x64.

Opdater systemet:

    apt-get update
    apt-get upgrade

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

Opret navne på servere med de private ip-adresser:

    nano /etc/hosts

### /etc/hosts
```
xxx.xxx.xxx tilestream1
xxx.xxx.xxx tilestream2
xxx.xxx.xxx bigcouch1
xxx.xxx.xxx bigcouch2
xxx.xxx.xxx bigcouch3
xxx.xxx.xxx elasticsearch1
xxx.xxx.xxx elasticsearch2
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
global
        log /dev/log    local0
        log /dev/log    local1 notice
        chroot /var/lib/haproxy
        stats socket /run/haproxy/admin.sock mode 660 level admin
        stats timeout 30s
        user haproxy
        group haproxy
        daemon

        # Default SSL material locations
        ca-base /etc/ssl/certs
        crt-base /etc/ssl/private

        # Default ciphers to use on SSL-enabled listening sockets.
        # For more information, see ciphers(1SSL).
        ssl-default-bind-ciphers kEECDH+aRSA+AES:kRSA+AES:+AES256:RC4-SHA:!kEDH:!LOW:!EXP:!MD5:!aNULL:!eNULL

        maxconn 2000

defaults
        log     global
        mode    http
        option  httplog
        option  dontlognull
        timeout connect 5000
        timeout client  50000
        timeout server  50000
        errorfile 400 /etc/haproxy/errors/400.http
        errorfile 403 /etc/haproxy/errors/403.http
        errorfile 408 /etc/haproxy/errors/408.http
        errorfile 500 /etc/haproxy/errors/500.http
        errorfile 502 /etc/haproxy/errors/502.http
        errorfile 503 /etc/haproxy/errors/503.http
        errorfile 504 /etc/haproxy/errors/504.http

        balance roundrobin
        option forwardfor
        option redispatch

frontend http
        bind *:80
        use_backend api if { path_beg /api }
        use_backend elasticsearch if { path_beg /es }
        acl tilestream hdr_dom(Host) -i tilestream.data.kosgis.dk
        use_backend tilestream if tilestream
        default_backend couchdb

backend api
        server bigcouch1 bigcouch1:4000 check inter 5s
        server bigcouch2 bigcouch2:4000 check inter 5s
        server bigcouch3 bigcouch3:4000 check inter 5s

backend couchdb
        reqrep ^([^\ :]*)\ /(.*)              \1\ /www/_design/data/_rewrite/\2  unless { path_beg /couchdb  }
        reqrep ^([^\ :]*)\ /couchdb[/]?(.*)   \1\ /\2  if { path_beg /couchdb }
        server bigcouch1 bigcouch1:5984 check inter 5s
        server bigcouch2 bigcouch2:5984 check inter 5s
        server bigcouch3 bigcouch3:5984 check inter 5s

backend tilestream
        reqirep ^Host: Host:\ 127.0.0.1
        server tilestream1 tilestream1:8888 check inter 5s
        server tilestream2 tilestream2:8888 check inter 5s

backend elasticsearch
        reqrep ^([^\ :]*)\ /es[/]?(.*)   \1\ /\2
        server elasticsearch1 elasticsearch1:9200 check inter 5s
        server elasticsearch2 elasticsearch2:9200 check inter 5s
```

HAProxy starter automisk ved genstart.

For at Starte HAProxy manuelt

    service haproxy start