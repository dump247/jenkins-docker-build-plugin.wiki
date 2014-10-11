```bash
# Install docker
yum install -y docker

# 
cat >> /etc/sysconfig/docker <<EOF
other_args="-g /var/lib/docker/data"
other_args="${other_args} -H tcp://0.0.0.0:2376 -H unix:///var/run/docker.sock"
other_args="${other_args} --tlsverify --tlscacert=/usr/lib/docker/cert/ca.pem --tlscert=/usr/lib/docker/cert/server-cert.pem --tlskey=/usr/lib/docker/cert/server-key.pem"
EOF

# Start the docker service
service docker start
```
