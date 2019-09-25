## Mikrotik

#### Collect destination ip:

```
/ip firewall raw
add action=add-dst-to-address-list address-list=listdestinationip address-list-timeout=none-static chain=prerouting
```
#### Export the destination ip list:
```
/ip firewall address-list export file=ip-firewall-listip.rsc
```