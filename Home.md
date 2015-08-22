# Prerequisite

* python 3.4+ on Unix-based system
* openssl (optional, required to generate certificate and key)

# Install

* Download 'src' directory to anywhere you prefer

# Configuration

* cd to 'src' directory
* Run make_key.sh

    You will be prompted for some information. For most of them, the default values should do just fine. However, when prompted for 'Common Name', you should enter a arbitrary string and remember it.

* Edit config.py

    config.py may look like the following:

    ```
    SERVER = dict(
         run = False,
         listen = ('0.0.0.0', 443),
         connect = ('127.0.0.1', 22),
         password = b"I'm a happy little tcp forwarder",
         certfile = 'cert.pem'
         )

    CLIENT = dict(
         run = True,
         listen = ('127.0.0.1', 22),
         connect = ('1.2.3.4', 443),
         password = b"I'm a happy little tcp forwarder",
         hostname = 'server',
         cafile = 'ca.crt'
         )
    ```