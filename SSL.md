    openssl genrsa -des3 -out server.key 2048
    openssl rsa -in server.key -out server.key.insecure
    mv server.key server.key.secure
    mv server.key.insecure server.key
    openssl req -new -key server.key -out server.csr

Country Name (2 letter code) [AU]:DK
State or Province Name (full name) [Some-State]:Copenhagen
Locality Name (eg, city) []:Copenhagen
Organization Name (eg, company) [Internet Widgits Pty Ltd]:os2geo
Organizational Unit Name (eg, section) []:geo
Common Name (e.g. server FQDN or YOUR name) []:geo.os2geo.dk
Email Address []:admin@os2geo.dk
A challenge password []:
An optional company name []:

    cat server.crs

Bestil hos ssls.com og indtast server.csr
Modtag email med crt

    nano server.crt

Paste indhold fra email

    cat server.key server.crt > /etc/ssl/private/geo.os2geo.dk.pem
