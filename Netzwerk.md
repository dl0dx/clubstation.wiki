Dieser Artikel beschreibt die derzeit bei DL0DX genutzten IPv4-Netze, die darin enthaltenen Knoten und die Netzwerk-Topologie.

## IPv4-Adressbereiche

### Clubstations-Netz
* Adressbereich: 192.168.22.0/24
* DHCP-Bereich: 192.168.22.201 - 192.168.22.249
* Knoten:
  * 192.168.22.1 - Clubstations-Router bei DL0DX, bintec R232bw, __DHCP-Server__
  * 192.168.22.5 - schaltbare Steckdosenleiste, Koukaam Netio 230b
  * 192.168.22.11 - Proxmox (Virtualisierungsserver)
  * 192.168.22.81 - Switch 1 (innen), Longshine LCS-GS9428
  * 192.168.22.82 - Switch 2 (außen), Longshine LCS-GS9428
  * 192.168.22.83 - Switch 3 (_inaktiv_), Longshine LCS-GS9428
  * 192.168.22.110 - WebRX, VM, Ubuntu Server 20.04 (_inaktiv_)
  * 192.168.22.111 - RTL-TCP (außen), Raspberry Pi 3, Ubuntu Server 20.04 (_inaktiv_)
  * 192.168.22.229 - OpenWebRX (außen), Raspberry Pi 4
  * 192.168.22.250 - Anwesenheits-Sensor, VM, Ubuntu Server 20.04
  * 192.168.22.251 - AccessPoint für WLAN "DL0DX"
  * DHCP - Hamnet-Telefon, Linksys SPA941
  * DHCP - Festnetz-Telefon, Siemens optiPoint 150 S
  * DHCP - LoraWAN-Empfänger (außen), Lorix One
  * DHCP - Freifunk-Router (außen), TP-Link TL-WA801ND
  * DHCP - diverse PCs und WLAN-Geräte

### Hamnet-Backbone-Netz DB0DUX <-> DB0DSP
* Adressbereich: 44.148.24.136/29  (255.255.255.248)
* Broadcast: 44.148.24.143
* HostMin:   44.148.24.137
* HostMax:   44.148.24.142
* Hosts: 6  
* Knoten:
  * 44.148.24.137 - Hamnet-Router bei DB0DSP, Mikrotik RB1200 (siehe [HamnetDB](https://hamnetdb.net/?q=db0dsp))
  * 44.148.24.138 - Antenne bei DB0DSP zu DB0DUX, Ubiquiti PowerBeam M5 400-ISO (Station)
  * 44.148.24.139 - Antenne bei DB0DUX zu DB0DSP, Ubiquiti PowerBeam M5 400-ISO (AccessPoint)
  * 44.148.24.140 - Hamnet-Router bei DB0DUX (bzw. DL0DX), Mikrotik RB450 (siehe [HamnetDB](https://hamnetdb.net/?q=db0dux))
  * 44.148.24.141 - _free_
  * 44.148.24.142 - _free_

### Hamnet-Backbone-Netz DB0DUX <-> DB0UKD
* Adressbereich: 44.148.24.208/29 (255.255.255.248)
* Broadcast: 44.148.24.215
* HostMin:   44.148.24.209
* HostMax:   44.148.24.214
* Anzahl der Hosts: 6
* Knoten:
  * 44.148.24.209 - Hamnet-Router bei DB0DUX (bzw. DL0DX), Mikrotik RB450 (siehe [HamnetDB](https://hamnetdb.net/?q=db0dux))
  * 44.148.24.210 - Antenne bei DB0DUX zu DB0UKD, Ubiquiti airFiber 60 LR (Station)
  * 44.148.24.211 - _frei_
  * 44.148.24.212 - _frei_ 
  * 44.148.24.213 - Antenne bei DB0UKD zu DB0DUX, Ubiquiti airFiber 60 LR (AccessPoint)
  * 44.148.24.214 - Hamnet-Router bei DB0UKD, Mikrotik CRS125-24G-1S-RM (siehe [HamnetDB](https://hamnetdb.net/?q=db0ukd))

### Hamnet-Service-Netz
* Adressbereich: 44.149.49.64/28 (255.255.255.240)
* Broadcast: 44.149.49.79
* HostMin:   44.149.49.65
* HostMax:   44.149.49.78
* Anzahl Service-IP Adressen: 14
* Knoten:
  * 44.149.49.65 - Hamnet-Router bei DB0DUX (bzw. DL0DX), Mikrotik RB450, DHCP-Server
  * 44.149.49.66 - Clubstations-Router bei DL0DX, bintec R232bw
  * 44.149.49.67 - User-Einstieg Süd-Ost bei DB0DUX, Ubiquiti NanoStation M5
  * 44.149.49.68 - User-Einstieg Süd-West bei DB0DUX, Ubiquiti NanoStation M5
  * 44.149.49.69 - User-Einstieg Nord-Ost bei DB0DUX, Ubiquiti NanoStation M5
  * 44.149.49.70 - User-Einstieg Nord-West bei DB0DUX, Ubiquiti NanoStation M5
  * 44.149.49.71 - WebRX (VM) (_inaktiv_)
  * 44.149.49.72 - NixOS
  * 44.149.49.73 - R01-Portal
  * 44.149.49.74 - _frei_
  * 44.149.49.75 - _frei_
  * 44.149.49.76 - _frei_
  * 44.149.49.77 - _frei_
  * 44.149.49.78 - _frei_
  * 44.149.49.79 - Broadcast

### Hamnet-User-Netz (Reserviert)
* Adressbereich: 44.149.49.80/28 (255.255.255.240)
* Broadcast: 44.149.49.95
* HostMin:   44.149.49.81
* HostMax:   44.149.49.94
* Anzahl der Hosts: 14
* DHCP-Bereich: 44.149.49.82 - 44.149.49.94
* Knoten:
  * 44.149.49.80 - Netzwerk Adresse
  * 44.149.49.81 - Hamnet-Router bei DB0DUX (bzw. DL0DX), Mikrotik RB450, DHCP-Server
  * 44.149.49.82 - DHCP - diverse Benutzer über den User-Einstieg
  * 44.149.49.83 - DHCP - diverse Benutzer über den User-Einstieg
  * 44.149.49.84 - DHCP - diverse Benutzer über den User-Einstieg
  * 44.149.49.85 - DHCP - diverse Benutzer über den User-Einstieg
  * 44.149.49.86 - DHCP - diverse Benutzer über den User-Einstieg
  * 44.149.49.87 - DHCP - diverse Benutzer über den User-Einstieg
  * 44.149.49.88 - DHCP - diverse Benutzer über den User-Einstieg
  * 44.149.49.89 - DHCP - diverse Benutzer über den User-Einstieg
  * 44.149.49.90 - DHCP - diverse Benutzer über den User-Einstieg
  * 44.149.49.91 - DHCP - diverse Benutzer über den User-Einstieg
  * 44.149.49.92 - DHCP - diverse Benutzer über den User-Einstieg
  * 44.149.49.93 - DHCP - diverse Benutzer über den User-Einstieg
  * 44.149.49.94 - DHCP - diverse Benutzer über den User-Einstieg
  * 44.149.49.95 - Broadcast

### Schul-Netz
* Adressbereich: _unbekannt_

Bis vor vielen Jahren konnte die Clubstation über das Schulnetz ins Internet gelangen. Seit einer Umstellung des Schulnetzes ist dies aber nicht mehr möglich. Das Netzwerkkabel, welches die Clubstation mit dem Schulnetz verbindet, ist in einem Switch der Schule in einem Raum unterhalb der Clubstation eingesteckt. Auch, wenn das Schulnetz derzeit für die Clubstation nutzlos ist, bleibt das Kabel in der Clubstation eingesteckt, damit das Kabel nicht von der Schule entfernt wird, weil es inaktiv scheint. Eventuell gibt es irgendwann einmal wieder einen nützlichen Sinn.

## Netzwerk-Topologie
Die aufgestellten Netzwerk-Switche sind über ein Switch-Interlink-Netzwerk miteinander verbunden. Dabei handelt es sich um normales Ethernet mit VLAN-Tags. Die anderen Netze werden an den Switchen ohne VLAN-Tags bereitgestellt.
* VLAN 1: Clubstations-Netzwerk
* VLAN 44: Hamnet-User-Netzwerk
* VLAN 45: Hamnet-Backbone-Netzwerk, Link zu DB0DSP
* VLAN 46: Hamnet-Backbone-Netzwerk, Link zu DB0UKD

### Switches
Die Ports der Switches bei DL0DX sind nach VLANs gruppiert. Der Grund dafür ist, dass zwischen dem Innenbereich der Clubstation und dem Außenbereich nur ein Netzwerkkabel mit Blitzschutz verläuft. Damit trotzdem an allen Switches alle Netzwerke erreichbar sind, verwenden die Switches untereinander (Switch-Interlink) die oben aufgeführten VLANS. Die Ports aller Switches sind folgendermaßen aufgeteilt und beschriftet.
<pre>
 ┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
 ┃    |                                  CLUBSTATIONS-NETZ                                  |    ┃
 ┃    ┌──────┬──────┬──────┬──────┐┌──────┬──────┬──────┬──────┐┌──────┬──────┬──────┬──────┐    ┃
 ┃    │   1  │   2  │   3  │   4  ││   5  │   6  │   7  │   8  ││   9  │  10  │  11  │  12  │    ┃
 ┃    ├──────┼──────┼──────┼──────┤├──────┼──────┼──────┼──────┤├──────┼──────┼──────┼──────┤    ┃
 ┃    │  13  │  14  │  15  │  16  ││  17  │  18  │  19  │  20  ││   A  │   B  │   C  │   D  │    ┃
 ┃    └──────┴──────┴──────┴──────┘└──────┴──────┴──────┴──────┘└──────┴──────┴──────┴──────┘    ┃
 ┃    |        HAMNET-USER        ||    DB0DSP   |    DB0UKD   ||     SWITCH-INTERLINK      |    ┃
 ┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
</pre>

## Router
### Clubstations-Router, bintec R232bw
* en1-0	- 44.149.49.66 (hamnet user)
* en1-1 -
* en1-2 -
* en1-3	- 192.168.22.1 (clubstation)
* en5-0 - DHCP (schule)

### Hamnet-Router, Mikrotik RB450
* eth1 - 44.148.24.140 (hamnet backbone db0dux/db0dsp)
* eth2 - 44.148.24.209 (hamnet backbone db0dux/db0ukd)
* eth3 -
* eth4 - 44.149.49.65 (hamnet user)
* eth5 -

## Hamnet
Bei DL0DX gibt es die automatisch arbeitende Station DB0DUX. DB0DUX ist über Funk (jeweils ein Ubiquiti PowerBeam M5 400 ISO) an DB0DSP und damit ans Hamnet angebunden. DB0DUX stellt über vier Sektor-Antennen (jeweils Ubiquiti NanoStation M5) einen Benutzer-Einstieg auf 5 GHz bereit (siehe [HamnetDB](https://hamnetdb.net/?q=db0dux)). Ebenfalls als Benutzer ist DL0DX über den Clubstations-Router per Ethernet-Kabel an DB0DUX und damit ans Hamnet angebunden.

<pre>
 ┏━━━━━━━━┓ ╭┐   HF   ┌╮ ┏━━━━━━━━┓     LAN      ┏━━━━━━━┓
 ┃ DB0DSP ┠─┤│┄┄┄┄┄┄┄┄│├─┨ DB0DUX ┠──┬────────┬──┨ DL0DX ┃
 ┗━━━━━━━━┛ ╰┘        └╯ ┗┯━━━━━━━┛  │        │  ┗━━━━━━━┛
 ┏━━━━━━━━┓ ╭┐   HF   ┌╮  │       ╭╮ │ ╭╮  ╭╮ │ ╭╮
 ┃ DB0UKD ┠─┤│┄┄┄┄┄┄┄┄│├──┘       │├─┴─┤│  │├─┴─┤│
 ┗━━━━━━━━┛ ╰┘        └╯          ╰╯   ╰╯  ╰╯   ╰╯
                                  HF-User-Einstiege
</pre>

## Internet
Die Internet-Versorgung der Clubstation geschieht über eine Kette von VPN-Tunneln. Ein Router an einem Vodafone-Kabel-Anschluss (600/40) baut einen PPTP-VPN zu DB0GW an der Universität Duisburg auf, womit der Router ins Hamnet gelangt. Durch diesen Tunnel und einige Hamnet-HF-Knoten baut derselbe Router einen IPSec-Tunnel zum Clubstations-Router bei DL0DX auf. Dieser Clubstations-Router leitet alle Pakete ans Internet durch den IPSec-Tunnel an den Router am Vodafone-Anschluss, wo die Pakete per NAT maskiert werden und ins Internet gelangen.

<pre>
 ─┬── Internet-Traffic
 ┏│━┓
 ┃└╖┃ VPN-Router im Internet (verpackt Internet in IPSec-Tunnel)
 ┗━║┛
   ║ Internet (PPTP-VPN) [~14 Hops / 31 ms]
  ┏║━┓
  ┃╙┐┃ DB0GW Duisburg
  ┗━╎┛
    ╎ Funkstrecke (Hamnet) [5,6 GHz / 10 MHz / 19,4 km / 2 ms]
   ┏╎━┓
   ┃└┐┃ DB0HSN Krefeld
   ┗━╎┛
     ╎ Funkstrecke (Hamnet) [5,8 GHz / 10 MHz / 17,7 km / 6 ms]
    ┏╎━┓
    ┃└┐┃ DB0DSP Düsseldorf
    ┗━╎┛
      ╎ Funkstrecke (Hamnet) [ISM 5,5 GHz / 40 MHz / 2,1 km / 3 ms]
     ┏╎━┓
     ┃└┐┃ DB0DUX Düsseldorf (holt Internet aus IPSec-Tunnel)
     ┗━│┛
       └── Internet-Traffic für DL0DX
</pre>