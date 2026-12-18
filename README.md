# Splunk SOC Labs

Hands-on Splunk practice for building SOC analyst skills, written while following the **Cisco Networking Academy Cybersecurity Defense Analyst** career path. Each lab uses a different log source and ends with a dashboard and a written, analyst-style finding.

I learned SQL first, so these labs map SQL ideas onto **SPL (Search Processing Language)** and then apply them to security investigations.

## Labs

| Lab | Log source | Focus | Status |
|---|---|---|---|
| [Lab 1](lab1-scholarhub/) | ScholarHub audit log (my own app, test data) | SPL fundamentals, one investigation, one dashboard | Complete |
| Lab 2 | JirFlux | Failed password attempts, email verification, unknown-device logins, alerts | Planned |
| Lab 3 | Logs with IP addresses (web, firewall or authentication) | Source-IP analysis: top IPs, one IP against many accounts, one account from many IPs | Planned |

## Lab 1: ScholarHub

**Dataset:** 387 events from the `audit_log` table of ScholarHub, a web application I built. I used it myself across several test accounts, so the findings are practice, not a real incident.

| Field | Meaning |
|---|---|
| `_time` | Event time, built by Splunk from the `date` and `time` columns |
| `username` | Account that performed the action |
| `action` | `login`, `logout`, `register`, `Added`, `Updated`, `Deleted` |
| `entity` | What the action affected |
| `user_id`, `id` | User ID and audit row ID |

**Index:** `scholarhub_auditlogs` (CSV exported from PostgreSQL and uploaded with Settings, Add Data, Upload).

**What I covered:**

1. Searching and filtering (`field=value`, `IN`, `NOT`)
2. Choosing columns (`table`, `fields`, `rename`, `dedup`)
3. Counting and grouping (`stats count by`, `dc`, `min`/`max`, `sort`, `head`)
4. New fields and conditions (`eval`, `if`, `case`, `strftime`, `where`, `count(eval(...))`)
5. Time analysis (`timechart`)
6. Dashboards and saved reports

**Investigations in the lab** (details and queries are in [findings.md](lab1-scholarhub/findings.md)):

- Baseline activity per action and per user
- Who deleted what, and what each user was doing just before
- An activity spike on 21 and 22 July (bulk data entry)
- Off-hours activity (61 events, all from one account)
- Login versus logout gaps per user

**Dashboard:** `Lab 1 - ScholarHub Activity Review`, with panels for events per action, events per category, events per user, deleted events with timelines, events per day, events per hour, off-hours activity, the login/logout gap, and daily activity over time.

## SQL to SPL cheat sheet

| SQL | SPL |
|---|---|
| `FROM audit_log` | `index="scholarhub_auditlogs"` |
| `WHERE action = 'login'` | `action=login` |
| `WHERE action IN ('Added','Updated')` | `action IN (Added, Updated)` |
| `SELECT username, action` | `\| table username action` |
| `SELECT DISTINCT username` | `\| dedup username \| table username` |
| `GROUP BY username` with `COUNT(*)` | `\| stats count by username` |
| `COUNT(DISTINCT username)` | `\| stats dc(username)` |
| `ORDER BY COUNT(*) DESC` | `\| sort - count` |
| `LIMIT 3` | `\| head 3` |
| `HAVING COUNT(*) > 10` | `\| where count > 10` |
| `CASE WHEN ... THEN ... END` | `\| eval x = case(cond, "a", true(), "b")` |

**Rule I follow:** filter first, then calculate, then present.

```
index="scholarhub_auditlogs" action=login
| stats count by username
| sort - count
```

## Limits of Lab 1

ScholarHub logs have no IP address, device data, login success or failure flag, or timezone, and they come from one person's test use. Those gaps are why the next labs use logs from other applications.

## Environment

- Splunk Enterprise (local install)
- Search & Reporting app
- Source data: PostgreSQL `audit_log` table exported to CSV

## Repository layout

```
splunk-soc-labs/
  README.md
  lab1-scholarhub/
    findings.md
    screenshots/
  lab2-jirflux/      (planned)
  lab3-ip-logs/      (planned)
```

## About the data

All data in Lab 1 comes from my own application and test accounts. No real user data is included.
