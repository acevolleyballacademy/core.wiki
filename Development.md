# API
## *Current state*
### Architecture
- **SpringBoot** for the dependency injections etc.
- **Postgres** for the persistency via **JPA**
- **OpenAPI/SwaggerUI** for the [API documentation](http://159.89.24.52:8080/swagger-ui/index.html)
### Features
*Swagger shows the current API endpoints*
#### Domains
##### User
##### Event
- m:n relation with User
##### Badge
- m:n relation with User
## *Future/Wanted*
*We want a production-ready API!* 💯 
- [ ] Adding security to the API
	- [ ] Https
	- [ ] User authentication
		- OAuth - Google, Facebook
		- Roles
- [ ] Nginx for the load balancing
# iOS
## Frontend 
- Swift + SwiftUI
- *Support:* iOS 17+
## Backend
- API calls
# Web