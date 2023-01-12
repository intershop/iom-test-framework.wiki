The following tables will list all available service handlers with their configuration options, plus external references to the underlying API versions.

# DbHandler - V1
**Note:** Currently only a single DbHandler may be configured. The service name **must** be `default` by convention.
|Config Key|Example|Description|
|---|---|---|
|version|`V1`|fixed value|
|endpoint.host|`localhost:5432,remotehost:5432`|host list incl. ports for the jdbc connection string|
|username|`oms_user`|db user|
|password|`OmsDB`|db password|
|parameters.dbName|`oms_db`|db name| 

# OrderService - V2.0-V2.2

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

# OrderStateService - V1, V2.0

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

# RMA / ReturnRequestService V2, V2.10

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


# ScheduleService V1.0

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

# TransmissionService V1.0, V1.1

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

# SupplierService V1, V2.10, V2.11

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

# InventoryService V2.0

External Links:
- inventory service v2.0: https://support.intershop.com/kb/2940Y3
- reservation service v2.0:
> > Create reservation: https://intershop.atlassian.net/l/cp/8fEnxA0Y

> > Update reservation: https://support.intershop.com/kb/2729Y4

> > Get reservation: https://support.intershop.com/kb/A27786

> > Delete reservation: https://intershop.atlassian.net/l/cp/RdcKJ182




|Config Key|Example|Mandatory|Description|
|---|---|---|---|
|version|`V2_0`|x|fixed value|
|endpoint.host|`localhost`|x|hostname of the target IOM instance|
|endpoint.port|`80` *(default)*||endpoint port|
|endpoint.protocol|`http` *(default)*, `https`||protocol|
|username|`admin`|(x)|API user|
|password|`!InterShop00!`|(x)|protocol|
|bearerAuthToken|`xyz`|(x)|bearer auth token|

*Note: Either User/PW based auth or token is required*
