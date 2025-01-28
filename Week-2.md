### 2.1 Host Discovery
* Deliverable 1 
* *  which was to just be able to open up wireshark to then take a screenshot of what was in the eth0 once and filtered it to find whatever traffic was through the icmp
* Deliverable 2
* * Was to write either a bash script or or one liner to ping ip's in the range of 10.0.5.2 - 10.0.5.50  your script should output a list of "up ip addresses" into a file called sweep.txt. And as for the code bash script goes is down below:
> For ip in $(seq 2 50);
> do
>	Ping -c 1 10.0.5.$ip | grep “64 bytes from” | awk ‘{print}’ | tr -d ‘:’
> done

* Deliverable 3 
* * We needed to do the same thing but with fping.  Investigate the switches that allow you to provide a range of ip addresses as well as reporting the "up" hosts. And as for the code bash script goes is down below:
> fping -ga 10.0.5.2 10.0.5.50 2>/dev/null >> sweep.txt

* Deliverable 6
* *  Write a bash one liner or script that conducts an nmap -sn scan of 10.0.5.2-50 and outputs the list of ip addresses to sweep3.txt similarly to the code written for ping and fping
> sudo nmap -n -sn 10.0.5.2-50 | awk '/Nmap scan report for/ {print $5}' >> sweep.txt

* Issues
* * Primarily there were a lot of issues when trying to start the bash script which led to my peers look through sources and ultimatey found somethings and used -help to ultimately try to get to what we have the scripts up above.

### Assignment 2.1 Port Scanning 1
* >  sudo nmap -p 3389 10.0.17.21 (For port scanning against RDP port) (3389 is RDP tcp port)
* >  sudo nmap -sV -p 3389 10.0.17.21 (For version detection)
* >  sudo nmap -A -p 3389 10.0.17.21 (Aggressive Scan)
* >  sudo nmap -p 1-6000 10.0.17.21 (For port range)
* >  sudo nmap -sV -O -sC -p 3389 10.0.17.21 (For version detection, script scanning, OS detection)
* How to enable RDP on Windows
* Go to the control panel
* System and Security
* Allow remote access
* Turn on remote services

### Assignment 2.1 Port Scanning 2

> *  sudo nmap -p 3389 10.0.17.21 (For port scanning against RDP port) (3389 is RDP tcp port)
> *  sudo nmap -sV -p 3389 10.0.17.21 (For version detection)
> *  sudo nmap -A -p 3389 10.0.17.21 (Aggressive Scan)
> *  sudo nmap -p 1-6000 10.0.17.21 (For port range)
> *  sudo nmap -sV -p 3389,445,135,139 10.0.17.21 (For version detection, script scanning, OS detection
> *  sudo nmap -sV -O -sC -p 3389,445,135,139 10.0.17.21 (For version detection, script scanning, OS detection)
*  How to enable RDP on Windows
*  Go to the control panel
* System and Security
*  Allow remote access
*  Turn on remote services
* Reflection
*  This week covered a lot of different methods to scan, and what each command focuses on. Labs and assignments went very well, I didn't struggle too much at all. It was cool to discover more about Nmap, and its functions. I've been exposed to Nmap previously, but I've never gone in-depth with Nmap. Now I know more about Nmap's potential as a tool.