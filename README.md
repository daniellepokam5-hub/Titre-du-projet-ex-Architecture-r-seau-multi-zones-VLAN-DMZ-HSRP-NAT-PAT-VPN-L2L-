# Architecture-reseau-multi-zones
Ce dépôt présente un **projet académique** réalisé dans le cadre de ma formation . Il s'agit de travaux pratiques d'architecture réseau dont l'objectif est de reproduire, sous **Cisco Packet Tracer**, une infrastructure d'entreprise multi-sites à partir d'un schéma fourni.

## 2. Schéma de l'architecture
- Image du topology Packet Tracer (/docs/topologie.png)
- Légende : zones (LAN, DMZ, ADMIN, WAN, backbone)

## 3. Compétences mises en œuvre
Liste courte et visible : VLAN, routage inter-VLAN (sous-interfaces), DHCP + relais,
HSRP, NAT/PAT, ACL, DNS/HTTP, VPN site-à-site, durcissement des équipements.

## 4. Matériel et plan d'adressage
- Équipements choisis (switchs, routeurs, module 4 ports Fast-Ethernet sur le routeur 3)
- Tableau des VLAN (ID, nom, réseau, passerelle)
- Tableau d'adressage (équipement, interface, IP, masque)

## 5. Réalisation, étape par étape
Une sous-section par bloc du TP, chacune avec : objectif, commandes clés, vérification.
  5.1 Câblage et VLAN
  5.2 Adressage et routage
  5.3 Sécurisation de base (enable secret, accès distant, bannière, no ip domain-lookup, service password-encryption)
  5.4 DHCP (serveur DMZ + relais sur le routeur 3)
  5.5 HSRP (redondance de passerelle, VIP)
  5.6 NAT et filtrage des IP privées côté WAN
  5.7 Hébergement Web (DHCP ADMIN, HTTP DMZ, DNS WAN, PAT 80/443)
  5.8 VPN L2L
  5.9 Maillage backbone / réseau routé (optionnel)

## 6. Tests et validation
- Tableau : test, commande, résultat attendu, résultat obtenu
- simulation
- <img width="1917" height="977" alt="image" src="https://github.com/user-attachments/assets/a4ebe2e9-6d2e-42b8-af3f-7545e6aeb243" />

- Captures : pings, `show standby brief`, `show ip nat translations`, site web vu de l'intérieur et de l'extérieur
- <img width="882" height="167" alt="image" src="https://github.com/user-attachments/assets/acc267d6-d9f1-4252-a80f-85ec90e24af3" />


## 7. Difficultés rencontrées et solutions
**HSRP : les deux routeurs restaient « Active »**
Cause : les interfaces n'étaient pas dans le même sous-réseau ou le groupe HSRP différait.
Solution : vérifier le numéro de groupe, l'IP virtuelle et la priorité, puis contrôler avec `show standby brief`. Ajout de `preempt` pour que le routeur prioritaire reprenne son rôle.

**Le relais DHCP ne distribuait pas d'adresses aux VLAN**
Cause : `ip helper-address` placé sur la mauvaise interface, ou absent d'une sous-interface.
Solution : le placer sur chaque sous-interface côté clients (routeur 3) en pointant vers l'IP du serveur DHCP de la DMZ, et vérifier que les pools correspondent bien aux VLAN 1 et 2.

**Routage inter-VLAN : pas de communication entre VLAN**
Cause : port du switch vers le routeur en mode access au lieu de trunk, ou encapsulation `dot1Q` oubliée.
Solution : passer le lien en trunk, vérifier l'ID de VLAN sur chaque sous-interface (`encapsulation dot1Q <id>`)
<img width="1702" height="656" alt="image" src="https://github.com/user-attachments/assets/93a6d3d4-9b06-4b89-ac74-69bc3956e06f" />


## 9. Contenu du dépôt
Arborescence : fichier .pkt, /docs, /configs

## 10. Lancer le projet
Lancer le projet

### Prérequis
- Cisco Packet Tracer (gratuit avec un compte Cisco Networking Academy)
- Un PC Windows, macOS ou Linux

### Étape 1 : créer un compte Cisco Networking Academy
1. Va sur le site de **Cisco Networking Academy** (netacad.com).
2. Clique sur **Sign up** et crée un compte gratuit avec ton e-mail.
3. Confirme ton adresse e-mail via le message reçu.

### Étape 2 : télécharger Packet Tracer
1. Connecte-toi sur netacad.com.
2. Va dans la section **Resources** puis **Download Packet Tracer**.
3. Choisis la version correspondant à ton système (Windows, macOS ou Linux) et télécharge-la.

> Si le téléchargement n'apparaît pas directement, inscris-toi au cours gratuit d'introduction à Packet Tracer : il donne accès au téléchargement.

### Étape 3 : installer
1. Ouvre le fichier téléchargé.
2. Accepte la licence et laisse les options par défaut.
3. Termine l'installation.

### Étape 4 : première ouverture
1. Lance Packet Tracer.
2. Connecte-toi avec ton compte Networking Academy.

### Étape 5 : ouvrir le projet
1. Clone ou télécharge ce dépôt (**Code → Download ZIP**) et décompresse-le.
2. Dans Packet Tracer : **File → Open**.
3. Sélectionne le fichier `.pkt` du dépôt.

### Étape 6 : tester
1. Passe en mode **Realtime** (bas de la fenêtre) et attends que les liaisons deviennent vertes.
2. Ouvre le terminal d'un PC (**Desktop → Command Prompt**) et lance des pings, par exemple vers `8.8.8.8`.
3. Compare avec les captures de la section Tests.
4. Pour consulter une configuration : clique sur un équipement, onglet **CLI**, puis `show running-config`.

