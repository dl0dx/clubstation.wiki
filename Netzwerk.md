Dieser Artikel beschreibt die derzeit bei DL0DX genutzten IPv4-Netze, die darin enthaltenen Knoten und die Netzwerk-Topologie.

## IPv4-Adressbereiche

### Clubstations-Netz
* Adressbereich: 192.168.22.0/24
* DHCP-Bereich: 192.168.22.101 - 192.168.22.149
* Knoten:
  * 192.168.22.1 - Internet-Router bei DL0DX, bintec R232bw
  * 192.168.22.5 - schaltbare Steckdosenleiste, Koukaam Netio 230b
  * 192.168.22.81 - Switch 1 (innen), Longshine LCS-GS9428
  * 192.168.22.82 - Switch 2 (_inaktiv_), Longshine LCS-GS9428
  * 192.168.22.83 - Switch 3 (außen), Longshine LCS-GS9428
  * 192.168.22.110 - WebRX, Raspberry Pi
  * 192.168.22.250 - Anwesenheits-Sensor, Raspberry Pi
  * 192.168.22.254 - Hamnet-Router bei DB0DUX (bzw. DL0DX), Mikrotik RB450, __DHCP-Server__
  * 192.168.22.??? - AccessPoint für WLAN "DL0DX"
  * 192.168.22.??? - Hamnet-Telefon, Linksys SPA941
  * DHCP - LoraWAN-Empfänger (außen), Lorix One
  * DHCP - Freifunk-Router (außen), TP-Link TL-WA801ND
  * DHCP - diverse PCs und WLAN-Geräte

### Hamnet-Backbone-Netz
* Adressbereich: 44.224.24.139/29
* Knoten:
  * 44.224.24.137 - Hamnet-Router bei DB0DSP, Mikrotik RB1200
  * 44.224.24.138 - Nanostation bei DB0DSP (Funkbrücke zu DB0DUX), Ubiquiti NanoStation M5
  * 44.224.24.139 - Nanostation bei DB0DUX (Funkbrücke zu DB0DSP), Ubiquiti NanoStation M5
  * 44.224.24.140 - Hamnet-Router bei DB0DUX (bzw. DL0DX), Mikrotik RB450 (siehe [HamnetDB](https://hamnetdb.net/?q=db0dux))

### Hamnet-User-Netz
* Adressbereich: 44.225.49.64/28
* DHCP-Bereich: 44.225.49.68 - 44.225.49.78
* Knoten:
  * 44.225.49.65 - Hamnet-Router bei DB0DUX (bzw. DL0DX), Mikrotik RB450, DHCP-Server
  * 44.225.49.66 - Internet-Router bei DL0DX, bintec R232bw

## Netzwerk-Topologie
Die aufgestellten Netzwerk-Switche sind über ein Switch-Interconnect-Netzwerk miteinander verbunden. Dabei handelt es sich um normales Ethernet mit VLAN-Tags. Die anderen Netze werden an den Switchen ohne VLAN-Tags bereitgestellt (siehe Beschriftung an den Switchen).
* VLAN 1: Clubstaions-Netzwerk
* VLAN 44: Hamnet-User-Netzwerk