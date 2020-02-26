root password :b1gr3d123!

CA user: louisca : b1gr3d123!

webserver user: louisweb : b1gr3d123!

With root: dhclient

Check IP: ip addr

firewall-cmd --permanent --add-port=22/tcp

firewall-cmd --reload

Check they can ping each other


##Web Server

yum install httpd -y

firewall-cmd --permanent --add-port=80/tcp

systemctl enable httpd && systemctl start httpd && systemctl status httpd

##CA

`cd /etc/pki/CA`

`touch index.txt `

`echo 1000 > serial `

`openssl genrsa -des3 -out private/cakey.pem 2048 `

_This command generates the private key for the certificate authority. OpenSSL is a toolkit for secure transfer (TLS and SSL). “genrsa” generates an RSA private key and the “des3” specifies how the private key is encrypted with a password. “private/cakey.pem” is the location of the private key. The last number, “2048” is the bit count. -WR_


Passphrase: champ

openssl req -new -x509 -days 365 -key private/cakey.pem -out cacert.pem

Use same organization name!

## Web server again

openssl req -newkey rsa:2048 -keyout websrv.key -out websrv.csr

scp websrv.csr louisca@ipaddress:/tmp

## On CA again

openssl ca -out websrv.crt -infiles websrv.csr

scp it back

## SSL on web server

Move Web Server certificate to: /etc/pki/tls/certs
Move Web server private key to: /etc/pki/tls/private

sudo restorecon -Rv /etc/pki/tls/certs/ to fix broken stuff

yum -y install mod_ssl

Update /etc/httpd/conf.d/ssl.conf file

Update firewall to allow port 443 + reload firewall

Restart httpd

https://serverip

Take screenshot 




