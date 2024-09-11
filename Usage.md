Example Endpoints:

# Books Management: 
Add a book: POST /books 
Get all books: GET /books

# Shopping Cart: 
Add a book to cart: POST /shoppingcart/add/{shoppingCartId}/{bookId}/{quantity} 
Get cart details: GET /shoppingcart/{shoppingCartId}

# Checkout: 
Calculate total: GET /checkout/{shoppingCartId}/total

# Auth: 
Register: POST /Auth/register sample payload '{"username": "test", "firstName": "test","lastName": "test","email": "[test@sample.com](mailto:test@sample.com)","password": "Pas@w0rd1"}' 
Login: POST /Auth/login admin already seeded payload '{"username": "admin", "password": "Admin@123"}'

# Trace

Authentication: Users can register and login using the /auth/register and /auth/login endpoints. Once logged in, use the JWT token for subsequent authorized requests by including it in the request headers: Authorization: Bearer

Monitoring: The project includes OpenTelemetry tracing for monitoring API performance. Data is stored in an SQLite database. You can view traces and metrics using the OpenTelemetry collector.