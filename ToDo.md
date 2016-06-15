* test full internet availability
    * minimal http download with wget --spider (only downloads header) [1]
    * use wget instead of pingcheck?
* more information in ssid
    * identifier (hostname, parts of macadress, custom-defined names in /etc/config/wireless?)
    * reason why AP is offline?
* analyze systematically why AP is offline
* logging
    * keep track, when AP was offline
    * statistics
* LUA or Ansi C ?
* extension to luci web interface
    * per interface configuration
    * dns configuration
* best default zeroconf ?
* support multiple rules (support for dynapoint_rule 'my-custom-rule')



[1] example: wget -q --timeout=5 --spider http://www.example.com  
wait max. 5 seconds for response; -q means no output when successful (otherwise errormessage)