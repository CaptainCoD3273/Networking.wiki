```
# ---- WELCOME TO CCTC NETWORKING ---- #

The map of the environment has been provided in your home directory:
    student_net_range_blue_only.png

All activity PCAPS are provided here:
    /home/activity_resources/pcaps 

Below are a series of useful commands installed on this Internet_Host to use while you are in this course.

    1. To view your IP address and interface information:
        a. current =        ip address (ip addr)
        b. deprecated =     ifconfig

    2. To view your ARP cache:
        a. current =        ip neighbor (ip nei)
        b. deprecated =     arp -a

    3. To view open TCP and UDP sockets:
        a. current = 
            i. TCP =        ss -antlp
            ii. UDP =       ss -anulp
        b. deprecated =     netstat

    4. To view active processes:
        a. static =         ps -elf
        b. real-time =      top or htop

    5. To open file manager from the command line or X11 connection:
        a. nautilus
        b. pcmanfm

    6. Web Browsers:
        a. Firefox
        b. Chromium
        c. Konqueror

    7. To open images from the command line or X11 connection:
        a. Eye of Gnome =                   eog [file]
        b. Nomacs =                         nomacs [file]
        c. Eye of Mate =                    eom [file]
        d. GNU Image Manipulation Program = gimp [file]

    8. Network scanning:
        a. nmap
            -sT = TCP Full connection
            -sS = TCP SYN scanning
            -Pn = Disable ping sweep
            -sU = UDP scanning
        b. zenmap
        c. netcat
            TCP: nc -nzvw1 10.10.0.40 21-23 80
            UDP: nc -unzvw1 10.10.0.40 53 69
        d. ping
        e. traceroute

    9. Network Utilization:
        a. iftop
        b. iptraf-ng

    10. Packet Manipulation (requires root privileges):
        a. scapy
        b. hping3
        c. yersinia     yersinia -G

    11. Packet Sniffing (requires root privileges):
        a. Wireshark
        b. tcpdump
        c. p0f
        d. tshark

    12. Banner Grabbing:
        a. netcat
            Client: nc 10.10.0.40 22
            Listener: nc -lvp 1234
        b. telnet
            telnet 10.10.0.40
        c. wget
            wget -r http://10.10.0.40
            wget -r ftp://10.10.0.40
        d. curl
            curl http://10.10.0.40
            curl ftp://10.10.0.40

    13. DNS Query:
        a. whois
        b. dig
            Records:
                A - IPv4
                AAAA - IPv6
                NS - Name Server
                SOA - Start of Authority
                MX - Mail Server
                TXT - Human readable message

    14. Remote access:
        a. ssh
            ssh student@10.10.0.40
            ssh student@10.10.0.40 -p 2222
        b. telnet
            telnet 10.10.0.40
            telnet 10.10.0.40 23

    15. File Transfer:
        a. scp
            scp student@10.10.0.40:file .
            scp file student@10.10.0.40:
        b. netcat
            nc 10.10.0.40 1234 < file
            nc -lvp 1234 > file


10.50.37.151

ssh netX_studentX@10.50.33.33 -L NssXX:10.3.0.27:80 -NT

Task 3 - Donovian Tunnels Training: dig_dug_dig_dug

    Your Network Number is N (Given by Instructor)

    Credentials: net3_student13:password13

    X is your student number

    T3 (Atropia) Float IP address is - 10.50.33.33

    T4 (Pineland) Float IP address is - 10.50.22.92 (Note - You can only telnet here to act as an insider, this will not be a routed path)

31300 - 31399

1. ssh net3_student13@10.50.33.33 -L 31300:10.3.0.27:80 -NT
   wget localhost:31300
   cat index.html

2. ssh net3_student13@10.50.33.33 -D 9050 -NT
   proxychains wget -r ftp://10.3.0.1
   cat 10.3.0.1

3. telnet 10.50.22.92
   find / -name hint* 2> /dev/null
   find / -name flag* 2> /dev/null

4. telnet 10.50.22.92
   ssh net3_student13@10.3.0.10 -R 31300:localhost:22 -NT
   ssh net3_student13@10.50.33.33 -L 31301:localhost:31302 -NT
   ssh net3_student13@localhost -p 31301 -L 31303:10.2.0.2:80 -NT
   curl http://localhost:NssXX
   wget -r http://localhost:NssXX

5. ssh net3_student13@localhost -p 31303 -D 9050 -NT
   proxychains ./scan.sh
   wget -r ftp://10.2.0.2

6. ssh net3_student13@10.50.33.33 -D 9050 -NT
   proxychains ./scan.sh
   proxychains wget -r http://10.3.0.1

7. proxychains wget -r ftp://10.3.0.27

8. ssh net3_student13@10.50.33.33 -L 31310:10.4.0.1:22 -NT
   ssh net3_student13@localhost -p 31310 -D 9050 -NT
   
9.

10.

11.

Task 4
10.50.31.103

1. ssh student@10.50.37.151 -R 31310:localhost:22 -NT
   ssh -p 31310 net3_student@localhost -L 31321:localhost:80 -NT



ssh student@10.50.37.151 -R 31310:localhost:22 -NT
ssh net3_student13@localhost -p 31310 -L 31311:192.168.0.40:5555 -NT
ssh -p 5555 net3_student13@192.168.0.40 -R 31313:localhost:22 -NT
ssh -p 31311 net3_student13@localhost -L 31314:localhost:31313 -NT
ssh -p 31311 net3_student13@localhost -L 31312:172.16.0.60:23 -NT
ssh -p 31314 net3_student13@localhost -L 31315:172.16.0.90:2222 -NT
ssh -p 31315 net3_student13@localhost -D 9050 -NT
proxychains telnet 172.16.0.100



```

