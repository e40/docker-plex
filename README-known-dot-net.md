
To get the latest server:

 1. `make diffnew` (does `git remote update`)
 1. `git rebase upstream/master` (if changes look good)
 1. `make`
 1. `./my-run.sh` -- check log messages for errors -- see below for
    the usual output
 1. test in a browser, check `Settings` > `General` to make sure the
    version installed is "Up to date" now
 1. `git push origin +master` (force push, because we rebased on
    upstream)

Usual output of `my-run.sh`:

```
@box[git:master]$ ./my-run.sh
+ name=lsio-plex
++ docker ps -aqf name=lsio-plex
+ current=c83457bd138a
+ '[' c83457bd138a ']'
+ docker stop c83457bd138a
c83457bd138a
++ docker ps -aqf name=lsio-plex
+ docker rm c83457bd138a
c83457bd138a
++ id -u
++ id -g
+ docker run -d --name lsio-plex --network=host --restart unless-stopped -p 1900:1900/udp -p 3005:3005/tcp -p 32400:32400/tcp -p 32410:32410/udp -p 32412:32412/udp -p 32413:32413/udp -p 32414:32414/udp -p 32469:32469/tcp -p 5353:5353/udp -p 8324:8324/tcp -e TZ=America/Los_Angeles -e PLEX_CLAIM=claim-... -e ADVERTISE_IP=http://plex.../ -h box... -v /me/tplex/plex-config:/config -v /me/tmp/pms-docker-plexinc-transcode-tmp:/transcode -v /me/tplex/content:/data -e VERSION=docker -e PUID=500 -e PGID=500 -e CHANGE_CONFIG_DIR_OWNERSHIP=false -e ALLOWED_NETWORKS=192.168.0.0/24 --user root my-lsio-plex
WARNING: Published ports are discarded when using host network mode
9c53eb5c5f1ad5dd46aca1a5ce5de9d9d421d0f8a78ecc0d3f3050e379dc42dc
++ docker ps -aqf name=lsio-plex
+ docker logs -f 9c53eb5c5f1a
[migrations] started
[migrations] no migrations found
───────────────────────────────────────
  _____ __ __ _____ _____ _____ _____
 |     |  |  |   __|_   _|     |     |
 |   --|  |  |__   | | | |  |  | | | |
 |_____|_____|_____| |_| |_____|_|_|_|
       _____ __ __ _ __    ____
      | __  |  |  | |  |  |    \
      | __ -|  |  | |  |__|  |  |
      |_____|_____|_|_____|____/

  Based on images from linuxserver.io
───────────────────────────────────────

To support LSIO projects visit:
https://www.linuxserver.io/donate/

───────────────────────────────────────
GID/UID
───────────────────────────────────────

User UID:    500
User GID:    500
───────────────────────────────────────
Linuxserver.io version:
Build-date:
───────────────────────────────────────

Setting permissions on /transcode
**** Server already claimed ****
Docker is used for versioning skip update check
[custom-init] No custom files found, skipping...
Starting Plex Media Server. . . (you can ignore the libusb_init error)
Connection to localhost (::1) 32400 port [tcp/*] succeeded!
[ls.io-init] done.
Critical: libusb_init failed
```
