---

Title: "Napping — TryHackMe Writeup"
Author: Cankun Wang
date: 2025-11-09
tags: [tryhackme, writeup]

---

#task

To hack into this machine, you must look at the source and focus on the target.

#scan

run a normal nmap scan

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-10-18-28-58-image.png)

#Explore the target

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-10-18-29-16-image.png)

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-10-18-29-27-image.png)

Normal login page and sign up page.

We create an account called noah and sign in.

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-10-18-38-09-image.png)

Okay, now we know all links will be viewed by admin. This is a nice info.

Let's type in a valid link.

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-10-18-39-18-image.png)

Let's inspect the source code.

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-10-18-40-08-image.png)

There is a potential vulerability here.

It is using 'target='_blank'' to open the link. This is a tab nabbing vulerability. Now let's try to exploit this. Below is the link of explaination of tab nabbing vulerability.

---

[Reverse Tab Nabbing - HackTricks](https://book.hacktricks.wiki/en/pentesting-web/reverse-tab-nabbing.html)

---

#Exploit

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-11-13-29-54-image.png)

First, we create a html that can redirect the user to the malicious html.

Next, we copy the original source code of admin login page to create a new copy of login page, which we can host it by ourselves.

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-10-19-30-48-image.png)

Then, we audit the port 8000 as well as 8001

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-11-16-46-18-image.png)



![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-11-20-52-51-image.png)

Then we submit the url and monitor the traffic by tcpdump

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-11-20-53-46-image.png)

Let's review the results.

we now have a username called daniel and password that is url encoded

After we decode the password, we can now login as daniel.

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-11-20-58-06-image.png)

Next, we use ssh to login as daniel.

Let's check our current directory and the listed files.

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-11-20-59-48-image.png)

We use id command to make sure our identity. Daniel is one of the admin in the group.

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-11-21-01-06-image.png)

We find user.txt. And we find that he has read and write access to query.py file.

#escalation priviledge

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-11-21-04-13-image.png)

This file is run in regular intervals.

This file is used to check the site status and store the status in the site_status.txt.

So we may have the chance to add a reverse shell to horizontal escalation priviledge.

Let's try adding the reverse shell in the query.py



![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-11-21-33-45-image.png)

We add a simple reverse shell.

Let's first monitor the 1234 port and waiting for the connection.

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-11-21-47-30-image.png)

Now we login as adrian.

Let's check his identity.

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-11-21-48-14-image.png)

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-11-21-48-25-image.png)

Now we have the access to the user.txt

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-11-21-49-19-image.png)

Let's check the sudo command adrian can run.

We find the vim.

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-11-21-54-04-image.png)

We first run "/usr/bin/vim" as root since we have root access to this command as adrian.

Next, we search in GTFObins, we find that the command of vim is ":!"

So we can run the command  ":!/bin/bash" in vim.

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-11-22-04-45-image.png)

Now we have root access.


