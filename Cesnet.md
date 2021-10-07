<pre>
cd /usr/local/share/ca-certificates
wget -O TERENA_SSL_CA_3.crt https://pki.cesnet.cz/certs/TERENA_SSL_CA_3.pem
update-ca-certificates

cd /usr/local/share/ca-certificates
wget -O GEANT_OV_RSA_CA_4.crt https://pki.cesnet.cz/_media/certs/geant_ov_rsa_ca_4.pem
update-ca-certificates
</pre>