
Welcome to the swarm-external-secrets wiki!


- **Documentation**: https://sugar-org.github.io/swarm-external-secrets
- **License**: BSD 3 Clause: https://github.com/sugar-org/swarm-external-secrets/blob/main/LICENSE
- **Code of Conduct**: https://github.com/sugar-org/swarm-external-secrets/blob/main/CODE_OF_CONDUCT.md


### GSoC 2026 Project Idea
# Project Proposal: Swarm External Secrets - Enterprise Security & Provider Ecosystem Expansion

## Abstract

**swarm-external-secrets** is a Docker plugin that bridges external secrets management systems with Docker Swarm's native secrets infrastructure. While the project successfully provides basic secret synchronization for 5 providers (HashiCorp Vault, AWS Secrets Manager, GCP Secret Manager, Azure Key Vault, OpenBao), it currently lacks several security features, authentication methods, provider integrations, and observability capabilities that are standard in enterprise-grade secrets management solutions like the Kubernetes-based `external-secrets` operator.

This project aims to transform `swarm-external-secrets` into a production-ready, security-hardened solution through five major workstreams:

1. **Security Hardening** - JWT/OIDC authentication, enhanced TLS/mTLS, and secret versioning
2. **Generic Webhook Provider** - Flexible HTTP-based provider for custom integrations
3. **PushSecret Capability** - Bidirectional secret synchronization
4. **New Provider Integrations** - 1Password, Doppler, and Infisical support
5. **Observability & Audit Logging** - Prometheus metrics, structured audit logs, and health endpoints

The combined implementation will bring feature parity with modern secrets management practices while respecting Docker Swarm's architectural constraints, enabling enterprise adoption with compliance requirements (SOC2, HIPAA, PCI-DSS).

**Target Outcome**: A robust, secure, and extensible Docker Swarm secrets plugin suitable for production enterprise deployments, expanding from 5 to 9 providers with full bidirectional sync, modern authentication, and comprehensive observability.

---

## Current State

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

### Project Goals

This project delivers 5 integrated workstreams that together create an enterprise-ready secrets management solution for Docker Swarm:

|         | Workstream         | Goal                                                                                          |
| ------- | ------------------ | --------------------------------------------------------------------------------------------- |
| **WS1** | Security Hardening | Implement JWT/OIDC authentication, enhanced TLS/mTLS, CABundle support, and secret versioning |
| **WS2** | Webhook Provider   | Create a flexible HTTP-based provider for custom API integrations                             |
| **WS3** | PushSecret         | Enable bidirectional secret synchronization with update/deletion policies                     |
| **WS4** | New Providers      | Add 1Password, Doppler, and Infisical and other such integrations                             |
| **WS5** | Observability      | Implement structured audit logging, Prometheus metrics, and health endpoints                  |

### Target Architecture

```mermaid
flowchart TB
    subgraph DockerSwarm["Docker Swarm Cluster"]
        Service["Docker Service<br/>(requests secret)"]
    end

    subgraph Plugin["swarm-external-secrets v2.0"]
        subgraph Observability["Observability Layer (WS5)"]
            AuditLog["Audit Logger<br/>(JSON)"]
            Metrics["Prometheus<br/>Metrics"]
            Health["Health<br/>Endpoints"]
            Tracing["Request<br/>Correlation"]
        end

        subgraph Auth["Authentication Layer (WS1)"]
            Token["Token"]
            AppRole["AppRole"]
            JWT["JWT"]
            OIDC["OIDC"]
            K8sAuth["K8s Auth"]
            CertAuth["Cert Auth"]
        end

        subgraph TLS["TLS/Security Layer (WS1)"]
            CABundle["CABundle"]
            mTLS["mTLS"]
            SNI["SNI"]
            TLS13["TLS 1.3"]
        end

        subgraph Core["Core Driver Layer"]
            Fetcher["Secret Fetcher<br/>(Get from provider)"]
            PushCtrl["Push Controller (WS3)<br/>(Push to provider)"]
        end

        subgraph Interface["Provider Interface (WS1)"]
            GetSecret["GetSecret()"]
            GetVersion["GetSecretVersion()"]
            ListVersions["ListVersions()"]
            PushSecret["PushSecret()"]
            DeleteSecret["DeleteSecret()"]
            SecretExists["SecretExists()"]
        end

        subgraph Providers["Provider Layer"]
            subgraph Existing["Existing Providers"]
                Vault["Vault"]
                AWS["AWS"]
                GCP["GCP"]
                Azure["Azure"]
                OpenBao["OpenBao"]
            end

            subgraph New["New Providers (WS4)"]
                OnePassword["1Password"]
                Doppler["Doppler"]
                Infisical["Infisical"]
            end

            subgraph Generic["Generic (WS2)"]
                Webhook["Webhook<br/>(Generic HTTP)"]
            end
        end
    end

    subgraph External["External Secret Providers"]
        ExtVault["HashiCorp Vault"]
        ExtAWS["AWS Secrets Manager"]
        ExtGCP["GCP Secret Manager"]
        ExtAzure["Azure Key Vault"]
        ExtOpenBao["OpenBao"]
        Ext1PW["1Password"]
        ExtDoppler["Doppler"]
        ExtInfisical["Infisical"]
        ExtHTTP["Any HTTP API"]
    end

    subgraph Monitoring["Monitoring Stack"]
        Prometheus["Prometheus"]
        Grafana["Grafana"]
        ELK["ELK/Logging"]
    end

    %% Flow connections
    Service --> Observability
    Observability --> Auth
    Auth --> TLS
    TLS --> Core
    Core --> Interface
    Interface --> Providers

    %% Provider to External connections
    Vault --> ExtVault
    AWS --> ExtAWS
    GCP --> ExtGCP
    Azure --> ExtAzure
    OpenBao --> ExtOpenBao
    OnePassword --> Ext1PW
    Doppler --> ExtDoppler
    Infisical --> ExtInfisical
    Webhook --> ExtHTTP

    %% Monitoring connections
    AuditLog -.-> ELK
    Metrics -.-> Prometheus
    Prometheus -.-> Grafana

    %% Bidirectional for Push
    Fetcher <--> PushCtrl

    %% Styling
    classDef wsLabel fill:#e1f5fe,stroke:#01579b
    classDef existing fill:#c8e6c9,stroke:#2e7d32
    classDef new fill:#fff3e0,stroke:#ef6c00
    classDef external fill:#f3e5f5,stroke:#7b1fa2
    classDef monitoring fill:#fce4ec,stroke:#c2185b

    class Observability,Auth,TLS wsLabel
    class Vault,AWS,GCP,Azure,OpenBao existing
    class OnePassword,Doppler,Infisical,Webhook new
    class ExtVault,ExtAWS,ExtGCP,ExtAzure,ExtOpenBao,Ext1PW,ExtDoppler,ExtInfisical,ExtHTTP external
    class Prometheus,Grafana,ELK monitoring
```
