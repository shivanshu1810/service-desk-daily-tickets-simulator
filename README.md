# Service Desk Daily Tickets Simulator

I practice service desk tickets every day on a simulator website to keep my skills sharp. This repo is my daily log. I write what the problem was and how I fixed it.

## November 6, 2026

I closed 5 tickets and got 82 points.

1. A user PC was completely dead after a power outage. The power supply had failed. I set up a replacement PC, registered it as SD2036, and shipped it to the user with a return label. She confirmed it works.
2. A user came back from a three week vacation and her password had expired. I checked her identity first, then reset her password and sent her a temporary one.
3. A user got married and needed a name change on her account. I changed her name and email and kept the old email as an alias so no mail is lost.
4. A user said the WiFi keeps disconnecting. It was not her computer. The internet provider was down for the whole company, so I posted an announcement with the repair time so everyone knew.
5. One more ticket about the internet being down. Same provider outage, so I closed it with the announcement.

## November 8, 2026

I closed 5 more tickets and got 77 points. I now have 159 points in total and a Bronze rank. I have closed 10 tickets so far.

1. CRITICAL. The internet was completely down for one user and she could not work. I checked the provider in the server room. The provider was down for the whole company with a 45 minute repair time, so I posted an announcement in the company chat with the repair time. +5 points.
2. CRITICAL. Nobody on the 3rd floor had internet. This one was different. The floor switch was in an error state, so I rebooted it and the internet came back in about 45 seconds. The user confirmed the floor was back online. +30 points.
3. A user's WiFi kept disconnecting every few seconds. It was the same provider outage as the first ticket, so the announcement covered it and the ticket closed. +5 points.
4. A remote worker's VPN disconnected and would not reconnect. I remoted into her computer, flushed the DNS, restarted the computer, and reconnected the VPN. The tunnel came up active. +15 points.
5. A remote worker could not get to her files on the shared drive. Her VPN was disconnected. I connected the VPN and checked the drive in File Explorer. The folders were all there, so no re-mapping was needed. +22 points.

There were 5 more tickets waiting in my queue (a wrong computer clock, office printers down, a new employee account setup, and two more). The free plan gives me 5 tickets a day, so those waited for the daily reset. I closed them on November 12, below.

## November 12, 2026

I closed 5 more tickets and got 103 points. I now have 262 points in total and a Bronze rank. I have closed 15 tickets so far. I am 10 points away from the Troubleshooter rank.

1. HIGH. A user's computer clock was wrong and her meetings were off by an hour. The timezone was set to Eastern instead of Central. I changed the timezone to Central Time and synced the clock with the Internet time server. +20 points.
2. HIGH. None of the printers on one floor were working. I rebooted the print server PRINT01, waited until it came back online, and confirmed in the company chat that printing worked again. +20 points.
3. A new employee needed her account set up. I created her Directory account and added her to the Engineering, VPN-Users and CodeRepo-Access groups. +25 points.
4. An employee moved to a new team and could not open her files and folders. In the Directory I added her to the IT Infrastructure group and removed her from the Engineering group. +20 points.
5. A user's second monitor was black and showed No Signal, even though the monitor worked on a coworker's laptop. I updated the integrated graphics driver and restarted the PC, and the second monitor was detected again. +18 points.

## November 15, 2026

I closed 5 more tickets and got 97 points. I now have 359 points in total and a Silver rank. I have closed 20 tickets so far. I am 5 points away from the Troubleshooter rank.

1. HIGH. A user's VPN kept dropping every 15 to 20 minutes. I had him power-cycle his modem and router for 30 seconds, restart his computer and reconnect the VPN. It still would not stay connected, so I advised him to contact his internet provider to check for an outage or line issue. +20 points.
2. HIGH. A user could not download email attachments. I connected to her PC by Remote Desktop, opened Control Panel, and repaired the Mail Client in Programs and Features. She tested downloading an attachment and confirmed it works. +18 points.
3. A user's special keyboard keys stopped working after a reimage. In Device Manager the keyboard was sitting under Other devices with a driver warning. I downloaded the official driver from the maker's website, installed it and restarted the PC. The macro keys, media buttons and RGB lights all work again. +15 points.
4. HIGH. A user came back from six weeks of leave and no email was arriving. A mail trace showed her messages failing because the mailbox could not be accessed. Her account was enabled and not locked, but her mailbox was disabled. I enabled the mailbox, ran the trace again and every message showed Delivered. She confirmed her email is back to normal. +22 points.
5. HIGH. A user's laptop charger died, with no charging light, and the laptop was running on battery. I confirmed the charger was at fault, got his shipping address, and shipped a replacement charger by rush delivery. He confirmed it arrived, he plugged it in and it is working perfectly. +22 points.

Two more tickets are still waiting in my queue (a drive that keeps disappearing, and a new phone that will not connect to email). The free plan gives me 5 tickets a day, so those wait for the next day.

## November 18, 2026

I closed 5 more tickets and got 92 points. I now have 451 points in total and a Silver rank. I have closed 25 tickets so far. I earned the Troubleshooter badge today for closing 25 tickets. I am 299 points away from the Gold rank.

1. A remote worker could not open the Engineering shared drive and got a network path not found error, but her internet and email worked. Her company VPN was disconnected. I connected the VPN and checked the drive in File Explorer. All the folders were there. +20 points.
2. HIGH. A user's headset was not seen by her computer, but it worked on her own laptop. In Device Manager the headset was under Other devices with a driver warning, Code 28. The automatic driver search found nothing, so I downloaded the right driver from the maker's official website, installed it as admin and restarted the PC. +18 points.
3. A user's Mail app kept asking for her password again and again, even though the password was right. I repaired the Mail Client in Control Panel, under Programs and Features, and the repair finished. +18 points.
4. A user's Cloud Drive kept showing errors and making duplicate files with conflict in the name. The sync was old. I ran Sync and it finished with all files synced. I told him not to delete the conflict copies until he compares them or checks the version history. +18 points.
5. HIGH. A user's laptop said the disk was full and he could not save any files. Only 3 GB was free. I ran Disk Cleanup and removed temporary files, update cleanup files and temporary internet files. That freed 22.4 GB, and the disk now has 25.4 GB free. +18 points.

The screenshots in this repo show my dashboard, my finished tickets, and one ticket in full detail.

These are the same day to day tasks I did as a Tier 1 Service Desk Analyst at Royal Victoria Regional Health Centre.

I will add more days as I do more tickets.

## November 22, 2026

Practice session. I worked through 3 Tier 1 practice tickets today to keep my troubleshooting steps sharp.

1. A user reset her password but still could not sign in, and the MFA prompt never arrived. I checked the account first and the password reset had worked, but her authenticator was still registered to her old phone. I removed the old MFA method, had her register the new phone, and confirmed she could sign in on her laptop and on webmail.
2. A user's Outlook was not syncing and showed Disconnected, but webmail worked fine. I checked the connection status, then took Outlook offline and back online, which did not fix it. I created a new Outlook profile and let it rebuild the mailbox cache, and mail started flowing again. I left the old profile in place until she confirmed all her mail was there.
3. A user's printer showed Offline even though it was powered on and connected to the network. I read the printer's IP address from its display and pinged it from her PC, and it answered. Her PC was printing to an old port address, so I updated the port to the correct IP, restarted the Print Spooler service, and a test page printed.

## December 6, 2026

I closed 5 more tickets and got 135 points. I now have 586 points in total and a Silver rank. I have closed 30 tickets so far. I am 164 points away from Gold.

1. A user moved from Sales to Marketing, but his D: drive kept going back to the old Sales share every morning. I checked his group policy results and he was still in the Sales Team group, so the Sales drive policy won every time he signed in. I removed him from the Sales Team group, signed him out and back in, and checked that D: now opens the Marketing share. +26 points.
2. CRITICAL. A user's desktop was completely dead. No lights, no fan, no beep, even on a power outlet I knew worked, so the power supply or board had failed. I built a replacement desktop with the imaging server, named it SD1140, registered it as ready to deploy, checked it out to her, and shipped it with a return label for the dead one. +34 points.
3. HIGH. A user forgot her password after a two week vacation. Her manager's approval alone was not enough to prove who she was, so I sent a code to her registered phone and matched the code she sent back. Then I reset her password, gave her a temporary one, and told her to change it at her next sign in. +25 points.
4. A user had no new emails since yesterday. I ran a 48 hour mail trace. Mail was delivered fine until about 1 AM, then senders got a "mailbox cannot be accessed" bounce. His mailbox was disabled, and it was not full (2.93 of 5 GB used), so I enabled it again and mail started flowing. People whose mail bounced have to send it again. +28 points.
5. HIGH. A user working from home could not open any network drive. Every drive said the network path was not found, but her internet and email worked. Her VPN client was disconnected, so I connected the corporate VPN, checked the tunnel was up, and opened her D: drive to prove it worked. +22 points.

My badges so far: First Ticket, Getting Started, Troubleshooter, Speed Demon and Sharpshooter. My next goal is the Helpdesk Hero badge at 50 tickets. I have 20 to go.
