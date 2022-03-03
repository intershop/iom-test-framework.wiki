# Integration in projects
TODO:
- how to add the dependency
- build lifecycle

# Components
The IOM Test Framework consists of two main components - data objects and service handlers. These components are designed to act as an abstraction layer between tests and specific API integrations / processes to enable:
- efficient implementation of automated tests
- version agnostic (regression) testing - changing tests to use a new API version should only require configuration changes with no impact on the code
- reusability of tests across projects

Data objects (sometimes mentioned as "business" objects) represent domain entities such as orders, dispatches and returns. In general they are supposed to be used as pure DTOs, i.e. carrying data without providing logic 

# Configuration

# Service Handlers

# Extension Concept

# Examples
