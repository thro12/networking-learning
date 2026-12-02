# EC2 Web Server Lab - two Apache servers

*AWS fundamentals · hands-on lab · 1 December 2026*

## 1. What this lab builds

Two EC2 instances, each running the Apache web server. Each server shows its own name (server-1 and server-2), so you can see exactly which machine answered the browser. This is the setup a load balancer sits in front of later.

## 2. The idea in simple words

- An **EC2 instance** is one rented computer in AWS.
- **Apache (`httpd`)** is the program that answers browser requests and serves the web page.
- The **security group** is the instance's firewall. The browser needs port 80 (HTTP) open, or the page loads forever and never shows.
- **`systemctl`** is the Linux service manager: `start` runs Apache now, `enable` makes it come back after every reboot.

## 3. Build steps (executed on both servers)

**STEP 1 - launch the instance (EC2 console):** Amazon Linux 2023 image, free-tier instance type, and a security group that allows SSH (22) and HTTP (80).

**STEP 2 - terminal, one line at a time:**

```
sudo -i
dnf install -y httpd
systemctl start httpd
systemctl enable httpd
echo server-1 > /var/www/html/index.html
systemctl status httpd
```

`status` should show **active (running)**. For the second instance, the only change is the echo line: `echo server-2 > /var/www/html/index.html`.

**STEP 3 - check in a browser:** open `http://<server-1 public IP>` and it shows `server-1`; the second instance shows `server-2`. (Public IPs are left out here on purpose - they change every time an instance stops and starts.)

## 4. Mistakes this lab actually hit (and the fixes)

- **"not found" when restarting Apache:** Apache was never installed yet - like trying to reopen a shop that was never built. Fix: `dnf install -y httpd` first.
- **Page did not change after echo:** the `echo` ran in the home folder, so `index.html` landed in the wrong place. Apache only reads `/var/www/html`, so the full path in the echo line matters.
- **"access denied" after the session reset:** the prompt fell back to the normal `ec2-user`. Fix: `sudo -i` to become root before the install and file writes.

## 5. Why a load balancer goes in front

A load balancer is like the staff member at a big shop who sends each customer to a free billing counter. Three things worth knowing:

- **It only splits traffic** across the servers that already exist - it does not create new ones.
- **Adding servers takes minutes, a sale rush hits in seconds.** That gap is why big sites still slow down during a sale even with many servers.
- **Companies do run fewer servers on purpose.** Servers cost money for every hour they run, so a normal day gets a small fleet and auto scaling adds more only when traffic rises, then removes them again. The full answer to a sale rush is load balancer + auto scaling + caching + queues, not just more machines.

## 6. Next step

Put an Application Load Balancer in front of server-1 and server-2 so one address splits traffic between them. That part is not built yet in this lab.

---
*Sources: AWS docs - What is an Application Load Balancer? https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html · AWS docs - What is Amazon EC2 Auto Scaling? https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html · Lab executed in the author's own AWS account on 1 December 2026; the steps and mistakes above are the ones observed during that run.*
