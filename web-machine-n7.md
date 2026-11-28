# Web Machine N7 — VulnHub CTF Write-up

Web Machine N7 is a beginner-friendly machine from VulnHub, with a small web app and two flags hidden in it. This was a fun one.

## Lab Setup
Attacker: Lubuntu VM (HackDesk) in VirtualBox. Both VMs on the same network.

## Host Discovery
A network sweep found the target — hostname `kali` (confusing at first), IP `192.168.1.33`. Attacker IP: `192.168.1.18`.

![Nmap host discovery sweep](screenshots/n7-nmap-sweep.png)

## Port Scan
Only port 80 was open, running Apache 2.4.46 on Debian — so the challenge was entirely about the web app.

![Port scan result showing port 80 Apache](screenshots/n7-port-scan.png)

## Enumeration
The site was a simple blog page, nothing fancy at first glance.

![Blog homepage](screenshots/n7-blog-homepage.png)

Tried `dirb` first with the default wordlist — only found a `javascript` folder and a server-status page, nothing useful. Switched to `gobuster` with a bigger wordlist, which found two interesting paths: `/exploit.html` and `/enter_network`.

```
gobuster dir -u http://192.168.1.33 -w <wordlist>
```

![Gobuster directory scan command](screenshots/n7-gobuster-scan.png)

## Exploitation

### Part 1: exploit.html (first half of the flag)
`/exploit.html` had a simple file upload form.

![exploit.html file upload form](screenshots/n7-exploit-form.png)

Checking the page source showed the form's action pointed to `http://localhost/profile.php`, not the target — it was a CSRF proof-of-concept built to run from the target itself (confirmed in an HTML comment). Changed the form action to the real target IP (`http://192.168.1.33/profile.php`) and submitted it.

![Form action changed to the target IP](screenshots/n7-form-action-edited.png)

This returned the first half of the flag.

### Part 2: /enter_network (SQL injection)
`/enter_network` had a login form. A single quote (`'`) in the input triggered a SQL error — confirming SQL injection.

Ran SQLMap on the login form:
```
sqlmap -u "http://192.168.1.33/enter_network" --data="username=a&password=b" --dbs
```
It listed 4 databases, with `Machine` being the interesting one. Found one table, `login`, inside it:
```
sqlmap -u "http://192.168.1.33/enter_network" --data="username=a&password=b" -D Machine -T login --dump
```
This dumped the table, revealing an `administrator` user with `admin` role and the second half of the flag in the password field.

![SQLMap final dump showing the administrator row](screenshots/n7-sqlmap-dump.png)
<!-- crop out the flag before uploading this screenshot -->

## Getting the Flag
Logged in at `/enter_network` with the administrator credentials, then navigated to `admin.php` to get the second half of the flag.

Out of curiosity, I also tried accessing `admin.php` directly without logging in — it blocked me with "this interface is admin only". Checking browser storage showed access was controlled by a simple cookie called `role`, not a real session check.

![Blocked from admin.php, with the role cookie visible in storage](screenshots/n7-role-cookie.png)

Editing that `role` cookie to `admin` and reloading let me through — a second, simpler way in, with no real login needed.

![Final confirmation of the full flag](screenshots/n7-final-flag.png)
<!-- crop out the flag before uploading this screenshot -->

## Lessons Learned
- Always check the page source. The form pointing to localhost was easy to miss.
- A simple single quote can confirm a big vulnerability like SQL injection — worth trying on every login form.
- Directory enumeration tools are not all equal. `dirb`'s default list found almost nothing here; `gobuster` with a bigger wordlist found the real paths.
- SQLMap saves a lot of time, but understanding *why* the injection works matters more than just running the tool.
- Cookies controlling access are a reminder that the server should never trust what the client sends about who you are.
- Don't give up when stuck — re-checking every page carefully helped a lot.
