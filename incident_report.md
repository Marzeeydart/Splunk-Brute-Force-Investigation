
# Brute-Force Login Activity Investigation

## Project Overview
- **Tool:** Splunk Enterprise
- **Project type:** Hands-on SOC investigation
- **Dataset:** Simulated authentication logs
- **Date:** 18 December 2026

## Objective
To investigate suspicious authentication activity using Splunk and identify patterns that could indicate a brute-force login attempt.

## Investigation Findings

| Investigation item | Finding |
|---|---|
| Target account | admin |
| Source IP | 192.168.1.50 |
| Failed login attempts | 15 |
| First failed attempt | 09:00:01 |
| Last failed attempt | 09:00:57 |
| Interval between attempts | 4 seconds |
| Successful login | 09:01:02 |

## Analysis

The logs recorded 15 consecutive failed login attempts against the admin account from the same IP address.

The attempts occurred at regular four-second intervals. A successful login was subsequently recorded from the same IP address.

This pattern is consistent with possible automated brute-force activity and raises a concern that the account may have been compromised.

However, the dataset is simulated. The findings do not establish that an actual attacker gained unauthorised access.

## Recommended Actions

1. Verify whether the successful login was authorised.
2. Review additional authentication and endpoint logs.
3. Investigate the source IP address.
4. Reset the account credentials if compromise is confirmed.
5. Enforce multi-factor authentication.
6. Consider account lockout policies and login rate limiting.

## Skills Demonstrated

- Splunk Enterprise
- Search Processing Language (SPL)
- Authentication log analysis
- Failed login investigation
- Source IP identification
- Event timeline reconstruction
- Basic incident analysis and reporting

## Conclusion

This investigation demonstrates how Splunk can be used to identify repeated authentication failures, analyse login patterns and investigate suspicious account activity.

The findings warrant further investigation, particularly because a successful login followed the repeated failures.
