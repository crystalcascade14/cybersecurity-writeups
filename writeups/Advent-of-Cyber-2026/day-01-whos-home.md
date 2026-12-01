\# TryHackMe Advent of Cyber 2026 — Day 1: Who’s Home?



I used Windows Event Viewer to investigate a suspicious local account. I compared account creation and logon events, then checked a clue on the notice board before disabling the account.



!\[Day 1 lab](images/1.jpg)



\## Find newly created accounts



I opened \*\*Event Viewer → Windows Logs → Security\*\*, selected \*\*Filter Current Log\*\*, and entered Event ID `4720`. The filter returned three account-creation events. I checked each event to see which account was created, when it was created, and which account performed the action.



!\[Event Viewer showing account creation activity](images/2.png)



\## Check the notice board



I compared the account descriptions in \*\*Local Users and Groups\*\* with the notice board. A job description and a signed note helped me rule out one account.



!\[Local account information](images/3.png)



\## Match the creation and logon events



I checked Event ID `4624`, which records a successful logon. One account was created and later used outside normal working hours. The creation event listed `Administrator` as the account that performed the action.



!\[Windows Security log evidence](images/4.png)



\## Disable the suspicious account



In \*\*Local Users and Groups → Users\*\*, I opened the account’s properties, selected \*\*Account is disabled\*\*, and applied the change.



My takeaway was that pairing two routine log entries let me see both when the account was created and whether it was actually used.

