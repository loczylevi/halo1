# halo1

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

# Privileged EXEC módba lépés
enable

# Globális konfigurációs módba lépés
configure terminal

# Az eszköz nevének beállítása
hostname SW1

# Enable jelszó beállítása (kevésbé biztonságos)
enable password cisco

# Titkosított enable jelszó beállítása
enable secret ErősJelszó123

# Konzolvonal konfigurálása
line console 0

# Konzolos belépéshez szükséges jelszó
password console123

# Jelszó bekérése belépéskor
login

# Kilépés a konzolvonal konfigurációjából
exit

# Bejelentkezéskor megjelenő figyelmeztető üzenet
banner motd #Illetéktelen hozzáférés tilos!#

# A sima jelszavak titkosítása a konfigurációban
service password-encryption


# ==========================================
# 2. SWITCH FELÜGYELETI IP-CÍMÉNEK BEÁLLÍTÁSA
# ==========================================

# VLAN 1 virtuális interfészének kiválasztása
interface vlan 1

# Switch felügyeleti IP-címének beállítása
ip address 192.168.1.2 255.255.255.0

# Interfész bekapcsolása
no shutdown

# Kilépés az interfész konfigurációjából
exit

# Alapértelmezett átjáró beállítása
ip default-gateway 192.168.1.1


# ==========================================
# 3. SSH TÁVOLI ELÉRÉS KONFIGURÁLÁSA
# ==========================================

# Domain név beállítása
ip domain-name than.local

# Helyi felhasználó létrehozása
username admin secret Jelszo123

# RSA kulcs generálása az SSH titkosításhoz
crypto key generate rsa

# A kérdésnél megadható kulcsméret
1024

# SSH 2-es verzió használata
ip ssh version 2

# Virtuális terminálvonalak konfigurálása
line vty 0 4

# Helyi felhasználónév és jelszó használata
login local

# Csak SSH kapcsolat engedélyezése
transport input ssh

# Kilépés a konfigurációs módból
end


# ==========================================
# 4. KONFIGURÁCIÓ ELLENŐRZÉSE ÉS MENTÉSE
# ==========================================

# Aktuális futó konfiguráció megtekintése
show running-config

# Az aktuális konfiguráció mentése
copy running-config startup-config

# Alternatív mentési parancs
write


# ==========================================
# 5. ROUTER INTERFÉSZ KONFIGURÁCIÓJA
# ==========================================

# Globális konfigurációs mód
configure terminal

# GigabitEthernet 0/0 interfész kiválasztása
interface gigabitEthernet 0/0

# Router interfész IP-címének beállítása
ip address 192.168.1.1 255.255.255.0

# Interfész bekapcsolása
no shutdown

# Kilépés az interfész konfigurációjából
exit

# Kilépés a konfigurációs módból
end


# ==========================================
# 6. HASZNOS ELLENŐRZŐ PARANCSOK
# ==========================================

# Interfészek IP-címeinek és állapotának megtekintése
show ip interface brief

# Aktuális konfiguráció megtekintése
show running-config

# Mentett konfiguráció megtekintése
show startup-config

# SSH állapotának ellenőrzése
show ip ssh

# Aktív felhasználók megtekintése
show users


# ==========================================
# 7. PING TESZTELÉS
# ==========================================

# Kapcsolat tesztelése egy másik eszközzel
ping 192.168.1.1

# Switch elérése
ping 192.168.1.2

# PC elérése
ping 192.168.1.10
