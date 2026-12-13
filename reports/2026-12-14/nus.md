# National University of Singapore (NUS) · usability audit · 2026-12-14

Pages read: home https://www.nus.edu.sg/ (bot_check_page, HTTP 200, 293 ms, 0 KB) ·
admissions https://www.nus.edu.sg/admissions (bot_check_page, HTTP 200, 614 ms, 0 KB)
robots.txt: none found (HTTP 404), so no rules apply.

## Heuristics

| # | Heuristic | Severity | Evidence from the HTML |
|---|---|---|---|
| 1 | Visibility of system status | not judged | not judged from HTML: `home:outcome` = "bot_check_page"; `admissions:outcome` = "bot_check_page" |
| 2 | Match between system and the real world | not judged | not judged from HTML: `home:outcome` = "bot_check_page"; `admissions:outcome` = "bot_check_page" |
| 3 | User control and freedom | not judged | not judged from HTML: `home:outcome` = "bot_check_page"; `admissions:outcome` = "bot_check_page" |
| 4 | Consistency and standards | not judged | not judged from HTML: `home:outcome` = "bot_check_page"; `admissions:outcome` = "bot_check_page" |
| 5 | Error prevention | not judged | not judged from HTML: `home:outcome` = "bot_check_page"; `admissions:outcome` = "bot_check_page" |
| 6 | Recognition rather than recall | not judged | not judged from HTML: `home:outcome` = "bot_check_page"; `admissions:outcome` = "bot_check_page" |
| 7 | Flexibility and efficiency of use | not judged | not judged from HTML: `home:outcome` = "bot_check_page"; `admissions:outcome` = "bot_check_page" |
| 8 | Aesthetic and minimalist design | not judged | not judged from HTML: `home:outcome` = "bot_check_page"; `admissions:outcome` = "bot_check_page" |
| 9 | Help users recognise, diagnose and recover from errors | not judged | not judged from HTML: `home:outcome` = "bot_check_page"; `admissions:outcome` = "bot_check_page" |
| 10 | Help and documentation | not judged | not judged from HTML: `home:outcome` = "bot_check_page"; `admissions:outcome` = "bot_check_page" |

Severity: 0 no problem, 1 cosmetic, 2 minor, 3 major, 4 severe (see HEURISTICS.md). Lower is better.

## Three suggestions for the web team
No suggestions this week. Both pages answered with a bot-check page from Imperva Incapsula
(`home:challenge.vendor` = "Imperva Incapsula") instead of their content, so there was no evidence to judge.
The audit records this and does not try to get past it.

## Since last week
The home page answered with a bot-check page again (`home:outcome` = "bot_check_page", last week "ok"), so none of the ten heuristics could be judged this week. Last week eight were judged from the home page, with total severity 11; those scores are now not judged, which is not a sign that anything improved or got worse. The home page returned the empty 212-byte check page (`home:http.bytes` = 212, last week 79564). The admissions page again answered with a bot-check page (`admissions:outcome` = "bot_check_page"). robots.txt still answers HTTP 404 (`home:robots.status` = 404).

## Limits
Judged from the HTML of two pages only. Visual design, colour contrast and real tasks were not judged.
These findings are prompts for a human evaluator, not verdicts.
