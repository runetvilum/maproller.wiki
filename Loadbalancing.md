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
    apt-get install haproxy
    nano /etc/default/haproxy
    ENABLED=1
    mv /etc/haproxy/haproxy.cfg{,.original}
    nano /etc/haproxy/haproxy.cfg
#### haproxy.cfg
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