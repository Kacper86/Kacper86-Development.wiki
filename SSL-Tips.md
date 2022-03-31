**Commands run within WSL**

## Generating a private key with/without a password.
openssl genrsa -out mykey.pem 2048          #private key without a password
openssl genrsa -aes256 -out mykey.pem 2048  #private key with a password

### How to Verify Password for an Encrypted SSL Certificate Key File
Try decrypting the key with OpenSSL by running: `openssl rsa -in MyKeyfile.key` and type in the password or pass phrase.

Source: https://support.citrix.com/article/CTX120363#:~:text=Try%20decrypting%20the%20key%20with,see%20the%20decrypted%20key%20file.

## Generating CSR

`openssl req -new -out myapplication.csr -key mykey.pem -config openssl.conf`

The content of `openssl.conf` file:
```
[req]
default_bits = 2048
prompt = no
default_md = sha256
req_extensions = req_ext
distinguished_name = dn

[ dn ]
C=Country
ST=ST
L=Location
O=Organization
OU=Organization
emailAddress=it@it.com
CN=my-app-common-name

[ req_ext ]
subjectAltName = @alt_names

[ alt_names ]
DNS.1 = host1
DNS.2 = host2
```