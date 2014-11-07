# Design
                    _________        _________
    Loadbalancing  | HAProxy |      | HAProxy |
                   |_________|      |_________|
                        ||               ||
    --------------------\/---------------\/-------------
                   ____________     ____________
    Application   | node.js    |   | node.js    |
                  | TileStream |   | TileStream |
                  |____________|   |____________|
                        ||               ||
    --------------------\/---------------\/-------------
                     ___   ___   ___
    CouchDB cluster | 1 | | 2 | | 3 |
                    |___| |___| |___|
                     ___   ___
    MBTiles lager   | 1 | | 2 |
                    |___| |___|
## Loadbalancing
Opret en ubuntu server hos DigitalOcean region ams2 og private network
```
apt-get install haproxy
nano /etc/default/haproxy
ENABLED=1
mv /etc/haproxy/haproxy.cfg{,.original}
nano /etc/haproxy/haproxy.cfg
```
#### haproxy.cfg
```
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
         default_backend couchdbs

backend couchdbs
        server couch1 10.129.173.106:5984 check inter 5s
        server couch2 10.129.174.73:5984 check inter 5s
```
    service haproxy start

### Firewall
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
iptables-restore < /etc/iptables/rules.v4
ip6tables-save > /etc/iptables/rules.v6
```
## Application