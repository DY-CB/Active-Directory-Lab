# Active Directory Home Lab

**Oladayo Suara · Windows support and identity troubleshooting**

This personal lab uses a Samba Active Directory domain controller and a Windows 11 client to practise the identity and networking tasks that come up on a service desk.

## Lab environment

| Component | Role |
| --- | --- |
| Ubuntu ARM VM with Samba AD DC | Lab domain controller and Active Directory DNS |
| Windows 11 ARM VM | Client for domain join and sign-in exercises |
| VMware Fusion | Local virtualisation on Apple Silicon |
| RSAT | Windows administration tooling for the lab |

## Troubleshooting workflow

For a domain-join issue, I start with client connectivity and DNS. I check that the client is using the domain controller for DNS and can resolve the domain and its domain-controller records. I then check time synchronisation, credentials and the exact join error before changing the configuration. Once the join succeeds, I verify domain membership and test a domain sign-in.

This repository is the lab overview. Individual troubleshooting outcomes and screenshots can be added as evidence is documented.

## Related project

[Azure SOC Home Lab](https://github.com/DY-CB/azure-soc-homelab) covers Windows security event collection and failed-logon investigation in Microsoft Sentinel.
