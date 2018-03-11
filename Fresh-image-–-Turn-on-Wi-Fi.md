At the prompt of a LicheePi Zero buildroot, enter:

```bash
# modprobe r8723bs
[  853.590836] r8723bs: module is from the staging directory, the quality is unknown, you have been warned.
[  853.608076] RTL8723BS: module init start
[  853.612042] RTL8723BS: rtl8723bs v4.3.5.5_12290.20140916_BTCOEX20140507-4E40
[  853.619185] RTL8723BS: rtl8723bs BT-Coex version = BTCOEX20140507-4E40
[  853.627043] pnetdev = c324f800
[  853.665021] RTL8723BS: rtw_ndev_init(wlan0)
[  853.685641] RTL8723BS: module init ret =0
# [  853.728097] rtl8723bs: acquire FW from file:rtlwifi/rtl8723bs_nic.bin
```

Create a Wi-Fi authentication file by entering:

```bash
cat <<EOF > /etc/wpa_supplicant.conf
ctrl_interface=/var/run/wpa_supplicant
ctrl_interface_group=0
ap_scan=1
network={
	ssid="<SSID>"
	psk="<PASSWORD>"
	scan_ssid=1
	key_mgmt=WPA-EAP WPA-PSK IEEE8021X NONE
	pairwise=TKIP CCMP
	group=CCMP TKIP WEP104 WEP40
	priority=5
}
EOF
```

where "`<SSID>`" and "`<PASSWORD>`" are your actual credential for accessing the Wi-Fi network.

Then, start the wpa_supplicant authentication daemon by entering:

```bash
# wpa_supplicant -Dnl80211 -iwlan0 -c/etc/wpa_supplicant.conf -B
Successfully initialized wpa_supplicant
rfkill: Cannot open RFKILL control device
# [ 1121.098166] RTL8723BS: nolinked power save leave
[ 1123.297349] RTL8723BS: nolinked power save enter
[ 1128.308249] RTL8723BS: nolinked power save leave
[ 1130.291053] RTL8723BS: rtw_set_802_11_connect(wlan0)  fw_state = 0x00000008
[ 1130.587809] RTL8723BS: start auth
[ 1130.594208] RTL8723BS: auth success, start assoc
[ 1130.605361] RTL8723BS: rtw_cfg80211_indicate_connect(wlan0) BSS not found !!
[ 1130.612492] RTL8723BS: assoc success
[ 1130.619426] RTL8723BS: send eapol packet
[ 1130.627780] RTL8723BS: send eapol packet
[ 1130.738849] RTL8723BS: set pairwise key camid:4, addr:00:24:d4:d0:be:08, kid:0, type:AES
[ 1130.747637] RTL8723BS: set group key camid:5, addr:00:24:d4:d0:be:08, kid:2, type:AES
```

By default, a DHCP client daemon is launched, that will get you a dynamic IP address on the network. After a while you should see the assigned address using:

```bash
# ifconfig wlan0
wlan0     Link encap:Ethernet  HWaddr A0:2C:36:0F:99:01  
          inet addr:192.168.0.37  Bcast:192.168.0.255  Mask:255.255.255.0
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:37 errors:0 dropped:48 overruns:0 frame:0
          TX packets:9 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:6592 (6.4 KiB)  TX bytes:1531 (1.4 KiB)
```

Here, we got "192.168.0.37". It is now possible to access the Internet:

```bash
# ping www.google.com
PING www.google.com (209.85.202.147): 56 data bytes
64 bytes from 209.85.202.147: seq=0 ttl=45 time=47.600 ms
64 bytes from 209.85.202.147: seq=1 ttl=45 time=45.087 ms
64 bytes from 209.85.202.147: seq=2 ttl=45 time=36.013 ms
^C
--- www.google.com ping statistics ---
3 packets transmitted, 3 packets received, 0% packet loss
round-trip min/avg/max = 36.013/42.900/47.600 ms
```