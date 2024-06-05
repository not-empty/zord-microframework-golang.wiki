## General explanation
Zord is built on hexagonal arch, so the service layer doesn`t know about any external lib, just about business rule.
With this principle in mind we have created a Dependency injection sistem based on golang interfaces.

## Creating an new package
### real implementation
If you want to create a new package is simple, just use the pkg folder and create a new implementation, in this package you need to code the real implementation for any external lib or connection, in the base project we have some essential libs like database and logger.

### Interfaces
we`ve decided to create external libs interfaces in internal/application/services/base_service.go cause it is called in all services.

### Injection
We have a DI lib based on golang interface cast, it is called registry and is in pkg/registry folder
The registry provider is made on cmd/base_setup.go and there is some examples about how to use it
the registry pkg is acessible in all handlers, if you need use the pkg just inject in service constructor (aways type this libs as an interface inside service constructor).



