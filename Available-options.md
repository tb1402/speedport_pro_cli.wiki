```
-h, --help:            show help message and exit

-v, --version:         show version number and exit

-p password, --password password:
                       Your password for the Speedport Web UI ([speedport.ip](speedport.ip))

-m mode, --mode mode:  Set the mode (s -> static, print information once and exit / d -> dynamic, refresh information after given time) (default: static)
                       You can use -t to specify the refresh interval (dynamic mode only)

-t refreshTime, --time refreshTime: 
                       Time (in seconds) to wait until data is refreshed. (dynamic mode only) (default and minimum: 2)

-w frequency, --wifi frequency:  
                       Information about the WiFi interface configuration with given frequency (2.4 or 5) and connected clients.
                       The information contains: current channel, connected clients, interface MAC, power...

-ip addressType, --ipAddress addressType: 
                       Print IP address information (e for external; mode selection will be ignored because only static is available)

-sl printSyslog, --syslog printSyslog
                       Print syslog of speedport. You must specify the verbosity, e.g. 0. The higher the number, the more old messages will be loaded. 
                       (You can ex- or include certain message types with -slf)

-slf syslogFilter syslogFilter, --syslog_filter syslogFilter syslogFilter
                       ARGUMENT DOES NOTHING WHEN -sl IS NOT SET!!
                       Ex - or include entries in the syslog. Use in, to include and ex, to exclude, followed by one or more option.
                       Following options are possible:
                       e -> E-Mail Notifications
                       wui -> Login attempts to Web Interface
                       t -> Entries related to time settings
                       v -> Voice, telephony
                       dd -> Dynamic DNS
                       l -> LTE, SIM Card
                       d -> DSL, configurator service
                       i -> IGMP
                       w -> WiFi
                       vpn -> vpn
                       dh -> DHCP
                       u -> unclassified
                       You can choose multiple options, they must be separated with a comma.
                       E.g. -slf in w (show only entries related to wifi events) or -slf ex "dh,wui" to exclude entries related to DHCP and webui login attempts.
```