Now FCU and Odroid are connected with USB to use mavros and QGC at the same time.

### USB
You have to set the parameter named "[CBRK_USB_CHK](https://docs.px4.io/en/advanced_config/parameter_reference.html#circuit-breaker)" to 197848 in QGroundControl.
Because it is not possible to arm a vehicle when you connect them with USB by default.

#### Reference
- http://discuss.px4.io/t/flying-with-usb/3387

### UART3
Connecting Pixhawk and Odroid via USB can cause problems as pointed in [this page](https://diydrones.com/group/voltarobots/forum/topics/usb-direct-connect-pixhawk-odroid-xu3?commentId=705844%3AComment%3A1964620&groupId=705844%3AGroup%3A1940122).
It might be better to connect them with UART3.