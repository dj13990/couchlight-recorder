# CouchLight Recorder (Docker)

A small home server for CouchLight. It records what CouchLight on your iPhone, iPad and Apple TV asks for and plays it back on your home network.

## Install with Docker

    docker run -d --name couchlight-recorder --restart unless-stopped \
      -p 8790:8790 \
      -p 8791:8791 \
      -e HOST_ADDRESSES=192.168.1.20 \
      -v /path/to/config:/config \
      -v /path/to/recordings:/recordings \
      ghcr.io/dj13990/couchlight-recorder:latest

Replace 192.168.1.20 with this machine's address on your home network, and the two paths with folders on your disk.

## Compose

    services:
      couchlight-recorder:
        image: ghcr.io/dj13990/couchlight-recorder:latest
        restart: unless-stopped
        ports: ["8790:8790", "8791:8791"]
        environment:
          HOST_ADDRESSES: 192.168.1.20
          RECORD: "on"
        volumes:
          - ./config:/config
          - ./recordings:/recordings

## First run

1. Open http://YOUR-SERVER:8790/ in a browser. The same page is also at https://YOUR-SERVER:8791/ (encrypted). Your browser warns once that the certificate is the recorder's own: that is expected. Keep both ports on your home network only.
2. Sign in with Apple once, using the Apple Account your devices use for iCloud.
3. Apple may show an Allow prompt on your iPhone. If not, tap "Didn't get a verification code?" and ask for a text.

Your sign-in and settings live only in the /config folder you chose. Keep that folder to stay signed in.

## Settings

- RECORD: on records what your devices ask for. off only signs in and follows your devices' setup.
- PREMAKE: on (default) makes the smaller take-it-with-you copy of each finished recording ahead of time, about 1 GB an hour of extra disk. off makes it when you ask.
- HOST_ADDRESSES: this server's home-network address (several allowed, separated by commas).
- Quick Sync: on Unraid, pass /dev/dri for faster travel copies. Leave it out if you have no Intel graphics.

## Unraid

Install from Community Apps (search CouchLight), or add templates/couchlight-recorder.xml from this repo as a template.

## License

The files in this repository (template, README, icon) are MIT licensed. The CouchLight app and the container image are separate and are not covered by this license.
