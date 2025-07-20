# Network Architecture

## Overview

Our network architecture implements defense in depth with multiple security layers:

## Components

### Virtual Network
```terraform
resource "azurerm_virtual_network" "main" {
  name                = "vnet-${var.project}-${var.environment}"
  address_space       = var.address_space
  location            = var.location
}
```
- Isolated network environment
- Custom address space
- Environment-specific configuration

### Network Security Groups
- Strict inbound/outbound rules
- HTTPS-only access
- Default deny all

### DDoS Protection
- Standard protection plan
- Automatic mitigation
- Real-time metrics

### Azure Firewall
- Network-level filtering
- Threat intelligence
- Application rules

### Application Gateway
- WAF enabled
- OWASP 3.2 ruleset
- SSL/TLS termination

## Network Flow

1. Internet → Application Gateway (WAF)
2. Application Gateway → Azure Firewall
3. Azure Firewall → Backend Services

## Security Controls

- Service endpoints for PaaS services
- Network isolation between environments
- Centralized logging and monitoring

## Best Practices

1. Always use service endpoints
2. Implement least-privilege access
3. Regular security reviews
4. Monitor and alert on anomalies

## Related Links

- [Security Controls](Security-Controls)
- [Compliance Framework](Compliance-Framework)
- [Network Monitoring](Monitoring)
