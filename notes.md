Autopsy 4.23.1
## System profile
- Computer name: INFORMANT-PC
- OS: Windows 7 Ultimate Service Pack 1, AMD64
- Registered owner: 
- Install date: 
- Time zone: Eastern Standard Time (Bias 300 = UTC-5; ActiveTimeBias 240 = UTC-4, DST active at last shutdown). Source: SYSTEM\ControlSet001\Control\TimeZoneInformation. Matches Autopsy display time zone, so no conversion needed.
- User accounts of interest:admin11, informant, temporary
### User accounts
| User | RID | Profile created (first logon) | NTUSER.DAT modified (~last logoff) |
|---|---|---|---|
| admin11 | 1001 |2015/03/22 11:53:44 EDT |2015/03/25 11:18:37 EDT|
| informant | 1000 |2015/03/22 10:34:31 EDT |2015/03/25 11:30:58 EDT|
| temporary | 1003 |2015/03/22 11:55:57 EDT |2015/03/25 11:18:37 EDT|
- Registered owner: informant
- Install date: 2015-03-22 10:34:26 EDT (InstallDate = 0x550ed2f2 / 1427034866, Unix epoch)
  Source: SOFTWARE\Microsoft\Windows NT\CurrentVersion
  Note: informant profile created 5 s after install, so informant is the original account.
## E-mail
Source: iaman.informant@nist.gov.ost (Outlook/Office 365), Data Artifacts → E-Mail Messages. Export: outputs/emails.csv
Participants: iaman (informant) ↔ spy (spy.conspirator@nist.gov)
Excluded: 3 × "Synchronization Log" (Outlook system messages, not correspondence)

| Date (EDT) | From → To | Subject | Text (verbatim) | Source |
|---|---|---|---|---|
| 03-23 13:29:29 | spy → iaman | Hello, Iaman | "How are you doing" | standalone |
| 03-23 14:44:00 | iaman → spy | RE: Hello, Iaman | "Successfully secured." | standalone |
| 03-23 15:15:00 | spy → iaman | Good job, buddy. | "Good job. i need a more detailed data about this business." | standalone |
| 03-23 15:19 | iaman → spy | RE: Good job, buddy. | "This is a sample." | quoted in spy 15:20:41 |
| 03-23 15:20:41 | spy → iaman | RE: Good job, buddy. | "Okay, I got it. I'll be in touch." | standalone |
| 03-23 15:26:23 | spy → iaman | Important request | "i confirmed it. But, i need more data. do your best" | standalone |
| 03-23 15:27:00 | iaman → spy | RE: Important request | "umm... i need time to think." | standalone |
| 03-23 16:39 | iaman → spy | It's me | "Use links below," + 2 Google Drive links:<br>drive.google.com/file/d/0Bz0ye6gXtiZaVl8yVU5mWHlGbWc<br>drive.google.com/file/d/0Bz0ye6gXtiZaakx6d3R3c0JmM1U | quoted in spy 16:41:22 |
| 03-23 16:41:22 | spy → iaman | RE: It's me | "I got it." | standalone |
| 03-24 09:25:59 | spy → iaman | Last request | "this is the last request. i want to get the remaining data" | standalone |
| 03-24 09:30 | iaman → spy | RE: Last request | "Stop it! It is very hard to transfer all data over the internet!" | quoted in iaman 09:35 |
| 03-24 09:34 | spy → iaman | RE: Last request | "No problem. U can directly deliver storage devices that stored it." | quoted in iaman 09:35 |
| 03-24 09:35:00 | iaman → spy | RE: Last request | "This is the last time.." | standalone |
| 03-24 15:33 | spy → iaman | Watch out! | "USB device may be easily detected. So, try another method." | quoted in iaman 15:34 |
| 03-24 15:34:00 | iaman → spy | RE: Watch out! | "I am trying." | standalone |
| 03-24 17:05:00 | iaman → spy | Done | "It's done. See you tomorrow." | standalone |

Summary: 11 standalone messages (matches Autopsy count after excluding 3 Synchronization Logs) + 5 messages recovered only from quoted text.