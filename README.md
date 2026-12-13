```<img width="1472" height="759" alt="Untitled" src="https://github.com/user-attachments/assets/ac7a709a-0ed8-401f-9521-a45afd1ed1ff" />```
```
windows-bruteforce-detection-splunk/
│
├── README.md
│
├── screenshots/
│   ├── failed-login-4625.png
│   ├── brute-force-search.png
│   ├── account-lockout-4740.png
│   └── successful-login-4624.png
│
├── spl/
│   ├── failed-login.spl
│   ├── brute-force-detection.spl
│   └── account-lockout.spl
│
├── investigation/
│   └── incident-report.md
│
└── notes/
    └── findings.md
    # windows-bruteforce-detection-splunk
    ```
# Brute Force Investigation

## Summary

Multiple failed login events were observed on the Windows host.

## Events Observed

4625 - Failed Login
4624 - Successful Login
4740 - Account Lockout

## Investigation

I reviewed the failed login events and checked the
source, account and timestamps.

## Detection Logic

Multiple failed login attempts from the same source
within a short time window were treated as suspicious.

## Findings

Source:
Account:
Time:
Failed Attempts:

## Verdict

Suspicious / Benign / Needs Further Investigation

## Recommendation

Review the source system, verify the user activity,
and monitor for additional authentication events.
```

