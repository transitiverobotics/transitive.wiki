If you get this error during agent installation
```sh
npm ERR! code 1
npm ERR! path /home/transitive/.transitive/node_modules/@transitive-robotics/robot-agent
npm ERR! command failed
npm ERR! command sh -c sh postinstall.sh
npm ERR! robot-agent postinstall!
```
then your users seems to lack the systemd env vars for user services. Try:
```
export DBUS_SESSION_BUS_ADDRESS="unix:path=/run/user/$UID/bus"
export XDG_RUNTIME_DIR=/run/user/$UID
```
