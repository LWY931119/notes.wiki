前言：AWS FreeRTOS与节点使用MQTT协议做链接进行数据传输。现在希望能在FreeRTOS上跑起来http server，在网上找了一个mongoose，说是老牌的webserver解决方案
### nxp LPC54018
mongoose支持nxp LPC4008，AWS不支持，支持的是nxp LPC54018。

在AWS中nxp LPC54108 的Demo与stm的一样，过程也差不多，生成新项目，复制各种key，不再赘述。

现在我想把lwIP的包加在aws 的demo中，奇怪的是，本来没有问题的工程，加了新文件突然有问题了。本来明明存在的头文件和定义突然就找不见了，A_NETBUF_QUEUE_T

实际上LPC54108有一个base版，上面有RJ45，而且还有官方的demo存在httpserver。。
### STM32L475E
这个板子AWS支持但是mongoose不支持
### ESP8266可以支持mongoose
该板还支持arduino编程，成功建立httpserver。

该板还支持nodeMCU,可用lua脚本编程。
### ES32支持mongoose的OS