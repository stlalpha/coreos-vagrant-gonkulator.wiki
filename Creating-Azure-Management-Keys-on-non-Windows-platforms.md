Source:  http://ben.lobaugh.net/blog/710/generating-certificates-for-use-with-the-windows-azure-management-api

Creating certs for Azure on linux/osx

openssl req \
  -x509 -nodes -days 365 \
  -newkey rsa:1024 -keyout mycert.pem -out mycert.pem

openssl pkcs12 -export \
  -out mycert.pfx -in mycert.pem \
  -name "My Certificate"

Create .cer

openssl x509 -inform pem -in mycert.pem -outform der -out mycert.cer
 