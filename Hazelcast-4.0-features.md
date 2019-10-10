Features introduced in 4.0 and links to their pull requests.

### Security Configuration changes
* https://github.com/hazelcast/hazelcast/pull/15651
* https://github.com/hazelcast/hazelcast-enterprise/pull/3193

Topics:
* replace `<group>` configuration by simple `<cluster-name>`
* introduce the concept of security realms
* add typed authentication and identity configuration (e.g. `<ldap>` authentication, `<token>` identity)
* use similar identity configuration in client config

### LDAP-based authentication (EE)
* https://github.com/hazelcast/hazelcast-enterprise/pull/3114

Two new JAAS login modules are introduced to authenticate against LDAP servers.

### X.509-based authentication (EE)
* https://github.com/hazelcast/hazelcast/pull/15106
* https://github.com/hazelcast/hazelcast-enterprise/pull/3006

Summary:
* Make TLS peer certificate chain available for later reuse;
* Provide JAAS Callback to retrieve the peer's TLS certificate chain in login modules;
* Provide out-of-the box login module which can parse Principal names from attribute(s) in the client certificates

### Clean-up JAAS authentication (EE)
* https://github.com/hazelcast/hazelcast/pull/15097
* https://github.com/hazelcast/hazelcast-enterprise/pull/3003

Topics:
* follow JAAS best practices;
* avoid automatic deserialization of custom credentials in the client protocol
* introduce a concept of security roles to distinguish between (a single) connecting side identity and its privileges;
* use Credentials object only for authentication to prevent secrets leaks;
* cleanup Credentials interface;

### Client protocol robustness
* https://github.com/hazelcast/hazelcast/pull/15396
* https://github.com/hazelcast/hazelcast-enterprise/pull/3100

Introduce message size limit for unauthenticated connections.