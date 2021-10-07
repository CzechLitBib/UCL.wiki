<pre>
cd /usr/local/share/ca-certificates
wget -O TERENA_SSL_CA_3.crt https://pki.cesnet.cz/certs/TERENA_SSL_CA_3.pem
update-ca-certificates

cd /usr/local/share/ca-certificates
wget -O USERTrust_RSA_Certification_Authority.crt https://pki.cesnet.cz/certs/USERTrust_RSA_Certification_Authority.pem
update-ca-certificates
</pre>