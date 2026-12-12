<h1>Network File Shares Troubleshooting Ticketing Lab </h1>



<h2>Description</h2>
Troubleshot a network drive access issue by diagnosing and correcting Windows time synchronization on a user's laptop. Verified that the File Share Drives were accessible after restoring domain time synchronization, eliminating the need to remap the network drive. 
<br />


<h2>Tools Used</h2>

Sysdesks Help Desk Ticketing Simulator
<h2>Environments Used </h2>

- <b>Windows 11</b>

<h2>Ticket walk-through:</h2>

<p align="center">
View assigned Ticket <br/>
<img width="1920" height="834" alt="Network- INC9228244 (1)" src="https://github.com/user-attachments/assets/933d63bb-983d-4ab5-b27b-e05941ff3596" />

<br />
<br />
View user's system through remote desktop connection:  <br/>
<img width="1920" height="893" alt="Network- INC9228244 (2)" src="https://github.com/user-attachments/assets/0aaae697-70f3-45a3-b81c-0cf3d7712d6d" />

<br />
<br />
Confirm user's issue. Drive error and time clock error: <br/>
<img width="1920" height="880" alt="Network- INC9228244 (3)" src="https://github.com/user-attachments/assets/aaa67b95-92cc-4d4f-afc2-cab32feb3ed5" />

<br />
<br />
Ran w32tm /query /status in the command prompt:  <br/>
<img width="1920" height="838" alt="Network- INC9228244 (4)" src="https://github.com/user-attachments/assets/d8c206cd-5c5d-4216-815e-e71b0d21631d" />

<br />
<br />
Confirmed Windows Time Disabled in Services App:  <br/>
<img width="1920" height="825" alt="Network- INC9228244 (5)" src="https://github.com/user-attachments/assets/83df9bb9-94ce-41bd-a3f9-e73db39d123c" />

<br />
<br />
Start Windows Time Service:  <br/>
<img width="1920" height="834" alt="Network- INC9228244 (6)" src="https://github.com/user-attachments/assets/2c585b32-6e5e-48c4-ae5d-7bd02fa5eedb" />

<br />
<br />
Ran start w32time in Command Prompt:  <br/>
<img width="1920" height="874" alt="Network- INC9228244 (7)" src="https://github.com/user-attachments/assets/e1071723-c3e7-4c74-b13c-b98d8be7da7d" />

<br />
<br />
Ran w32tm/ status/ query to verify user's clock syncing with NTP:   <br/>
<img width="1920" height="773" alt="Network- INC9228244 (8)" src="https://github.com/user-attachments/assets/2b091a6f-53c0-4077-ba08-861f0319cf6d" />

<br />
<br />
 Verified with user that drives were accessible after restoring domain time synchronization:   <br/>
<img width="433" height="564" alt="Network- INC9228244 (9)" src="https://github.com/user-attachments/assets/fdff5c12-9d01-48d7-b45b-a4adb105c5a1" />

<br />
<br />
Document resolution notes inside ticket:    <br/>
<img width="1920" height="816" alt="Network- INC9228244 (10)" src="https://github.com/user-attachments/assets/5c961f17-f811-46e2-9a69-6101cc8c4509" />

</p>

<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
