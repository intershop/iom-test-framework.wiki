# Integration in projects
TODO:
- how to add the dependency
- build lifecycle

You can add the IOM Test Framework to your project by adding the following dependency to your maven project's `pom.xml`:

```xml
<dependency>
    <groupId>com.intershop.oms</groupId>
    <artifactId>iom-test-framework</artifactId>
    <version>4.0.0</version>
    <scope>test</scope>
</dependency>
```

# Components
The IOM Test Framework consists of two main components - data objects and service handlers. These components are designed to act as an abstraction layer between tests and specific API integrations / processes to enable:
- efficient implementation of automated tests
- version agnostic (regression) testing - changing tests to use a new API version should only require configuration changes with no impact on the code
- reusability of tests across projects

Data objects (sometimes mentioned as "business" objects) represent domain entities such as orders, dispatches and returns. In general they are supposed to be used as pure DTOs, i.e. carrying data without providing business logic, although this is not the case for all objects right now - some do still carry logic - please regard this as implicitly deprecated functionality.
Service Handlers encapsulate business functionality and specific API integrations, e.g. creating orders via OMSOrderServiceHandler or creating dispatches via OMSSupplierServiceHandler. Furthermore there is a so called "database" handler (OMSDbHandler) that encapsulates utility methods and data access functionality currently not covered by regular APIs. 

# Configuration
Configuration of the test framework is based on Microprofile Config. Primarily the framework should be configured via YAML file, in addition it is possible to set/override config properties via environment variables and system properties.

## Defining the config file
By default the test framework will look for `testframework-config.yaml` in the current working directory. This can be overridden by defining a (relative/absolute) path to the yaml file and specifying it in the system property `is.oms.testframework.configfile`. 

Example:
```
mvn test -Dis.oms.testframework.configfile=path/to/config.yaml
```
This "main" config file is supposed to hold all configurations that are valid across different environments (local, ci).

## YAML structure - FULL example
The YAML contains a `testframework` block as root, with servicetype-specific service configurations as child nodes.

Example:
```yaml
testframework:
  database:
    default:
      version: "V1"
      endpoint:
        host: "localhost:5432"
      username: "oms_user"
      password: "OmsDB"
      parameters:
        dbName: "oms_db"
  order-service:
    MyOrderServiceV1_2:
      version: "V1_2"
      username: "admin"
      password: "!InterShop00!"
      endpoint:
        host: "localhost"
        port: 58080
        protocol: "http"
    alternative:
      version: "V2_2"
      bearerAuthToken: "some.bearer.token"
      endpoint:
        host: "remotehost"
        port: 443
        protocol: "https"
  client-logging: True
  jwt-secret: "ABCDEF12345"
```
The example above includes:
- a DbHandler called "default", pointing to a local database
- an OrderHandler called "MyOrderServiceV1_2", pointing to a local Order Service versioned as "V1_2"
- an OrderHandler called "alternative", pointing to an SSL secured remote endpoint with bearer auth and service version "V2_2"

This is the general structure of the YAML:
|Element|Description|
|---|---|
|testframework|root element|
|&nbsp;&nbsp;default-endpoint|default endpoint configuration to simplify the rest of the configuration|
|&nbsp;&nbsp;&nbsp;&nbsp;version|dummy placeholder - e.g. `V1`|
|&nbsp;&nbsp;&nbsp;&nbsp;username|default username for all services|
|&nbsp;&nbsp;&nbsp;&nbsp;password|default password for all services|
|&nbsp;&nbsp;&nbsp;&nbsp;bearerAuthToken|default bearer auth token for all services, as an alternative to BasicAuth via user/password **// FIXME** this has to be renamed, don't use this yet|
|&nbsp;&nbsp;&nbsp;&nbsp;endpoint|default endpoint|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;host|default hostname|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;port|default port (integer!)|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;default protocol|protocol - usually `http` / `https`|
|&nbsp;&nbsp;[service-type]|servicehandler type specific configurations|
|&nbsp;&nbsp;&nbsp;&nbsp;[config-id]|name of the specific configuration|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;version|version of the service handler|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;username|username for this service connection|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;password|password for this service connection|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;bearerAuthToken|bearer auth token for this service connection, as an alternative to BasicAuth via user/password **// FIXME** this has to be renamed, don't use this yet|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;endpoint|endpoint details|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;host|hostname|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;port|port (integer!)|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;protocol|protocol - usually `http` / `https`|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;parameters|additional implementation specific config parameters (key-value map)|
|&nbsp;&nbsp;client-logging|`true`/`false` - enable request and response logging for all ServiceHandlers supporting that feature|
|&nbsp;&nbsp;jwt-secret|JWT secret, allows to generate JWTs for REST APIs on the fly

The following values for [service-type] are available by default:

|Service Type|Description|
|---|---|
|database|DbHandler|
|order-service|Order Service Handler|
|order-state-service|Order State Service|
|rma-service|RMA Service|
|schedule-service|Schedule Service (Jobs)|
|transmission-service|Transmission Service|
|supplier-service|Supplier Service (dispatches, returns, responses)|

## Using parameter substitution at runtime
All configuration values can reference arbitrary system properties in the format `${some.system.prop}` - they will be resolved automatically at runtime. This can be used to dynamically configure the default IOM endpoint in CI environments.

Example:
```yaml
testframework:
  database:
    default:
      version: "V1"
      endpoint:
        host: "${db.host}"
      username: "oms_user"
      password: "OmsDB"
      parameters:
        dbName: "oms_db"
  order-service:
    MyOrderServiceV1_2:
      version: "V1_2"
      username: "admin"
      password: "!InterShop00!"
      endpoint:
        host: "${iom.host}"
        port: 58080
        protocol: "http"
```

Example to replace those properties at runtime:
```
mvn test -Ddb.host=dbhost.example -Diom.host=localhost
```
## Defining a local / user config
In addition to the main `testframework-config.yaml` the testframework will attempt to load `testframework-config.user.yaml`. The file overrides configurations from the main config file, it's supposed to include user / host specific configurations like endpoint, port and database credentials.

## YAML structure - user config example & default endpoint

The following user config example defines a default endpoint and environment specific database credentials:

*testframework-config.user.yaml:*
```yaml
testframework:
  default-endpoint:
    version: "V1"
    endpoint:
      host: "localhost"
      port: 8080
      protocol: "http"
    username: "admin"
    password: "!InterShop00!"
  database:
    default:
      version: "V1"
      endpoint:
        host: "localhost:5432"
      username: "oms_user"
      password: "OmsDB"
      parameters:
        dbName: "oms_db"
```

Defining a default endpoint and database credentials in the user config can drastically reduce the size of the main config - the following example is sufficient to to enable two ServiceHandlers:

*testframework-config.yaml:*
```yaml
testframework:
  order-service:
    MyOrderService:
      version: "V2_2"
  supplier-service:
    default:
      version: "V2_11"
```

# Service Handlers - Reference

The following tables will list all available service handlers with their configuration options, plus external references to the underlying API versions.

## DbHandler - V1
**Note:** Currently only a single DbHandler may be configured. The service name **must** be `default` by convention.
|Config Key|Example|Description|
|---|---|---|
|version|`V1`|fixed value|
|endpoint.host|`localhost:5432,remotehost:5432`|host list incl. ports for the jdbc connection string|
|username|`oms_user`|db user|
|password|`OmsDB`|db password|
|parameters.dbName|`oms_db`|db name| 

## OrderService - V2.0-V2.2

External Links:
- v2.0: https://support.intershop.com/kb/2969Z7
- v2.1: https://support.intershop.com/kb/E29820
- v2.2: https://support.intershop.com/kb/2Y9842

|Config Key|Example|Mandatory|Description|
|---|---|---|---|
|version|`V2_0`, `V2_1`, `V2_2`|x|fixed value|
|endpoint.host|`localhost`|x|hostname of the target IOM instance|
|endpoint.port|`80` *(default)*||endpoint port|
|endpoint.protocol|`http` *(default)*, `https`||protocol|
|username|`admin`|(x)|API user|
|password|`!InterShop00!`|(x)|protocol|
|bearerAuthToken|`xyz`|(x)|bearer auth token|

*Note: Either User/PW based auth or token is required*

## OrderStateService - V1, V2.0

External Links:
- v1.0: https://support.intershop.com/kb/29400T
- v2.0: https://support.intershop.com/kb/2969Z7 (part of the order api)

|Config Key|Example|Mandatory|Description|
|---|---|---|---|
|version|`V1`, `V2_0`|x|fixed value|
|endpoint.host|`localhost`|x|hostname of the target IOM instance|
|endpoint.port|`80` *(default)*||endpoint port|
|endpoint.protocol|`http` *(default)*, `https`||protocol|
|username|`admin`|(x)|API user|
|password|`!InterShop00!`|(x)|protocol|
|bearerAuthToken|`xyz`|(x)|bearer auth token|

*Note: Either User/PW based auth or token is required*

## RMA / ReturnRequestService V2, V2.10

External Links:
- v2: https://support.intershop.com/kb/2V9427
- v2.10: https://support.intershop.com/kb/2F9406

|Config Key|Example|Mandatory|Description|
|---|---|---|---|
|version|`V2`, `V2_10`|x|fixed value|
|endpoint.host|`localhost`|x|hostname of the target IOM instance|
|endpoint.port|`80` *(default)*||endpoint port|
|endpoint.protocol|`http` *(default)*, `https`||protocol|
|username|`admin`|(x)|API user|
|password|`!InterShop00!`|(x)|protocol|
|bearerAuthToken|`xyz`|(x)|bearer auth token|

*Note: Either User/PW based auth or token is required*


## ScheduleService V1.0

External Links:
- v1.0: https://support.intershop.com/kb/29640E

|Config Key|Example|Mandatory|Description|
|---|---|---|---|
|version|`V1_0`|x|fixed value|
|endpoint.host|`localhost`|x|hostname of the target IOM instance|
|endpoint.port|`80` *(default)*||endpoint port|
|endpoint.protocol|`http` *(default)*, `https`||protocol|
|username|`admin`|(x)|API user|
|password|`!InterShop00!`|(x)|protocol|
|bearerAuthToken|`xyz`|(x)|bearer auth token|

*Note: Either User/PW based auth or token is required*

## TransmissionService V1.0, V1.1

External Links:
- v1.0: https://support.intershop.com/kb/294A28
- v1.1: https://support.intershop.com/kb/P29405

|Config Key|Example|Mandatory|Description|
|---|---|---|---|
|version|`V1_0`, `V1_1`|x|fixed value|
|endpoint.host|`localhost`|x|hostname of the target IOM instance|
|endpoint.port|`80` *(default)*||endpoint port| 
|endpoint.protocol|`http` *(default)*, `https`||protocol|
|username|`admin`|(x)|API user|
|password|`!InterShop00!`|(x)|protocol|
|bearerAuthToken|`xyz`|(x)|bearer auth token|

*Note: Either User/PW based auth or token is required*

## SupplierService V1, V2.10, V2.11

*Note: V1 is mislabeled, in practice it refers to IOM Communication API V2.9*

External Links:
- v1 (aka 2.9): https://support.intershop.com/kb/2Y9424
- v2.10: https://support.intershop.com/kb/29425S
- v2.11: https://support.intershop.com/kb/29G426

|Config Key|Example|Mandatory|Description|
|---|---|---|---|
|version|`V1`, `V2_10`, `V2_11`|x|fixed value|
|endpoint.host|`localhost`|x|hostname of the target IOM instance|
|endpoint.port|`80` *(default)*||endpoint port|
|endpoint.protocol|`http` *(default)*, `https`||protocol|
|username|`admin`|(x)|API user|
|password|`!InterShop00!`|(x)|protocol|
|bearerAuthToken|`xyz`|(x)|bearer auth token|

*Note: Either User/PW based auth or token is required*

# Important / noteworthy classes 

## ServiceHandlerFactory
Package: com.intershop.oms.test.servicehandler

This is your entrypoint to instantiate / get ServiceHandlers that are required to create orders or trigger other business processes. Use the [config-id] defined in `testframework-config.yaml` to retrieve a preconfigured ServiceHandler of a specific type, e.g.

```java
OMSOrderServiceHandler orderServiceHandler = ServiceHandlerFactory.getOrderServiceHandler("default");
```

## *ServiceHandler interfaces
Packages: com.intershop.oms.test.servicehandler.*

Please check java-doc and sources to learn about the functionality the different ServiceHandlers provide.

## SupplierServiceUtil
Package: com.intershop.oms.test.util

SupplierServiceUtil offers convenience methods to prepare dispatches, returns and order responses for previously created orders. It can either generate Lists of dispatches/returns/responses to fully dispatch/return/respond to all order positions, or use a predefined list of positions to create a single dispatch/return/response.

# Examples

// TODO: Link to demo project or include simple examples

# Extension concept

// TODO: not yet implemented