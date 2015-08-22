# Prerequisite

* python 3.4+ on Unix-like system
* openssl (optional, required to generate certificate and key)

# Installation

* Download 'src' directory to both your server and client.

# Configuration

* cd to 'src' directory
* Run make_key.sh

    * You will be prompted for some information. For most of them, the default values should do just fine. However, when prompted for 'Common Name', you should enter a arbitrary string and remember it.

* Edit config.py

    config.py may look something like:

    ```
    SERVER = dict(
         run = False,
         listen = ('0.0.0.0', 443),
         connect = ('127.0.0.1', 22),
         password = b'this is a example password',
         certfile = 'cert.pem'
         )

    CLIENT = dict(
         run = True,
         listen = ('127.0.0.1', 22),
         connect = ('1.2.3.4', 443),
         password = b'this is a example password',
         hostname = 'server',
         cafile = 'ca.crt'
         )
    ```
    As you may see, there are two sections of configuration: `SERVER` `CLIENT`. From now on, we shall use `SEC['fld']` to denote field `fld` in section `SEC`. For example, `SERVER['run']` denotes field `run` in section `SERVER`, which is, line 2. 

    In section `SERVER`:

    * `run = True` for server configuration, `run = False` for client configuration.

    * `listen = (host, port)`
        Use `443` for `port` for better obfuscation. This could, however, require root privilege. Use a number greater then `443` if you could-not/would-not grant root privilege. Using `'0.0.0.0'` for host usually suffice for ordinary use.

    * 