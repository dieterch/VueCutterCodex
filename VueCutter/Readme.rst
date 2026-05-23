Quart VueCutter
========
\(c\) 2024 Dieter Chvatal

- This is a fullstack web-application with a backend in Python using the Quart framework, the backend is responsible for providing the frontend with the necessary data and for executing the cutting process. The cutting process is executed by an rq worker, which is started as a seperate process 'python worker.py'.  
- ffmpeg is required for picture extraction and movie cut.  
- The rq queue requires a redis server. In my case, the redis server is provided by a docker container (specified by a docker-compose.yml file).
- The frontend consists of a vuetify-vue SPA located in the subfolder vue-cutter. The compiled application is delivered by the Quart ASGI Webserver, so rest Interface and frontend share one 'ip:port'.
- A Plex Server in the local network is obviously required. python PlexAPI package is used to access the Plex Server. 

Installation
------------
To configure this application, you have to create a **config.toml** file in the same directory as this file with the following content:
:: 
  redispw = 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx'
::

Copy **servers.example.json** to **servers.json** in the same directory for Plex server definitions:
::
  cp servers.example.json servers.json
::

VueCutter also creates a runtime cache file named **server-status.json** in the same directory. This file stores the last known online/offline state of the configured Plex servers so the application can start faster after a restart. It is generated automatically and should stay local.

Then edit **servers.json**:
::
  [
    {
      "id": "plex1",
      "name": "Main Plex",
      "url": "http://xx.xx.xx.xx:32400",
      "token": "xxxxxxxxxxxxxxxxxx",
      "fileserver": "xx.xx.xx.xx",
      "media_root": ""
    }
  ]
::

Software:
:: 
  1.create a folder on a raspberry pi 4+ or similar device: git clone https://github.com/dieterch/VueCutter.git
  2.install the python part in a virtual envirinment with the following commands:
    a) python -m venv venv
    b) source venv/bin/activate
    c) pip install -r requirements.txt
  3.Install the frontend with the following commands:
    a) cd vue-cutter
    b) npm install
    c) npm run build
::

Create a redis server with the following docker-compose.yml:
::
 version: '3.8'
 services:
   server:
     image: redis:6.2-alpine
     restart: always
     ports:
       - '6379:6379'                                                       
     command: redis-server --save 20 1 --loglevel warning --requirepass xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
     volumes:
       - server:/data
 volumes:
   server:
     driver: local
::

Start
------
- start and fetch the redis server from docker with 'docker-compose up'
- install tmux
- copy _VueCutter to your home directory
- . _VueCutter
- manually leave tmux with **ctrl+b and d** (processes now in background)
- attach to tmux with **tmux attach**
- stop each process with ctrl+c with tmux attached

Server status startup behavior
------------------------------

- On startup, VueCutter loads the last known Plex server status from **server-status.json** instead of waiting for a full synchronous probe of every server.
- A background refresh then checks the configured Plex servers and updates the cached state.
- In the current frontend, cached states are marked as **cached** until the refresh completes.
- A refresh icon next to the server selector triggers a manual rescan of all configured Plex servers.
- When a user actively selects a server, VueCutter still performs a live check for that server before using it for preview or cutting.

Release History
---------------

- 0.0.1 initial release as Quartcutter
- 0.1.0 frontend updated to vue 3 / Vuetify 3
- Work in progress

Meta
----

My Name – dieter.chvatal@gmail.com

Distributed under the MIT license. See ``LICENSE`` for more information.

`https://github.com/dieterch/vuecutter <https://github.com/dieterch/>`__


Contributing
------------

1. Fork it (https://github.com/dieterch/vuecutter)
2. Create your feature branch (``git checkout -b feature/fooBar``)
3. Commit your changes (``git commit -am 'Add some fooBar'``)
4. Push to the branch (``git push origin feature/fooBar``)
5. Create a new Pull Request
