These classes should be checked that all structures and fields have been covered. This list can be used as a checklist when adding new configuration types. This is an exhaustive list of places which deal with configuration. **Actual cases of adding or altering configuration may or may not need to change each one, it depends on how the configuration will be used and which config features will be supported (e.g. will dynamic config be supported or not, is the config only on member or is it also set on the client).**

#### Dynamic config
- `ClientDynamicClusterConfig` and `DynamicConfigurationAwareConfig`
- `ConfigurationService`
- `ClusterWideConfigurationService`, `ClusterWideConfigurationService#registerConfigLocally`

#### Permissions
- `PermissionConfig`
- `com.hazelcast.security.SecurityUtil#createPermission`
- `com.hazelcast.security.SecurityUtilTest#testCreatePermission()`
- `com.hazelcast.security.permission.ActionConstants#PERMISSION_FACTORY_MAP`
- `com.hazelcast.client.security.ClientSecurityTest`

#### Hazelcast Member config
- add or update read-only config in `com.hazelcast.internal.config.*ReadOnly`
- `hazelcast-config-4.y.xsd`
- `MemberDomConfigProcessor`, `YamlMemberDomConfigProcessor` (only if YAML needs to derive)
- XML & YAML tests: `AbstractConfigBuilderTest` -> `[XML&Yaml]ConfigBuilderTest`
  - XML-specific tests: `XmlOnlyConfigBuilderTest` 
  - YAML-specific tests: `YamlOnlyConfigBuilderTest`
- `ConfigXmlGenerator`, `ConfigXmlGeneratorTest`
- `ConfigCompatibilityChecker` (used by `ConfigDefaultsTest`, `XmlOnlyConfigBuilderTest#testConfig2Xml2FullConfig` and 
`XmlOnlyConfigBuilderTest#testConfig2Xml2FullConfig_withAdvancedNetworkConfig` and `XmlOnlyConfigBuilderTest#testConfig2Xml2DefaultConfig`)
- full configs:
  - `hazelcast-fullconfig-without-network.[xml&yaml]` (included into the two below)
  - `hazelcast-fullconfig.[xml&yaml]`
  - `hazelcast-fullconfig-advanced-network-config.[xml&yaml]`
- `hazelcast-default.[xml&yaml]` and `hazelcast-full-example.[xml&yaml]`
- if you have permissions, also add them to 
  - the `permissions` type in the `hazelcast-config-4.y.xsd`. 
  - `MemberDomConfigProcessor#handleSecurityPermissions`
  - `hazelcast-fullconfig-without-network.[xml&yaml]` (verified by `AbstractConfigBuilderTest#testAllPermissionsCovered`)

##### Verify
- equality of xml and yaml files: `XmlYamlConfigBuilderEqualsTest` (relies on `ConfigXmlGenerator`)
- declarative config tests (in intellij):
  - Test kind: Pattern
  - Pattern: `^.*Yaml.*Test$||com.hazelcast.config.yaml.W3cDomTest||com.hazelcast.config.ServiceConfigTest||^.*Xml.*Test$||^.*XML.*Test$`

#### Hazelcast Client config
- `ClientConfig`
- `hazelcast-client-config-4.y.xsd`
- `hazelcast-client-full.[xml&yaml]`
- `hazelcast-client-full-example.[xml&yaml]`
- `ClientDomConfigProcessor` , `YamlClientDomConfigProcessor` (only if YAML needs to derive)
- `ClientConfigSections` (for root client configs)
- `AbstractClientConfigBuilderTest`
- `ClientConfigXmlGenerator` and its test `ClientConfigXmlGeneratorTest`
- `FailoverClientConfigSupport` and its test `FailoverConfigTest`

#### JSON
- check if there is a corresponding JSON DTO, e.g. `MapConfigDTO` where the field needs to be added

#### Hazelcast Spring config
- `hazelcast-spring-4.y.xsd`
- `SpringXmlConfigBuilder`, `fullConfig-applicationContext-hazelcast.xml` and `TestFullApplicationContext`
  - add under root element to be able to create an instance of the data structure declaratively (see [here](https://github.com/mmedenjak/hazelcast/blob/0af05865db41d35e21a1e65776ff198c37f12d41/hazelcast-spring/src/test/resources/com/hazelcast/spring/fullConfig-applicationContext-hazelcast.xml#L607-L624)). If added here, also add in `HazelcastNamespaceHandler`
  - if you have permissions, also add them to `hazelcast-spring-4.y.xsd`  under `client-permissions` element.

#### Hazelcast Spring client config
- `TestClientApplicationContext`
- `HazelcastClientBeanDefinitionParser`
- `node-client-applicationContext-hazelcast.xml`
- `hazelcast-spring-4.y.xsd`
