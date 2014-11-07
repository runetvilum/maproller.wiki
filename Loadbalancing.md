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
> apt-get install haproxy
nano /etc/default/haproxy
ENABLED=1
mv /etc/haproxy/haproxy.cfg{,.original}
nano /etc/haproxy/haproxy.cfg