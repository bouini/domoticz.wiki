# Comment installer Domoticz?
  
## Etape 1: Installer raspbian
1. Télécharger raspbian stretch lite: https://www.raspberrypi.org/downloads/raspbian/
2. Installer l’image sur microSD (16Go conseillé)
MacOs:
```
diskutil list  
diskutil unmountDisk /dev/disk2  
sudo dd bs=1m if=2018-11-13-raspbian-stretch-lite.img of=/dev/rdisk2  conv=sync
```

3. Préconfigurer le wifi: créer un fichier wpa_supplicant.conf sous la racine de la microSD
```
country=FR
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev 
update_config=1
network={
       ssid="SSID"
       psk="password"
       key_mgmt=WPA-PSK
    } 
```

4. Activer le SSH: créer un fichier vide ssh sous la racine de la microSD
  
La microSD est prête.
    
## Etape 2: Configurer le Raspberry
1. Démarrer le Raspberry sur la microSD  
Se connecter en SSH _(login: pi / password: raspberry)_

2. Faire la configuration initiale via l'utilitaire raspi-config  
```
sudo raspi-config
```
* Changer le mot de passe par défaut
* Changer la timezone
* Changer le memory split à 16Mo (utilisation sans écran)
* Changer le clavier (optionnel)

3. Mettre à jour Raspbian 
```
sudo apt-get update  
sudo apt-get upgrade  
```

4. Configurer une IP fixe pour le WIFI
Ajouter les lignes suivantes à la fin du fichier fichier /etc/dhcpcd.conf
```
# wlan0 static ip  
interface wlan0  
static ip_address=192.168.1.50/24  
static routers=192.168.1.1  
static domain_name_servers=192.168.1.1  
```
_note: les adresses IP 192.168.1.50 (celle du Raspberry) et 192.168.1.1 (celle du routeur) dépendent de la configuration du réseau_

5. Redémarrer
```
sudo reboot  
```
  
## Etape 3: Installer Domoticz
1. Se connecter au Raspberry en SSH  
Lancer la commande
```
sudo curl -L https://install.domoticz.com | sudo bash  
```

2. Se connecter à Domoticz via l’IP configurée précédemment:  
http://192.168.1.50:8080/

Et voilà!  
  
## Etape 4 _(optionnel)_
1. Installer la library WiringPi
```
sudo apt-get install wiringpi  
```

2. Pour configurer les GPIOs au démarrage  
Modifier le fichier `/etc/init.d/domoticz.sh` et ajouter à la fin la configuration souhaitée  
Exemple:
```
# Run export GPIO Raspberry
/usr/bin/gpio export  4 out
/usr/bin/gpio export  5 out
/usr/bin/gpio export  6 out
/usr/bin/gpio export 12 out
/usr/bin/gpio export 16 out
/usr/bin/gpio export 17 out
/usr/bin/gpio export 18 out
/usr/bin/gpio export 22 out
/usr/bin/gpio export 23 out
/usr/bin/gpio export 24 out
/usr/bin/gpio export 25 out
/usr/bin/gpio export 27 out
```
