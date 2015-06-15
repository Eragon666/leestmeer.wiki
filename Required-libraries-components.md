For our project we used some open-source libraries. We only tried to install it on Linux (Mint), so please use Linux when trying to setup all dependencies. 

# Dependencies

**Node.js**
* Node.js
* NPM package manager
* Autobahn (installed with npm install)
* Expressjs (installed with npm install)
* Nodemon (optional, for easy node script running)

**Python**
* Python 2.7.6 or higher (preffered python 2.7.*)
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