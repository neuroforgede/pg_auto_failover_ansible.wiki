# How to setup HAProxy

This repository ships with xinet.d for easy http based detection of primaries and secondaries. While this is fine for secure networks, this is problematic for cases where you have your databases available on public IPs. Following is a good example config for HAProxy that is safe for usage in this case (templated with ansible strings):

## HAProxy config for public facing IPs

### /etc/haproxy/haproxy.cfg

```
global
    maxconn {{ postgres_haproxy_maxconn }}
    external-check
 
defaults
    log global
    mode tcp
    retries 2
    timeout client 30m
    timeout connect 4s
    timeout server 30m
    timeout check 5s
 
listen stats
    mode http
    bind *:{{ postgres_haproxy_stats_port }}
    stats enable
    stats uri /
 
listen ReadWrite
    bind *:{{ postgres_haproxy_readwrite_port }}
    option external-check
    external-check command /etc/haproxy/check_primary.sh
    fullconn {{ postgres_haproxy_maxconn }}
    default-server inter 3s fall 3 rise 2 on-marked-down shutdown-sessions
{% for upstream in postgres_haproxy_nodes %}
    server {{ upstream.name }} {{ upstream.address }} maxconn {{ upstream.maxconn }} check
{% endfor %} 

listen ReadOnly
    bind *:{{ postgres_haproxy_readonly_port }}
    option external-check
    external-check command /etc/haproxy/check_secondary.sh
    fullconn {{ postgres_haproxy_maxconn }}
    default-server inter 3s fall 3 rise 2 on-marked-down shutdown-sessions
{% for upstream in postgres_haproxy_nodes %}
    server {{ upstream.name }} {{ upstream.address }} maxconn {{ upstream.maxconn }} check
{% endfor %} 
```

For this to work we need two more files:

### /etc/haproxy/check_primary.sh

```
#!/bin/bash
VALUE=$(
    PGPASSWORD="{{ postgres_haproxy_check_db_password }}" \
    PGSSLROOTCERT="/data/ansible/certs/{{ postgres_haproxy_check_db_cert_dir }}/rootCA-verification.pem" \
    PGSSLCERT=/data/ansible/certs/{{ postgres_haproxy_check_db_cert_dir }}/server.crt \
    PGSSLKEY=/data/ansible/certs/{{ postgres_haproxy_check_db_cert_dir }}/server.key \
    /usr/bin/psql -t -h "$3" -p "$4" -c "select pg_is_in_recovery()" -X -A -U {{ postgres_haproxy_check_db_user }} "dbname={{ postgres_haproxy_check_db_database | default('template1') }} sslmode={{ postgres_haproxy_check_db_sslmode | default('verify-ca') }}"
)

if [ "$VALUE" == "t" ]
then
    # echo "$0: $3:$4 - standby"
    exit 1
elif [ "$VALUE" == "f" ]
then
    # echo "$0: $3:$4 - primary"
    exit 0
else
    echo "$0: $3:$4 - error"
    exit 255
fi
```

### /etc/haproxy/check_secondary.sh

```
#!/bin/bash
VALUE=$(
    PGPASSWORD="{{ postgres_haproxy_check_db_password }}" \
    PGSSLROOTCERT="/data/ansible/certs/{{ postgres_haproxy_check_db_cert_dir }}/rootCA-verification.pem" \
    PGSSLCERT=/data/ansible/certs/{{ postgres_haproxy_check_db_cert_dir }}/server.crt \
    PGSSLKEY=/data/ansible/certs/{{ postgres_haproxy_check_db_cert_dir }}/server.key \
    /usr/bin/psql -t -h "$3" -p "$4" -c "select pg_is_in_recovery()" -X -A -U {{ postgres_haproxy_check_db_user }} "dbname={{ postgres_haproxy_check_db_database | default('template1') }} sslmode={{ postgres_haproxy_check_db_sslmode | default('verify-ca') }}"
)

if [ "$VALUE" == "t" ]
then
    # echo "$0: $3:$4 - standby"
    exit 0
elif [ "$VALUE" == "f" ]
then
    # echo "$0: $3:$4 - primary"
    exit 1
else
    echo "$0: $3:$4 - error"
    exit 255
fi
```