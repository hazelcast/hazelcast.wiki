Features introduced in 4.0 and links to their pull requests.

## LDAP login module (EE)
* https://github.com/hazelcast/hazelcast-enterprise/pull/3114

Two new JAAS login modules are introduced to authenticate against LDAP servers.

## Clean-up JAAS authentication (EE)
* https://github.com/hazelcast/hazelcast/pull/15097
* https://github.com/hazelcast/hazelcast-enterprise/pull/3003

Topics:
* follow JAAS best practices;
* avoid automatic deserialization of custom credentials in the client protocol
* introduce a concept of security roles to distinguish between (a single) connecting side identity and its privileges;
* use Credentials object only for authentication to prevent secrets leaks;
* cleanup Credentials interface;