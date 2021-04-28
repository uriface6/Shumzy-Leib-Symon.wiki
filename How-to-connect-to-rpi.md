# for gui:
1. download vnc viewer
2. connect rpi to pc with rj45 cable (& connect to power, wait a bit for the rpi to open vnc automatically)
3. open cmd: `ping raspberrypi` to see if rpi is connected. should show `response from raspberrypi.local:...`.
4. open vncserver and type `raspberrypi` to connect
5. uname/pwd == pi  
done.

# for cli:
option a: just connect rpi to pc + power and use shortcut link [here](https://github.com/uriface6/Shumzy-Leib-Symon/blob/main/rpi.lnk)

option b:
1. connect rj45 to rpi and pc + power to rpi.
2. download putty
3. open putty and enter hostname `raspberrypi`
4. uname/pwd == pi
done.