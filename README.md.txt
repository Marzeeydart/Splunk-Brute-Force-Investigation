
# Splunk Brute-Force Login Investigation

## Project Overview

This project demonstrates a hands-on Security Operations Centre (SOC) investigation using Splunk Enterprise.

I analysed simulated authentication logs to identify repeated failed login attempts, investigate the source IP address and reconstruct the login timeline.

## Tools Used
- Splunk Enterprise
- Search Processing Language (SPL)
- Windows 11

## Investigation Scenario

An account named `admin` experienced multiple failed login attempts from the same IP address, followed by a successful login.

The objective was to investigate this activity and determine whether the pattern was suspicious.

## Key Findings

- **Target account:** admin
- **Source IP:** 192.168.1.50
- **Failed login attempts:** 15
- **Time between attempts:** 4 seconds
- **Successful login:** 09:01:02

## Investigation Process

1. Imported simulated authentication logs into Splunk.
2. Searched for failed login events.
3. Identified the targeted account.
4. Identified the source IP address.
5. Examined successful login activity.
6. Reconstructed the authentication timeline.
7. Analysed the pattern and documented recommendations.

## Conclusion

The repeated failed login attempts followed by a successful login from the same IP address presented a suspicious pattern consistent with possible brute-force activity.

Further investigation would be required to establish whether the successful login was authorised.

## Project Files

- `authentication.log` – Simulated authentication dataset.
- `investigation_queries.spl` – SPL queries used during the investigation.
- `incident_report.md` – Investigation findings and recommendations.

## Disclaimer

This project uses simulated log data for educational and portfolio purposes. It does not represent a real security incident.
