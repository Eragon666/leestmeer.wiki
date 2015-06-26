For our project we used some open-source libraries. We only tried to install it on Linux (Mint), so please use Linux when trying to setup all dependencies. 

# Dependencies

**Node.js**
* Node.js
* NPM package manager
* Autobahn (installed with npm install)
* Expressjs (installed with npm install)
* Nodemon (optional, for easy node script running)
* MongoDB (optional instructions available)

**Python**
* Python 2.7.6 or higher (>3 may give problems so preferred python 2.7.*)
* Autobahn (and dependencies)
* Crossbar.io
* jsonpickle (pip install jsonpickle) for json encode/decode
* NLTK (Optional instructions available)

# Optional instructions

**NLTK**

Install the NLTK library

* pip install -U nltk
* pip install numpy

After that we need to install some corpora

* start python
* import nltk
* nltk.download('alpino')
* nltk.download('conll2002')

**MongoDB**

For Etherpad we use MongoDB for the production database. 

Please find the appropriate documentation for your linux distribution for installing and configuring of MongoDB. 

To set the correct configuration inside etherpad, please see this blog: [MongoDB for Etherpad](http://blog.nikhilben.com/2013/11/01/etherpad-lite-and-mongo-db/)

At this moment on the test server, mongoDB is configured with the following accounts:

Admin account:
Username: Matthijs
Password: Leestmeer

Etherpad database:
Username: etherpad
Password: Leestmeer402