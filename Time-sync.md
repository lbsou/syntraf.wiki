## RedHat 9

### Install chrony package
``dnf install chrony`` 
 
### Make sure it is running
``systemctl status chronyd.service``  

### Configure NTP server
Edit the following file and insert your NTP server ie: pool time.nrc.ca iburst
``vi /etc/chrony.conf``  

### Restart and validate
``systemctl restart chronyd.service``    
``systemctl enable chronyd.service``  
``chronyc sources -v``