# API Gateway and Microservices Best Practices

## What is an API Gateway?
An **API Gateway** is the single entry point through which client applications access backend microservices. It receives client requests and forwards each request to the appropriate service.

## Main responsibilities
1. **Single entry point:** Clients communicate through one public endpoint instead of calling every service directly.
2. **Request routing:** Routes requests to the correct service. For example, `POST /orders` is forwarded to the Order Service.
3. **Authentication and authorization:** Can verify access tokens and enforce access rules before forwarding requests.
4. **Rate limiting:** Restricts excessive requests to protect backend services.
5. **Response handling:** Can combine or transform responses when required.
6. **Monitoring and logging:** Helps record request information and measure API performance.

## Example request flow
1. Customer selects food and clicks **Place Order**.
2. The frontend sends a request to the API Gateway.
3. The gateway validates the request/authentication and routes it to the Order Service.
4. The Order Service checks the cart and creates the order using the required data services.
5. The service returns the result through the gateway to the frontend.

## Five microservices best practices
1. **Single responsibility:** Each service should own one clear business capability, such as users, menus, orders, or delivery.
2. **Loose coupling:** Services should depend on one another as little as possible and communicate through clearly defined APIs or events.
3. **Independent deployment:** A service should be testable and deployable without requiring the entire application to be redeployed.
4. **Fault isolation:** A failure in one service should not unnecessarily bring down all other services. Use timeouts, retries, and circuit breakers carefully.
5. **Independent scaling:** Scale only the services experiencing higher demand. For example, scale the Menu Service during heavy browsing traffic.

## Conclusion
The API Gateway simplifies client access to a microservices system. Applying these practices improves maintainability, resilience, and the ability to scale individual business capabilities.
