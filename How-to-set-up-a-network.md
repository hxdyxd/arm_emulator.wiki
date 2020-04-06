Run arm emulator:  
```
arm_emulator -m linux -f zImage.arm-emulator -r rootfs.ext2
```
Open another terminal on the host and edit ‘forward.sh‘:  
```
PHY_DEV="ens33" # your host default networt device
TUN_DEV="tun0" # emulator created networt device
TUN_IP="10.0.0.1"
TUN_PEER_IP="10.0.0.2"
```
Run forward.sh in root mode:  
```
sudo bash forward.sh
```
Ping test for host:  
```
ping 10.0.0.2
```
Back to arm emulator:  
```
ping 10.0.0.1
```