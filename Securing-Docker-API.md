By default the docker daemon exposes it's API without encryption or authentication. This page describes how to setup TLS encryption and client certificate authentication.

The plugin supports both basic username/password and client certificate authentication. The docker daemon directly supports client certificate authentication, which is more secure than username/password and just as easy to setup in the plugin. The following instructions describe how to setup client certificate authentication in the docker daemon and in jenkins.

## Create Certificates

Create the CA signing certificate, server certificate, and client certificate.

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


### Generate client cert

Generate the certificate that identifies the jenkins master to the docker API.

```bash
openssl genrsa -des3 -out client-key.pem 2048
openssl req -subj '/CN=jenkins-master' -new -key client-key.pem -out client.csr
echo extendedKeyUsage = clientAuth > extfile.cnf
openssl x509 -req -days 3650 -in client.csr -CA ca.pem -CAkey ca-key.pem -out client0cert.pem -extfile extfile.cnf
```

Jenkins only supports the PKCS12 format. Convert the client cert to PKCS12.

```bash
openssl pkcs12 -export -inkey client-key.pem -in client-cert.pem -out client.p12
```