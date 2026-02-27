
Welcome to the swarm-external-secrets wiki!

- **Documentation**: https://sugar-org.github.io/swarm-external-secrets
- **License**: BSD 3 Clause: https://github.com/sugar-org/swarm-external-secrets/blob/main/LICENSE
- **Code of Conduct**: https://github.com/sugar-org/swarm-external-secrets/blob/main/CODE_OF_CONDUCT.md


## GSoC 2026 Project Ideas
## Project Idea 1: Implement Enterprise Security & Provider Ecosystem Expansion

Discord Communication Server : https://discord.gg/4NYdBu7bZy

## Abstract

**swarm-external-secrets** is a Docker plugin that bridges external secrets management systems with Docker Swarm's native secrets infrastructure. While the project successfully provides basic secret synchronization for 5 providers (HashiCorp Vault, AWS Secrets Manager, GCP Secret Manager, Azure Key Vault, OpenBao), it currently lacks several security features, authentication methods, provider integrations, and observability capabilities that are standard in enterprise-grade secrets management solutions like the Kubernetes-based [external-secrets](https://github.com/external-secrets/external-secrets) operator.

This project aims to transform `swarm-external-secrets` into a production-ready, security-hardened solution through 3 major workstreams:

1. **Security Hardening** - Implement JWT/OIDC authentication, enhanced TLS/mTLS, CABundle support, and secret versioning
2. **PushSecret Capability** - Enable bidirectional secret synchronization with update/deletion policies
3. **New Provider Integrations** - Add 1Password, Doppler, and Infisical and other such integrations

Optional :
- **Observability & Audit Logging** - Prometheus metrics, structured audit logs, and health endpoints
- **Generic Webhook Provider** - Flexible HTTP-based provider for custom integrations

The combined implementation will bring feature parity with modern secrets management practices while respecting Docker Swarm's architectural constraints, enabling enterprise adoption with compliance requirements (SOC2, HIPAA, PCI-DSS).

**Target Outcome**: A robust, secure, and extensible Docker Swarm secrets plugin suitable for production enterprise deployments, expanding from 5 to 9 providers with full bidirectional sync, modern authentication..

---

## Current State

### Repository Overview

| Attribute             | Details                             |
| --------------------- | ----------------------------------- |
| **Repository**        | `sugar-org/swarm-external-secrets`  |
| **Primary Language**  | Go (83%), Shell (16.1%)             |
| **Architecture**      | Docker Plugin (secrets driver)      |
| **Current Providers** | 5 (Vault, AWS, GCP, Azure, OpenBao) |
| **License**           | Open Source                         |

### Existing Capabilities

| Provider            | Auth Methods                        | TLS                | Rotation | Push |
| ------------------- | ----------------------------------- | ------------------ | -------- | ---- |
| HashiCorp Vault     | Token, AppRole                      | ✅ CA + Client Cert | ✅        | ❌    |
| AWS Secrets Manager | IAM Credentials, Profiles           | ❌                  | ✅        | ❌    |
| GCP Secret Manager  | Not Implemented yet                 | ❌                  | ❌        | ❌    |
| Azure Key Vault     | Service Principal, Managed Identity | ✅ (SDK)            | ✅        | ❌    |
| OpenBao             | Token, AppRole                      | ✅ CA + Client Cert | ✅        | ❌    |


---

## Details

-  Prerequisites
	- Hard Skills
		- **Go Programming** (intermediate to advanced level)
		- **Docker & Docker Swarm** (intermediate level)
		- **TLS/mTLS & Certificate Management** (intermediate level)
		- **JWT/OIDC/OAuth2 Authentication** (intermediate level)
		- **REST API Development** (intermediate level)
		- **Secrets Management APIs** (Vault, AWS, GCP, Azure, 1Password, Doppler)
		- **Prometheus Metrics & Structured Logging** (basic level)
		- **Git & GitHub Actions** (basic level)
	- Soft Skills
		- Problem-solving
		- Security-first mindset
		- Technical documentation
		- Collaboration through GitHub
		- API documentation comprehension

- Duration : 350 Hours
- Complexity : Hard
- Potential Mentors : [Sai Sanjay](https://github.com/sanjay7178/) , [Ivan Ogasawara](https://github.com/xmnlab/) , [Sarath Chandra](https://github.com/sarath191181208)

## References


| **external-secrets Operator**    | https://external-secrets.io/                                          |
| -------------------------------- | --------------------------------------------------------------------- |
| **external-secrets GitHub**      | https://github.com/external-secrets/external-secrets                  |
| **Docker Secrets**               | https://docs.docker.com/engine/swarm/secrets/                         |
| **Docker Plugin SDK**            | https://github.com/docker/go-plugins-helpers                          |
| **Docker Engine SDK**            | https://docs.docker.com/engine/api/sdk/                               |
| **Vault JWT/OIDC Auth**          | https://developer.hashicorp.com/vault/docs/auth/jwt                   |
| **Vault TLS/mTLS**               | https://developer.hashicorp.com/vault/docs/configuration/listener/tcp |
| **RFC 7519 - JWT**               | https://tools.ietf.org/html/rfc7519                                   |
| **OpenID Connect Core**          | https://openid.net/specs/openid-connect-core-1_0.html                 |
| **OAuth 2.0 Client Credentials** | https://tools.ietf.org/html/rfc6749#section-4.4                       |
| **Go crypto/tls**                | https://pkg.go.dev/crypto/tls                                         |
| **Docker Plugin Development**    | https://docs.docker.com/engine/extend/plugin_api/                     |

| Provider                | API Documentation                                               | Go SDK                                               |
| ----------------------- | --------------------------------------------------------------- | ---------------------------------------------------- |
| **HashiCorp Vault**     | https://developer.hashicorp.com/vault/api-docs                  | https://github.com/hashicorp/vault/tree/main/api     |
| **AWS Secrets Manager** | https://docs.aws.amazon.com/secretsmanager/latest/apireference/ | https://github.com/aws/aws-sdk-go-v2                 |
| **GCP Secret Manager**  | https://cloud.google.com/secret-manager/docs/reference/rest     | https://pkg.go.dev/cloud.google.com/go/secretmanager |
| **Azure Key Vault**     | https://docs.microsoft.com/en-us/rest/api/keyvault/             | https://github.com/Azure/azure-sdk-for-go            |
| **OpenBao**             | https://openbao.org/docs/                                       | https://github.com/openbao/openbao/tree/main/api     |
| **1Password Connect**   | https://developer.1password.com/docs/connect/                   | https://github.com/1Password/connect-sdk-go          |
| **Doppler**             | https://docs.doppler.com/reference/api                          | None (HTTP client)                                   |
| **Infisical**           | https://infisical.com/docs/api-reference/overview/introduction  | https://github.com/Infisical/go-sdk                  |

