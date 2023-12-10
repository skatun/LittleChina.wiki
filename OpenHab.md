So here I need to write down some information
# Sitemaps


# SSH
The DNS server name is oh2, if that fails then you can use 192.168.0.10 most likely, double check with FING app

To log in use a ssh client such as putty, 
username and password is given on https://v2.openhab.org/docs/installation/openhabian.html and also below

once logged in we can restart openhab with this command

sudo systemctl restart openhab2.service

# Samba share

Connect to the Samba network shares with username openhabian and password openhabian. Putty oh2 same as samba 

Connect to the openHAB Log Viewer (frontail): http://oh2:9001.

# My openhab
The remote server is located on 