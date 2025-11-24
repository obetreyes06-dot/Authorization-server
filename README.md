# Spring Authorization Server
A production-ready Authorization and Authentication Server built with Spring Boot and Spring Authorization Server.
This service centralizes user identity, access control, and security policies for modern microservice architectures.


## 🔐 Features
- Authentication & User Management
- Secure login with username or email / password
- User signup and registration flow
- Password hashing (Argon2)
- Account verification and recovery endpoints
- Role-based and scope-based access control
- OAuth 2.1 & OpenID Connect
- Full OAuth2 Authorization Server implementation
- Authorization Code, Client Credentials, Refresh Token flows
- OIDC support: ID Token, UserInfo endpoint, standard claims
- Token introspection & token revocation endpoints
- Security & Compliance
- CSRF protection, CORS configuration, PCKE and rate limiting
- Strong session and cookie security configuration
- Brute-force login protection and secure password policies
- Auditing & Observability
- Complete audit trail for authentication and authorization events
- Login, logout, signup, token issuance,reset,password, verify email, totp failures, and admin actions
- Structured logs for SIEM integrations
- persistence of audit events for compliance (PCI, SOC2, ISO-27001)


## Architecture
- MVC
Tested endpoints with Spring Security test utilities


## 🚀 Goals

The project is designed to serve as a foundation for secure identity management in cloud-native environments.
It provides a flexible and extensible implementation aligned with current security standards, making it suitable for:

- SaaS platforms
- Microservices ecosystems
-Internal enterprise applications
- Public APIs requiring OAuth2/OIDC
