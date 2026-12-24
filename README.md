# Internal PKI and certificate lifecycle

**Ménara Préfa · Marrakech · Engineering internship · July–August 2026**

I designed an internal public key infrastructure and deployed EJBCA and Dogtag to compare how each platform handles certificate management. I also tested HTTPS on Apache, Tomcat, WildFly and Microsoft IIS.

## Trust model

```mermaid
flowchart LR
    Root["Root CA"] --> Policy["Policy CA"]
    Policy --> Issuing["Issuing CA"]
    Issuing --> Server["TLS server certificate"]
```

The root anchors trust. The policy layer separates the root from routine issuance. The issuing authority signs the certificates used by services. Keeping the roles distinct makes it easier to identify where an issuance or validation problem belongs.

## What I evaluated

| Stage | Question | Evidence to review |
| --- | --- | --- |
| Enrollment | Does the certificate identify the intended service? | Subject alternative names, issuer, serial number and validity period |
| Deployment | Can the client build a trusted chain? | Certificate presented by the server, intermediates and client trust store |
| Renewal | Is the server actually presenting the replacement? | Serial number and expiry observed by a new client connection |
| Revocation | Does the relying client enforce the changed status? | Published status information, client policy and validation result |

## A useful distinction

A CA can issue a replacement certificate while a server continues to present the previous one. For that reason, I separate the CA record from the certificate observed by the client. The same distinction applies to revocation. Publishing a status change and checking that a client acts on it are separate validation steps.

## Public scope

This is a technical summary of my internship project. The diagram represents certificate roles only. It excludes internal hostnames, keys, configuration exports, company data and operational details. The table describes review criteria without claiming measured performance differences between the products.
