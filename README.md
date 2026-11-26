[README.md](https://github.com/user-attachments/files/35485169/README.md)
# PA-VM SSL Forward Proxy (Decryption) Lab

> Palo Alto PA-VM + Microsoft AD CS: certificate setup, decryption policy and verification tests


## Contents

- [Overview](#1-overview)
- [Lab environment](#2-lab-environment)
- [Certificates](#3-certificates)
- [Decryption profile](#4-decryption-profile)
- [Decryption policy](#5-decryption-policy)
- [Verification tests](#6-verification-tests)
- [Reproduction steps](#7-reproduction-steps-summary)
- [Notes and recommendations](#8-notes-and-recommendations)
- Full report: [PDF](docs/PA-VM-SSL-Decryption-Lab.pdf) | [Word](docs/PA-VM-SSL-Decryption-Lab.docx)


## 1. Overview

This lab documents an SSL/TLS Forward Proxy decryption setup on a Palo Alto Networks PA-VM firewall. The firewall re-signs outbound HTTPS traffic using a certificate chained to an internal Microsoft Active Directory Certificate Services (AD CS) root CA, and blocks sessions to servers with bad certificates (expired or untrusted issuer). Everything was verified from a Windows client using Microsoft Edge and the badssl.com test sites.


## 2. Lab environment

| Item | Value |
|---|---|
| Firewall | Palo Alto Networks PA-VM (PAN-OS web UI) |
| Traffic direction | LAN zone to WAN zone |
| Internal CA | Microsoft AD CS on host pdc19, CA name test-PDC19-CA (domain test.local), valid until 17 Oct 2031 |
| Client | Windows machine, IP 192.168.2.10, Microsoft Edge |
| Test sites | www.google.com, untrusted-root.badssl.com, expired.badssl.com |


## 3. Certificates

The firewall needs two certificates for SSL Forward Proxy: a Forward Trust certificate (a CA certificate trusted by clients, used to re-sign good server certificates) and a Forward Untrust certificate (a CA certificate NOT trusted by clients, used to re-sign bad server certificates so the browser shows a warning).

| Name | Subject / Issuer | Key | Expires | Usage |
|---|---|---|---|---|
| test-PDC19-CA | DC=local, DC=test, CN=test-PDC19-CA (root CA) | No (public cert only) | 17 Oct 2031 | Trust anchor |
| Threat | C=EG, O=Threat, CN=Threat.test.local, signed by test-PDC19-CA | Yes | 26 Nov 2028 | Forward Trust Certificate |
| UNTRUST | CN=UNTRUST (self-signed) | Yes | 26 Nov 2027 | Forward Untrust Certificate |

![Device > Certificate Management > Certificates: test-PDC19-CA, Threat (Forward Trust) and UNTRUST (Forward Untrust).](images/02-firewall-device-certificates.png)
*Device > Certificate Management > Certificates: test-PDC19-CA, Threat (Forward Trust) and UNTRUST (Forward Untrust).*

The root CA certificate test-PDC19-CA is installed in Trusted Root Certification Authorities on the client (Certificates MMC, Local Computer). Because the Threat certificate chains to this root, the browser trusts every certificate the firewall forges with it. The AD CS web enrollment page (certsrv) on pdc19 is where the certificate request is submitted.

![AD CS web enrollment page and the Windows Certificates MMC showing test-PDC19-CA in Trusted Root Certification Authorities.](images/01-adcs-root-ca-trusted-on-client.png)
*AD CS web enrollment page and the Windows Certificates MMC showing test-PDC19-CA in Trusted Root Certification Authorities.*


## 4. Decryption profile

A decryption profile named Decryption Profile was created under Objects > Decryption > Decryption Profile. In the SSL Forward Proxy section, the server certificate verification options Expired Cert and Untrusted Issuers are enabled, so sessions to servers with those problems are handled as certificate errors. The SSL Protocol Settings in the screenshot allow TLS 1.0 to TLS 1.2.

![Objects > Decryption Profile: SSL Forward Proxy checks for Expired Cert and Untrusted Issuers.](images/03-decryption-profile.png)
*Objects > Decryption Profile: SSL Forward Proxy checks for Expired Cert and Untrusted Issuers.*


## 5. Decryption policy

The first version of the policy contained one rule: SSL Forward Proxy, source zone LAN, destination zone WAN, any address, user, service and URL category, action decrypt, type ssl-forward-proxy.

![Initial decryption policy: a single rule, SSL Forward Proxy (LAN to WAN, decrypt).](images/04-decryption-policy-initial.png)
*Initial decryption policy: a single rule, SSL Forward Proxy (LAN to WAN, decrypt).*

The final version adds a NO Decryption rule above it, matching the URL categories financial-services and health-and-medical-services, with action no-decrypt. Rule order matters: traffic is matched top-down, so sensitive categories are excluded from decryption before the catch-all decrypt rule is evaluated.

| # | Name | Source | Destination | URL category | Action |
|---|---|---|---|---|---|
| 1 | NO Decryption | LAN | WAN | financial-services, health-and-medical-services | no-decrypt |
| 2 | SSL Forward Proxy | LAN | WAN | any | decrypt (ssl-forward-proxy) |

![Final decryption policy: NO Decryption rule placed above SSL Forward Proxy.](images/05-decryption-policy-final.png)
*Final decryption policy: NO Decryption rule placed above SSL Forward Proxy.*


## 6. Verification tests

Each test was run from the client at 192.168.2.10. All three results match the expected behavior.

| Test | Expected | Observed |
|---|---|---|
| https://www.google.com | Decrypted, trusted certificate re-signed by the firewall | Certificate issued by Threat.test.local (O=Threat, OU=Security), valid 3 Nov 2026 to 26 Jan 2027 |
| https://untrusted-root.badssl.com | Blocked / certificate warning | Firewall Certificate Error page: Status untrusted, Issuer BadSSL Untrusted Root Certificate Authority. Certificate viewer shows issuer UNTRUST |
| https://expired.badssl.com | Blocked / certificate warning | Firewall Certificate Error page: Status expired, Issuer COMODO RSA Domain Validation Secure Server CA. Certificate viewer shows original dates 9 to 13 April 2015 |


### 6.1 Trusted site: www.google.com

The certificate is issued by Threat.test.local instead of Google's public CA. This confirms the firewall is decrypting the session and the client trusts the internal CA.

![www.google.com: certificate issued by Threat.test.local, proving traffic is decrypted.](images/06-test-google-decrypted.png)
*www.google.com: certificate issued by Threat.test.local, proving traffic is decrypted.*


### 6.2 Untrusted root: untrusted-root.badssl.com

The server certificate chains to an untrusted root. The firewall shows its Certificate Error page and the certificate delivered to the client is signed by the Forward Untrust certificate (UNTRUST), which the client does not trust.

![untrusted-root.badssl.com: firewall Certificate Error page, status untrusted.](images/07-test-untrusted-root-block-page.png)
*untrusted-root.badssl.com: firewall Certificate Error page, status untrusted.*

![untrusted-root.badssl.com: certificate presented to the client is issued by UNTRUST.](images/08-test-untrusted-root-cert-viewer.png)
*untrusted-root.badssl.com: certificate presented to the client is issued by UNTRUST.*


### 6.3 Expired certificate: expired.badssl.com

The server certificate expired on 13 April 2015. The firewall displays the Certificate Error page with status expired. The certificate viewer shows the forged certificate keeps the original validity dates and is signed by Threat.test.local.

![expired.badssl.com: firewall Certificate Error page, status expired.](images/09-test-expired-block-page.png)
*expired.badssl.com: firewall Certificate Error page, status expired.*

![expired.badssl.com: certificate viewer (original validity 9 to 13 April 2015).](images/10-test-expired-cert-viewer.png)
*expired.badssl.com: certificate viewer (original validity 9 to 13 April 2015).*


## 7. Reproduction steps (summary)

Based on the configuration shown in the screenshots. Menu names are for PAN-OS.

1. Create a CA-capable certificate for the firewall and have it signed by the internal CA (AD CS), or import an existing one. Import the root CA certificate (test-PDC19-CA) to the firewall as well.
2. Device > Certificate Management > Certificates: open the signed certificate (Threat) and enable Forward Trust Certificate. Generate a self-signed CA certificate (UNTRUST) and enable Forward Untrust Certificate.
3. Distribute the root CA (test-PDC19-CA) to clients, for example via Group Policy or manually into Trusted Root Certification Authorities.
4. Objects > Decryption > Decryption Profile: add a profile with Expired Cert and Untrusted Issuers enabled under SSL Forward Proxy.
5. Policies > Decryption: add the NO Decryption rule (no-decrypt for sensitive URL categories) first, then the SSL Forward Proxy rule (decrypt, type SSL Forward Proxy, attach the decryption profile in the Options tab).
6. Commit the configuration.
7. From a client, browse to the three test sites and compare with section 6.


## 8. Notes and recommendations

- The screenshots do not show the Options tab of the rules, so attachment of the decryption profile to the rule is assumed. Verify it before relying on the setup.
- The profile allows TLS 1.0 and 1.1 and algorithms such as 3DES, RC4 and SHA1. Consider setting the minimum version to TLS 1.2 and removing weak algorithms.
- The Forward Untrust certificate (UNTRUST) must never be trusted by clients. Keep it out of any GPO or trust store.
- Never publish private keys or exported certificates with keys to a public GitHub repository. This repo contains screenshots only.
- The Policy Optimizer in the final screenshot reports 1 unused rule, meaning the NO Decryption rule had no hits yet at that time.


## Repository structure

```
.
├── README.md
├── docs/
│   ├── PA-VM-SSL-Decryption-Lab.pdf
│   └── PA-VM-SSL-Decryption-Lab.docx
└── images/        # 10 screenshots
```
