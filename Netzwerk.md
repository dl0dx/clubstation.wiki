Dieser Artikel beschreibt die derzeit bei DL0DX genutzten IPv4-Netze, die darin enthaltenen Knoten und die Netzwerk-Topologie.

## IPv4-Adressbereiche

### Clubstations-Netz
* Adressbereich: 192.168.22.0/24

### Hamnet-Backbone-Netz
* Adressbereich: 44.224.24.139/29
* Knoten:
 * 44.224.24.140 - Hamnet-Router bei DL0DX (bzw. DB0DUX)

### Hamnet-User-Netz
* Adressbereich: *noch nicht vergeben*

## Netzwerk-Topologie
Die aufgestellten Netzwerk-Switche sind über ein Switch-Interconnect-Netzwerk miteinander verbunden. Dabei handelt es sich um normales Ethernet mit VLAN-Tags. Die anderen Netze werden an den Switchen ohne VLAN-Tags bereitgestellt (siehe Beschriftung an den Switchen).
* VLAN 1: Clubstaions-Netzwerk
* VLAN 44: Hamnet-User-Netzwerk