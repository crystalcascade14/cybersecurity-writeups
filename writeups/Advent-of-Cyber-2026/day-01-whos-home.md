Who’s Home Tryhackme Advent of Cyber 2026 walkthrough

!\[Screenshot 1](images/1.jpg)

In Day 1 of TryHackMe’s Advent of Cyber 2026, I used Windows Event Viewer to investigate a suspicious local account. This walkthrough shows how I connected account creation and logon events, used a clue from the notice board to narrow down the suspects, and disabled the account.

Let’s go to event viewer and filter 4720 events (account creation):

!\[Screenshot 2](images/2.jpg)

&#x20;

We could see that there are three users. One of them is an impostor. If we check the notice board, we will find out that this is not Vihari, because he is a legit user — there is a description of his job next to his name and there is a pinned paper on a notice board written by him.

!\[Screenshot 3](images/3.jpg)

&#x20;



So, if you investigate the timeline, you will notice that one of the accounts was created and then logged in (4624 Event ID) outside normal working hours. Moreover, it was created from Administrator account at 23:41:09 which means somebody got access to Admin account first. 

!\[Screenshot 4](images/4.jpg)



&#x20;

So, to disable you need to go to Local Users and Groups, double-click the name and disable it.

The most useful part of this room was seeing how two routine log entries could tell a full story. 







