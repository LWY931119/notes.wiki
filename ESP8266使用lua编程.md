### 烧录固件
[准备工作](https://roboindia.com/tutorials/Flash-esp8266-with-nodemcu-firmware)基于这个网站，主要步骤如下
1. 在该[ custom firmware build service ](https://nodemcu-build.com/)下载固件，固件不在github上发布了，而是有一个网站提供编译的和下载，编译后的固件会发送到邮箱里。
2. 收到邮件后，邮件内附了烧录程序的工具https://github.com/marcelstoer/nodemcu-pyflasher/releases 下载
3. 将固件用这个程序烧入板子以后就可以使用lua控制了，https://nodemcu.readthedocs.io/en/latest/en/modules/wifi/#wifistaconfig里面有API可以使用。
### 坑
 wifi.sta.config("abcdefg","123456789")不能用了，更新为
```bash
> station_cfg={}
> station_cfg.ssid="abcdefg"
> station_cfg.pwd="12345678"
> station_cfg.save=true
> wifi.sta.config(station_cfg)
```
nodemcu还开源不开源了，这个值得讨论。

ESPlorer也不能用，用luaLoader