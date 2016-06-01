Welcome to the dynapoint wiki!

## Development Questions:

**Should DynaPoint be LUA or Ansi C ?**

Current DynaPoint CodebAse is based on lua scripts.
Difference in size of dependencies is about:

```
70539 May 28 09:56 bin/packages/mips_34kc/base/liblua_5.1.5-1_mips_34kc.ipk
5935 May 28 13:21 bin/packages/mips_34kc/base/libubus-lua_2016-01-26-619f3a160de4f417226b69039538882787b3811c_mips_34kc.ipk
6212 May 28 13:21 bin/packages/mips_34kc/base/libuci-lua_2016-03-31.1-1_mips_34kc.ipk
5403 May 28 09:56 bin/packages/mips_34kc/base/lua_5.1.5-1_mips_34kc.ipk
```

**How to avoid the current workaround to call ubus notification via files/shellscript ?**

**Include device identifier within the freifunk-maintenance SSID, e.g. last 4 digits of the wifi mac adress**