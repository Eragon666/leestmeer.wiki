**Python application**


**Etherpad**

1. Go to Site/
2. 'bash etherpad-lite/bin/run.sh'

Start MongoDB

**Socket**

First start crossbar:
1. Go to Scripts/router
2. Type 'crossbar start'

Now start the autobahn server:
1. Go back to Scripts/
2. Type 'python connect.py'

Now start the node connector
1. Go to Site/
2. Run socket.js, you can do this with 'node socket.js' or if installed 'nodemon socket.js'

