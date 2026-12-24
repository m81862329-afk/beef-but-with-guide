===============================================================================

    Copyright (c) 2006-2026 Wade Alcorn - wade@bindshell.net
    Browser Exploitation Framework (BeEF) - https://beefproject.com
    See the file 'doc/COPYING' for copying permission

===============================================================================

What is BeEF?
-------------

__BeEF__ is short for __The Browser Exploitation Framework__. It is a penetration testing tool that focuses on the web browser.

Amid growing concerns about web-borne attacks against clients, including mobile clients, BeEF allows the professional penetration tester to assess the actual security posture of a target environment by using client-side attack vectors. Unlike other security frameworks, BeEF looks past the hardened network perimeter and client system, and examines exploitability within the context of the one open door: the web browser. BeEF will hook one or more web browsers and use them as beachheads for launching directed command modules and further attacks against the system from within the browser context.


Get Involved
------------

You can get in touch with the BeEF team. Just check out the following:


__Please, send us pull requests!__

__Web:__ https://beefproject.com/

__Bugs:__ https://github.com/beefproject/beef/issues

__Security Bugs:__ security@beefproject.com

__Twitter:__ [@beefproject](https://twitter.com/beefproject)

__Discord:__ https://discord.gg/25wT2P8pwx

Requirements
------------

* Operating System: Mac OSX 10.5.0 or higher / modern Linux. Note: Windows is not supported.
* [Ruby](https://www.ruby-lang.org): 3.0 or newer
* [SQLite](http://sqlite.org): 3.x
* [Node.js](https://nodejs.org): 10 or newer
* The gems listed in the Gemfile: https://github.com/beefproject/beef/blob/master/Gemfile
* Selenium is required on OSX: `brew install selenium-server-standalone` (See https://github.com/shvets/selenium)

Quick Start
-----------

__The following is for the impatient.__

The `install` script installs the required operating system packages and all the prerequisite Ruby gems:

```
$ ./install
```

For full installation details, please refer to [INSTALL.txt](https://github.com/beefproject/beef/blob/master/INSTALL.txt) or the [Installation](https://github.com/beefproject/beef/wiki/Installation) page on the wiki.

Upon successful installation, be sure to read the [Configuration](https://github.com/beefproject/beef/wiki/Configuration) page on the wiki for important details on configuring and securing BeEF.


Documentation
---

* [User Guide](https://github.com/beefproject/beef/wiki#user-guide)
* [Frequently Asked Questions](https://github.com/beefproject/beef/wiki/FAQ)
* [JSdocs](https://beefproject.github.io/beef/index.html)


Usage
-----
#### DO THIS BEFORE YOU START THE SERVER!!!!

use this command to portforward your server:

```cloudflared tunnel --url https://127.0.0.1:3000 --no-tls-verify```

this needs to be done by installing cloudflared how ever you want my method is:

```
mkdir -p ~/.local/bin
cd /tmp
uname -m
curl -fL -o cloudflared   https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64 (which ever version you need for this)
chmod +x cloudflared
mv cloudflared ~/.local/bin/
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
cloudflared --version
```

then you would change the following from whatever you have now to whatever I had in this params:

```
credentials:
        user:   "kali" (These both need to be different from the original creds but can be the same of each other)
        passwd: "kali"
```
```
public: (uncomment all of this down to the end line of this block)
           host: "whatever-cloudflare-gives-you-paste-here.trycloudflare.com" # public hostname/IP address
           port: "443" # public port (443 if the public server is using HTTPS)
           https: true # true/false (change this to trycloudflare)
```
```
allow_reverse_proxy: true (change this to true)
```
```
https:
            enable: true (change this to true)
```
and finally you can start beef using:
```
./beef
```
if cloudflared is installed, then just return ti the first command in this file to starrt your server.
there is also one thing that is really important to do:

make sure you change the public host because it wont work if you haven't.