# Integration in projects
TODO:
- how to add the dependency
- build lifecycle

# Components
The IOM Test Framework consists of two main components - data objects and service handlers. These components are designed to act as an abstraction layer between tests and specific API integrations / processes to enable:
- efficient implementation of automated tests
- version agnostic (regression) testing - changing tests to use a new API version should only require configuration changes with no impact on the code
- reusability of tests across projects

Data objects (sometimes mentioned as "business" objects) represent domain entities such as orders, dispatches and returns. In general they are supposed to be used as pure DTOs, i.e. carrying data without providing business logic, although this is not the case for all objects right now - some do still carry logic - please regard this as implicitly deprecated functionality.
Service Handlers encapsulate business functionality and specific API integrations, e.g. creating orders via OMSOrderServiceHandler or creating dispatches via OMSSupplierServiceHandler. Furthermore there is a so called "database" handler (OMSDbHandler) that encapsulates 

# Configuration

# Service Handlers

# Extension Concept

# Examples
