This collection of tools was created and adapted for Zabbix 2.2.9.   They require creating macros for {{$SNMP_COMMUNITY} to connect to the correct SNMP community.  The templates that access interfaces also require the {$INTF_REGEXP} macro.  It does not need a value, however you can limit the interfaces by specifying it's value in that macro.

These templates may require creating some value mapping.  There are many ways to do this and no simple import/export means in Zabbix to copy what I created.  I have placed a file with a very quick copy/paste of all my value mappings in my repository.  Feel free to look at it for ideas or shameless copying.


