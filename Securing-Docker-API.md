By default the docker daemon exposes it's API without encryption or authentication. This page describes how to setup TLS encryption and client certificate authentication.

The Jenkins plugin supports both basic username/password and client certificate authentication. The docker daemon directly supports client certificate authentication, which is more secure than username/password and just as easy to setup in the plugin. The following instructions describe how to setup client certificate authentication in the docker daemon and in jenkins.

*Important:* the `-key.pem` files are the secret keys. They must be kept secure. The `-cert.pem` are the public keys.

The docker documentation claims that the OSX openssl does not generate certificates in the format supported by docker. Therefore, be sure to generate the certificates on a Linux box.

# Create Certificates

Create the CA signing certificate, server certificate for the docker daemon, and client certificate for the jenkins master.

## Generate CA certificate

The CA certificate is used to sign the client and server certificate. Any client certificate signed by the CA certificate will be trusted by the docker daemon. The CA cert is also added to the trusted keystore for the jenkins master so the cert from the daemon is trusted by jenkins.

```bash
echo 01 > ca.srl
openssl genrsa -des3 -out ca-key.pem 2048
openssl req -new -x509 -days 3650 -key ca-key.pem -out ca-cert.pem
```

## Generate Server Certificate

The server certificate identifies the docker daemon to the jenkins master. The common name is irrelevant as the docker plugin ignores hostname mismatches. This allows for a dynamic slave pool.

```bash
openssl genrsa -des3 -out server-key.pem 2048
openssl req -subj '/CN=jenkins-docker-slave' -new -key server-key.pem -out server.csr
openssl x509 -req -days 3650 -in server.csr -CA ca-cert.pem -CAkey ca-key.pem -out server-cert.pem
```

Remove pass phrase from server key.

```bash
openssl rsa -in server-key.pem -out server-key.pem
```

## Generate Client Certificate

Generate the certificate that identifies the jenkins master to the docker API.

```bash
openssl genrsa -des3 -out client-key.pem 2048
openssl req -subj '/CN=jenkins-master' -new -key client-key.pem -out client.csr
echo extendedKeyUsage = clientAuth > extfile.cnf
openssl x509 -req -days 3650 -in client.csr -CA ca-cert.pem -CAkey ca-key.pem -out client-cert.pem -extfile extfile.cnf
```

Jenkins only supports the PKCS12 format. Convert the client cert to PKCS12.

```bash
openssl pkcs12 -export -inkey client-key.pem -in client-cert.pem -out client.p12
```

# Configure Jenkins

## Add CA to Key Store on Jenkins Master

On the jenkins master server, add the CA cert to the cacerts keystore. This will ensure that the server certificate presented by the docker daemon is trusted by the jenkins master.

The keytool command is part of the JDK and cacerts file is located at `$JAVA_HOME/lib/security/cacerts`.

```bash
keytool -keystore cacerts -importcert -alias jenkins-docker-build -file ca-cert.pem
```

Restart Jenkins service

```bash
service jenkins restart
```

## Upload Client Certificate to Jenkins

Upload the `client.p12` certificate to the credentials stored in Jenkins. You must be a Jenkins administrator.

## Configure Plugin

In System settings for the associated Docker cloud, enable TLS and select the previously uploaded client certificate to authenticate with.

# Configure Docker

## Install Certificates

Place `server-cert.pem`, `server-key.pem`, and `ca-cert.pem` onto the docker server. In this example, they are placed in `/var/lib/docker`. The docker process runs as root, so set the permissions so only root can read the files.

```bash
chown root:root /var/lib/docker/server-cert.pem
chown root:root /var/lib/docker/server-key.pem
chown root:root /var/lib/docker/ca-cert.pem

chmod 0600 /var/lib/docker/server-cert.pem
chmod 0600 /var/lib/docker/server-key.pem
chmod 0600 /var/lib/docker/ca-cert.pem
```

## Configure Docker Service

Pass the keys to the docker service using the appropriate arguments.

```bash
--tlsverify  # This enables client certificate validation
--tlscacert=/var/lib/docker/ca-cert.pem
--tlscert=/var/lib/docker/server-cert.pem
--tlskey=/var/lib/docker/server-key.pem
```

Example `/etc/sysconfig/docker` for Red Hat/Fedora/CentOS systems:

```bash
# 2376 is the standard port for docker over TLS
other_args="-H tcp://0.0.0.0:2376 -H unix:///var/run/docker.sock"
other_args+="--tlsverify --tlscacert=/var/lib/docker/ca-cert.pem"
other_args+="--tlscert=/var/lib/docker/server-cert.pem --tlskey=/var/lib/docker/server-key.pem"
```

Restart the docker service.

```bash
service docker restart
```