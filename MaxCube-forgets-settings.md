For Cubes forgetting their settings a daily reset may help.
E.g. with some Raspberry Pi or similar Linux system:

`sudo apt install socat`

`sudo someeditor /etc/crontab`

```
# ...
# m h dom mon dow user	command
# ... 
11 22	* * *	pi	/usr/bin/socat -u -x exec:'/bin/echo -n eQ3Max**NEQrfaddrsR' UDP4:MaxCubeIpOrDns:23272 2>&1 | /usr/bin/tee -a /tmp/maxreset.log
```
