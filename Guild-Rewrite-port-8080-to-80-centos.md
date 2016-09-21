link guilde http://proghowto.com/iptables-redirect-port-80-to-port-8080

   If using azure centos the first use config 
     VM server ->Network interface-> Network security goup -> click to group -> add Inbound security rules -> ip 80 and 8080


   Command 1: sudo iptables -A INPUT -i eth0 -p tcp --dport 80 -j ACCEPT
   Command 2: sudo iptables -A INPUT -i eth0 -p tcp --dport 8080 -j ACCEPT
   Command 3: sudo iptables -A PREROUTING -t nat -i eth0 -p tcp --dport 80 -j REDIRECT --to-port 8080
   Command 4: sudo service iptables save
   
   if not working please turn off firewall
     Stop command:   systemctl stop firewalld
     check status:   systemctl status firewalld
