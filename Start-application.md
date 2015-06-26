**Python application**


**Etherpad**

1. Go to Site/
2. 'bash etherpad-lite/bin/run.sh'

**Socket**

First start crossbar: 

1. Go to Scripts/router
2. Type 'crossbar start'

Now start the autobahn server: 

1. Go back to Scripts/
2. Type 'python connect.py'

After everything has been succesfully launched you can go to localhost:9001 (if launched locally) or to *site-url*:9001/