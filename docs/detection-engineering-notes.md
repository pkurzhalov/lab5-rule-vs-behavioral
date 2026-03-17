# Detection Engineering Notes

## Problem

Default Wazuh rules did not alert on:

- Valid login with stolen credentials
- Large file download
- wget events suppressed by rule 31511 (level 0)
- Web brute-force against custom login form (Hydra) — no default rule match

## Solution

Created custom rules:

### 100910
Match URL: /portal/50mbfile.bin

### 100913
Re-alert suppressed wget events

### 100911
Frequency rule:
- 3 matches
- 120 seconds
- Level 12 alert

## Validation

Used:

/var/ossec/bin/wazuh-logtest

Confirmed rule matching before live test.
