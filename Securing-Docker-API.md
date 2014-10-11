By default the docker daemon exposes it's API without encryption or authentication. This page describes how to setup TLS encryption and client certificate authentication.

## Create Certificates

### Generate CA certificate

The CA certificate is used to sign the client and server certificate. Any client certificate signed by the CA certificate will be trusted by the docker daemon.

```bash
echo 01 > ca.srl
openssl genrsa -des3 -out ca-key.pem 2048
openssl req -new -x509 -days 3650 -key ca-key.pem -out ca.pem
```

### Generate Server Certificate

The server certificate identifies the server. The common name is irrelevant as the docker plugin does not verify hostname match. This allows for a dynamic slave pool.

```bash
openssl genrsa -des3 -out server-key.pem 2048
openssl req -subj '/CN=jenkins-docker-slave' -new -key server-key.pem -out server.csr
openssl x509 -req -days 3650 -in server.csr -CA ca.pem -CAkey ca-key.pem -out server-cert.pem
```