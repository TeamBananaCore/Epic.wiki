<h3>How to make your RPI send MAC and local IP as an email through gmail on startup.</h3>

* Make a python file, fill in your own login (probably smart to make a new gmail-account for this purpose only). See the template below:

```python
import socket
import smtplib
import sys
import time

# need to give the RPI some time to set up internet-connection, else this wont work
time.sleep(120)

mac = open('/sys/class/net/eth0/address').read()
# universal way to find local IP
localIP = ([l for l in ([ip for ip in socket.gethostbyname_ex(socket.gethostname())[2] if not ip.startswith("127.")][:1], [[(s.connect(('8.8.8.8', 53)), s.getsockname()[0], s.close()) for s in [socket.socket(socket.AF_INET, socket.SOCK_DGRAM)]][0][1]]) if l][0][0])

# enter your login-credentials here
fromaddr = 'something@gmail.com'
toaddrs  = ['yourownadress@gmail.com']
msg = "MAC:\n" + str(mac) + "\nIP: \n" + str(localIP)

msg = "\r\n".join([
  "From: sanderACRPI@gmail.com",
  "To: hanakmumakil23@gmail.com",
  "Subject: MAC and IP",
  "",
  msg
  ])
  
# Credentials (if needed)  
username = 'something@gmail.com'
password = 'passwordOfSomething@gmail.com'
  
# The actual mail send  
server = smtplib.SMTP('smtp.gmail.com:587')
server.ehlo()
server.starttls()  
server.login(username,password)
for toad in toaddrs:
    server.sendmail(fromaddr, toad, msg)  
server.quit()
sys.exit()
```


* Open the terminal on your RPI, enter "sudo cronetab -e"

* Scroll down (with the down-key) until you are at the bottom of this wall of text. Now add a new line under it all "@reboot python /filepathtoyourpythonfile/yourpythonfile.py &"

* Now to test if its actually working, enter "sudo reboot" and give it a couple minutes. An email containing your RPIs MAC and local IP should now appear in your inbox.