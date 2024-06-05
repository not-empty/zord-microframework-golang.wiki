## General explanation
Zord can has many entry points, but our main entry point is http.
in http entrypoint we have some features that can be used to develop a http based system they are:
* filters
* routes map
* middlewares

### Filters
to use filters on zord you need to declare a new filters struct and par it in request constructor in the desired handler, after that you need to map the allowed filters and data to be filtered on request Validate function.
Example:

``` golang
r.Filters.Parse(
	map[string]string{
		"client_id": "eql,lik",
	},
	map[string]filters.FilterData{
		"client_id": {
			Value:    r.Data.ClientID,
			IsString: true,
		},
	},
)
```
All possible filters types is mapped in internal/application/providers/filters

### Routes map
The routes map is declared on cmd/http/routes/declarable, it receives a Declarable struct with echo.Group server declaration
Example:
``` golang
type DummyRoutes struct {
	hand *handlers.DummyHandlers
}

func NewDummyRoutes(reg *registry.Registry) *DummyRoutes {
	hand := handlers.NewDummyHandlers(reg)
	return &DummyRoutes{
		hand: hand,
	}
}

func (hs *DummyRoutes) DeclarePublicRoutes(server *echo.Group, apiPrefix string) {}

func (hs *DummyRoutes) DeclarePrivateRoutes(server *echo.Group, apiPrefix string) {
	server.GET(apiPrefix+"/dummy", hs.hand.HandleListDummy)
	server.GET(apiPrefix+"/dummy/:id", hs.hand.HandleGetDummy)
	server.POST(apiPrefix+"/dummy", hs.hand.HandleCreateDummy)
	server.PUT(apiPrefix+"/dummy/:id", hs.hand.HandleEditDummy)
	server.DELETE(apiPrefix+"/dummy/:id", hs.hand.HandleDeleteDummy)
}
```
OBs: we dont have a default authorization implemetation but we have a route split for private and public routes, if you need private routes just registry a middleware in echo pattern on private group (cmd/http/server/server.go:39)

### Middlewares
We dont have middlewares examples but you can use or create any middleware of echo golang lib: https://echo.labstack.com/docs/category/middleware

if you need create a middleware we have the middleware folder cmd/http/middlewares

