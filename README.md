# halo1
```bash
enable                                      # Privileged EXEC módba lépés
configure terminal                          # Globális konfigurációs módba lépés

hostname SW1                                # Az eszköz nevének beállítása SW1-re
enable password cisco                       # Enable jelszó beállítása (kevésbé biztonságos)
enable secret ErősJelszó123                 # Titkosított enable jelszó beállítása

line console 0                              # Konzolvonal konfigurációjának megnyitása
password console123                         # Konzolos belépéshez szükséges jelszó beállítása
login                                       # Jelszó bekérése konzolos belépéskor
exit                                        # Kilépés a konzolvonal konfigurációjából

banner motd #Illetéktelen hozzáférés tilos!# # Bejelentkezéskor megjelenő figyelmeztető üzenet
service password-encryption                 # A sima jelszavak titkosítása a konfigurációban


interface vlan 1                            # VLAN 1 virtuális interfészének kiválasztása
ip address 192.168.1.2 255.255.255.0        # Switch felügyeleti IP-címének és maszkjának beállítása
no shutdown                                 # Az interfész bekapcsolása
exit                                        # Kilépés az interfész konfigurációjából

ip default-gateway 192.168.1.1              # A switch alapértelmezett átjárójának beállítása


ip domain-name than.local                   # Domain név beállítása az SSH-hoz
username admin secret Jelszo123             # Helyi felhasználó és titkosított jelszó létrehozása
crypto key generate rsa                     # RSA kulcs generálása az SSH titkosításhoz
1024                                        # Az RSA kulcs méretének megadása, amikor a rendszer rákérdez
ip ssh version 2                            # SSH 2-es verzió használatának beállítása

line vty 0 4                                # Virtuális terminálvonalak konfigurációjának megnyitása
login local                                 # Helyi felhasználónév és jelszó használata bejelentkezéshez
transport input ssh                         # Csak SSH kapcsolatok engedélyezése
end                                         # Kilépés közvetlenül Privileged EXEC módba


show running-config                         # Az aktuálisan futó konfiguráció megtekintése
copy running-config startup-config          # Az aktuális konfiguráció mentése indítási konfigurációként
write                                       # Alternatív rövid parancs a konfiguráció mentésére


configure terminal                          # Globális konfigurációs módba lépés

interface gigabitEthernet 0/0               # A GigabitEthernet 0/0 router interfész kiválasztása
ip address 192.168.1.1 255.255.255.0        # Az interfész IP-címének és alhálózati maszkjának beállítása
no shutdown                                 # A router interfészének bekapcsolása
exit                                        # Kilépés az interfész konfigurációjából

end                                         # Kilépés Privileged EXEC módba


show ip interface brief                     # Interfészek IP-címeinek és állapotának megtekintése
show running-config                         # Az aktuális futó konfiguráció megtekintése
show startup-config                         # A mentett indítási konfiguráció megtekintése
show ip ssh                                 # Az SSH beállításainak és állapotának megtekintése
show users                                  # Az aktív felhasználói kapcsolatok megtekintése


ping 192.168.1.1                            # Kapcsolat tesztelése a routerrel
ping 192.168.1.2                            # Kapcsolat tesztelése a switch-csel
ping 192.168.1.10                           # Kapcsolat tesztelése a PC-vel
```
```bash

enable
configure terminal
hostname SW1
enable password cisco
enable secret ErősJelszó123
line console 0
password console123
login
ex
banner motd #Illetéktelen hozzáférés tilos!#
service password-encryption
show running-config
copy running-config startup-config
write


configure terminal
interface vlan 1
ip address 192.168.1.2 255.255.255.0
no shutdown
ex
ip default-gateway 192.168.1.1

configure terminal
interface gigabitEthernet 0/0
ip address 192.168.1.1 255.255.255.0

ssh
hostname SW1
ip domain-name than.local
username admin secret Jelszo123
crypto key generate rsa
1024
ip ssh version 2
line vty 0 4
login local
transport input ssh




```




# ==========================================
# 1. SWITCH ALAPKONFIGURÁCIÓ
# ==========================================

Privileged EXEC módba lépés
```bash
enable
```
 Globális konfigurációs módba lépés
```bash
configure terminal
```
 Az eszköz nevének beállítása
```bash
hostname SW1
```
Enable jelszó beállítása (kevésbé biztonságos)
```bash
enable password cisco
```
 Titkosított enable jelszó beállítása
```bash
enable secret ErősJelszó123
```
 Konzolvonal konfigurálása
```bash
line console 0
```
 Konzolos belépéshez szükséges jelszó
```bash
password console123
```
 Jelszó bekérése belépéskor
```bash
login
```
 Kilépés a konzolvonal konfigurációjából
```bash
exit
```
 Bejelentkezéskor megjelenő figyelmeztető üzenet
```bash
banner motd #Illetéktelen hozzáférés tilos!#
```
 A sima jelszavak titkosítása a konfigurációban
```bash
service password-encryption
```

# ==========================================
# 2. SWITCH FELÜGYELETI IP-CÍMÉNEK BEÁLLÍTÁSA
# ==========================================

 VLAN 1 virtuális interfészének kiválasztása
```bash
interface vlan 1
```
 Switch felügyeleti IP-címének beállítása
```bash
ip address 192.168.1.2 255.255.255.0
```
 Interfész bekapcsolása
```bash
no shutdown
```
 Kilépés az interfész konfigurációjából
```bash
exit
```
 Alapértelmezett átjáró beállítása
```bash
ip default-gateway 192.168.1.1

```
# ==========================================
# 3. SSH TÁVOLI ELÉRÉS KONFIGURÁLÁSA
# ==========================================

Domain név beállítása
```bash
ip domain-name than.local
```
 Helyi felhasználó létrehozása
```bash
username admin secret Jelszo123
```
 RSA kulcs generálása az SSH titkosításhoz
```bash
crypto key generate rsa
```
 A kérdésnél megadható kulcsméret
```bash
1024
```
 SSH 2-es verzió használata
```bash
ip ssh version 2
```
 Virtuális terminálvonalak konfigurálása
```bash
line vty 0 4
```
 Helyi felhasználónév és jelszó használata
```bash
login local
```
 Csak SSH kapcsolat engedélyezése
```bash
transport input ssh
```
Kilépés a konfigurációs módból
```bash
end
```

# ==========================================
# 4. KONFIGURÁCIÓ ELLENŐRZÉSE ÉS MENTÉSE
# ==========================================

 Aktuális futó konfiguráció megtekintése
```bash
show running-config
```
 Az aktuális konfiguráció mentése
```bash
copy running-config startup-config
```
 Alternatív mentési parancs
```bash
write
```

# ==========================================
# 5. ROUTER INTERFÉSZ KONFIGURÁCIÓJA
# ==========================================

 Globális konfigurációs mód
```bash
configure terminal
```
 GigabitEthernet 0/0 interfész kiválasztása
```bash
interface gigabitEthernet 0/0
```
Router interfész IP-címének beállítása
```bash
ip address 192.168.1.1 255.255.255.0
```
 Interfész bekapcsolása
```bash
no shutdown
```
 Kilépés az interfész konfigurációjából
```bash
exit
```
 Kilépés a konfigurációs módból
```bash
end
```

# ==========================================
# 6. HASZNOS ELLENŐRZŐ PARANCSOK
# ==========================================

 Interfészek IP-címeinek és állapotának megtekintése
```bash
show ip interface brief
```
 Aktuális konfiguráció megtekintése
```bash
show running-config
```
 Mentett konfiguráció megtekintése
```bash
show startup-config
```
 SSH állapotának ellenőrzése
```bash
show ip ssh
```
 Aktív felhasználók megtekintése
```bash
show users
```

# ==========================================
# 7. PING TESZTELÉS
# ==========================================

 Kapcsolat tesztelése egy másik eszközzel
```bash
ping 192.168.1.1
```
 Switch elérése
```bash
ping 192.168.1.2
```

 PC elérése
```bash
ping 192.168.1.10
```
