# 🔐 Lab VPN Site-to-Site avec MikroTik sous EVE-NG

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![MikroTik](https://img.shields.io/badge/MikroTik-CHR%20v8-red)](https://mikrotik.com)
[![EVE-NG](https://img.shields.io/badge/Platform-EVE--NG-orange)](https://www.eve-ng.net/)
[![IPsec](https://img.shields.io/badge/VPN-IPsec-green)](https://en.wikipedia.org/wiki/IPsec)

> **Laboratoire d'interconnexion sécurisée de deux réseaux distants via VPN IPsec**  
> Ce projet implémente une architecture réseau professionnelle simulant l'interconnexion de deux sites géographiquement séparés, avec segmentation VLAN, routage inter-VLAN, DHCP et tunnel VPN chiffré.

---

## 📋 Table des matières

- [Vue d'ensemble](#-vue-densemble)
- [Architecture réseau](#-architecture-réseau)
- [Prérequis](#-prérequis)
- [Fonctionnalités](#-fonctionnalités)
- [Structure du projet](#-structure-du-projet)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Tests et validation](#-tests-et-validation)
- [Captures réseau](#-captures-réseau)
- [Résultats](#-résultats)
- [Dépannage](#-dépannage)
- [Documentation](#-documentation)
- [Auteur](#-auteur)
- [Licence](#-licence)

---

## 🎯 Vue d'ensemble

Ce projet démontre la mise en place d'une **infrastructure réseau d'entreprise** complète dans un environnement virtualisé EVE-NG, avec :

- ✅ **2 sites distants** interconnectés via VPN IPsec
- ✅ **6 VLANs** (3 par site) pour la segmentation métier
- ✅ **Routage inter-VLAN** et **inter-site** transparent
- ✅ **DHCP automatisé** sur tous les segments
- ✅ **Chiffrement AES-256** du trafic inter-sites
- ✅ **Architecture Cisco + MikroTik** hybride

### 🎓 Objectifs pédagogiques

- Maîtriser la configuration des routeurs **MikroTik RouterOS**
- Comprendre la mise en œuvre de **VPN IPsec site-to-site**
- Configurer des **VLANs sur switches Cisco**
- Implémenter le **routage inter-VLAN** et le **DHCP centralisé**
- Analyser le trafic réseau avec **Wireshark**
- Simuler une infrastructure réaliste sous **EVE-NG**

---

## 🏗️ Architecture réseau

![Topologie réseau](1%20-%20Docs/Topologie.png)

### Site A (Réseau A)
| Composant | Détails |
|-----------|---------|
| **Routeur** | MikroTik CHR v8 (Mikrotik1) |
| **IP WAN** | 192.168.200.20/24 |
| **Switch** | Cisco (Switch-A) |
| **VLANs** | VLAN 10 (NetAdmin): 10.10.10.0/24<br>VLAN 20 (SysAdmin): 10.10.20.0/24<br>VLAN 30 (NetDev): 10.10.30.0/24 |
| **Passerelles** | 10.10.10.254, 10.10.20.254, 10.10.30.254 |

### Site B (Réseau B)
| Composant | Détails |
|-----------|---------|
| **Routeur** | MikroTik CHR v8 (Mikrotik2) |
| **IP WAN** | 192.168.200.30/24 |
| **Switch** | Cisco (Switch-B) |
| **VLANs** | VLAN 40 (Testeurs): 10.10.40.0/24<br>VLAN 50 (Managers): 10.10.50.0/24<br>VLAN 60 (Contributors): 10.10.60.0/24 |
| **Passerelles** | 10.10.40.254, 10.10.50.254, 10.10.60.254 |

### Interconnexion VPN
- **Type** : IPsec site-to-site (IKEv2)
- **Chiffrement** : AES-256-CBC
- **Authentification** : SHA-256
- **PFS** : Diffie-Hellman Group 14 (modp2048)
- **Protocole** : ESP (Encapsulating Security Payload)

---

## 🛠️ Prérequis

### Logiciels requis
- **EVE-NG** (Community ou Professional Edition)
- **MikroTik CHR v8** (image QEMU)
- **Cisco IOSv/IOSvL2** ou équivalent pour les switches
- **VPCS** (Virtual PC Simulator) pour les postes clients
- **Wireshark** (optionnel, pour l'analyse de trafic)

### Connaissances recommandées
- Réseaux IP (subnetting, routage)
- VLANs et trunking 802.1Q
- Commandes CLI Cisco IOS
- Commandes MikroTik RouterOS
- VPN IPsec (concepts de base)

### Ressources matérielles (VM EVE-NG)
- **CPU** : 4 vCPU minimum
- **RAM** : 8 GB minimum (16 GB recommandé)
- **Stockage** : 50 GB disponible

---

## ⚡ Fonctionnalités

### Sécurité
- 🔒 Tunnel VPN IPsec chiffré (AES-256)
- 🛡️ Règles de pare-feu MikroTik
- 🔑 Authentification par clé pré-partagée (PSK)
- 🚫 Isolation des VLANs par défaut

### Services réseau
- 📡 Serveur DHCP multi-pool (6 pools au total)
- 🌐 DNS forwarding (Google DNS: 8.8.8.8)
- 🔄 Routage statique inter-sites
- 🏷️ VLAN tagging (802.1Q)

### Qualité & Performance
- ⚙️ MTU optimisé (1400 bytes) pour éviter la fragmentation
- 📊 Synchronisation NTP
- 📝 Logs IPsec détaillés
- 🎯 Routes statiques optimisées

---

## 📂 Structure du projet

```
VPN_MIKROTIK/
├── README.md                          # Ce fichier
├── LICENSE                            # Licence MIT
├── .gitignore                         # Fichiers à ignorer
├── 1 - Docs/
│   ├── Doc_Technique.pdf              # Documentation technique complète
│   ├── Guide_de_configuration.pdf     # Guide pas-à-pas avec commandes
│   ├── Ordre_de_configuration.png     # Schéma de l'ordre de config
│   └── Topologie.png                  # Schéma de l'architecture réseau
├── 2 - Configs/
│   ├── Router-A.cfg                   # Configuration complète Mikrotik1 (Site A)
│   ├── Router-B.cfg                   # Configuration complète Mikrotik2 (Site B)
│   ├── Switch-A.cfg                   # Configuration Switch Cisco Site A
│   └── Switch-B.cfg                   # Configuration Switch Cisco Site B
└── 3 - Results/
    ├── Lab_MiKroTikik_VPN.zip         # Fichier du laboratoire complet sous EVE-NG
    ├── PC1_DORA_Process_Succes.png    # Test DHCP PC1 réussi
    ├── Ping_PCs_Succes.png            # Test ping entre PCs
    ├── Router-A_DHCP_Entries.png      # Leases DHCP RouterA
    ├── Router-A_filters.png           # Règles firewall RouterA
    ├── Router-B_ARP_List.png          # Table ARP RouterB
    ├── Router-B_Filters.png           # Règles firewall RouterB
    ├── Router-B_Routes.png            # Table de routage RouterB
    └── Wireshark_capture.png          # Capture IPsec Wireshark
```

---

## 🚀 Installation

### 1. Cloner le dépôt

```bash
git clone https://github.com/Nelson2410/MikroTik_VPN_Site_To_Site.git
cd MikroTik_VPN_Site_To_Site
```

### 2. Importer le lab dans EVE-NG

**Option A : Importer le lab complet (recommandé)**
```bash
# Uploader Lab_MikroTik_VPN.zip sur EVE-NG via l'interface web
# Laboratoire > Import > Sélectionner le fichier ZIP
```

**Option B : Créer manuellement**
1. Créer un nouveau lab dans EVE-NG
2. Ajouter 2 routeurs MikroTik CHR
3. Ajouter 2 switches Cisco
4. Ajouter 6 VPCS (PC1 à PC6)
5. Connecter selon la topologie (voir `images/topologie.png`)

### 3. Démarrer les équipements

```bash
# Dans l'interface EVE-NG
1. Clic droit sur chaque nœud → Start
2. Attendre le démarrage complet (2-3 minutes)
```

---

## ⚙️ Configuration

### Ordre de configuration recommandé

![Ordre de configuration](1%20-%20Docs/Ordre_de_configuration.png)

### 🔧 Configuration rapide (méthode copy-paste)

#### **Étape 1 : Routeur Site A (Mikrotik1)**

```bash
# Se connecter via console (Telnet/SSH)
# Username: admin / Password: (vide par défaut)

# Copier-coller le contenu de 2 - Configs/Router-A.cfg
```

#### **Étape 2 : Switch Site A (Switch-A)**

```bash
# Se connecter via console
# Copier-coller le contenu de 2 - Configs/Switch-A.cfg
```

#### **Étape 3 : Routeur Site B (Mikrotik2)**

```bash
# Copier-coller le contenu de 2 - Configs/Router-B.cfg
```

#### **Étape 4 : Switch Site B (Switch-B)**

```bash
# Copier-coller le contenu de 2 - Configs/Switch-B.cfg
```

#### **Étape 5 : Postes clients (VPCS)**

Sur chaque PC :
```bash
# PC1 à PC6
ip dhcp
save
```

---

## ✅ Tests et validation

### 1️⃣ Test DHCP (Site A)

**Sur PC1 (VLAN 10)** :
```bash
VPCS> ip dhcp
DORA IP 10.10.10.200/24 GW 10.10.10.254

VPCS> show ip
# Devrait afficher : 10.10.10.x/24
```

![Test DHCP PC1](3%20-%20Results/PC1_DORA_Process_Succes.png)

### 2️⃣ Test connectivité intra-site

**PC1 → PC2 (Site A)** :
```bash
VPCS> ping 10.10.20.200
84 bytes from 10.10.20.200 icmp_seq=1 ttl=62 time=51.232 ms
```

![Ping intra-site](3%20-%20Results/Ping_PCs_Succes.png)

### 3️⃣ Test connectivité inter-site (VPN)

**PC1 (VLAN 10, Site A) → PC4 (VLAN 40, Site B)** :
```bash
VPCS> ping 10.10.40.200
84 bytes from 10.10.40.200 icmp_seq=1 ttl=61 time=73.225 ms
# ✅ Fonctionne = VPN opérationnel
```

### 4️⃣ Vérification du tunnel IPsec

**Sur Mikrotik1 ou Mikrotik2** :
```routeros
/ip ipsec installed-sa print
# Statut attendu : "established"

/ip ipsec policy print
# Devrait afficher 9 politiques actives
```

### 5️⃣ Vérification des routes

**Sur Mikrotik1** :
```routeros
/ip route print
# Devrait montrer les routes vers 10.10.40.0/24, 50.0/24, 60.0/24
```

![Table de routage RouterB](3%20-%20Results/Router-B_Routes.png)

### 6️⃣ Vérification des tables ARP

**Sur Mikrotik2** :
```routeros
/ip arp print
# Devrait afficher les MAC des PCs des VLANs locaux
```

![Table ARP RouterB](3%20-%20Results/Router-B_ARP_List.png)

---

## 🔍 Captures réseau

### Analyse du trafic IPsec avec Wireshark

Le trafic entre les deux sites est **chiffré en ESP (Encapsulating Security Payload)** :

![Capture Wireshark IPsec](3%20-%20Results/Wireshark_capture.png)

**Points clés observés** :
- ✅ Protocole **ISAKMP** (UDP 500) pour la négociation IKEv2
- ✅ Protocole **NAT-T** (UDP 4500) pour le transport IPsec
- ✅ **ESP** (IP Protocol 50) encapsulant le trafic ICMP
- ✅ Absence de paquets ICMP en clair = **chiffrement confirmé**

### Commandes de capture

**Sur EVE-NG (interface WAN)** :
```bash
# Capturer sur l'interface WAN de Mikrotik1
tcpdump -i eth1 -w /tmp/vpn-traffic.pcap
```

**Sur MikroTik** :
```routeros
/tool sniffer quick interface=WAN ip-protocol=esp
```

---

## 📊 Résultats

### ✅ Validation complète

| Test | Statut | Détails |
|------|--------|---------|
| **DHCP Site A** | ✅ | 3 pools actifs, 3 leases distribués |
| **DHCP Site B** | ✅ | 3 pools actifs, 3 leases distribués |
| **Ping intra-VLAN** | ✅ | PC1 ↔ PC2, PC4 ↔ PC5 |
| **Ping inter-VLAN (même site)** | ✅ | VLAN 10 ↔ VLAN 20 ↔ VLAN 30 |
| **Tunnel IPsec** | ✅ | State: established, 9 SA actives |
| **Ping inter-site (via VPN)** | ✅ | PC1 ↔ PC4 (tous VLANs) |
| **Chiffrement** | ✅ | ESP visible dans Wireshark |
| **Routage** | ✅ | 6 routes statiques fonctionnelles |
| **Firewall** | ✅ | 8 règles actives par routeur |
| **NAT Bypass** | ✅ | Trafic VPN exempté du masquerade |

### 📈 Performances

- **Latence inter-site** : ~70-80 ms (acceptable en lab)
- **Bande passante** : Non limitée (lab virtuel)
- **Temps d'établissement IPsec** : ~2-3 secondes
- **Reconnexion automatique** : ✅ Après redémarrage

---

## 🐛 Dépannage

### Problème : Le tunnel IPsec ne s'établit pas

**Symptômes** :
```routeros
/ip ipsec installed-sa print
# Vide ou état "connecting"
```

**Solutions** :
1. Vérifier le secret PSK identique sur les deux routeurs
```routeros
/ip ipsec identity print
# Le secret doit être : VPN-MikroTik@2026!
```

2. Vérifier les logs IPsec
```routeros
/log print where topics~"ipsec"
```

3. Vérifier la connectivité WAN
```routeros
/ping 192.168.200.30 src-address=192.168.200.20
```

### Problème : Pas de connectivité inter-sites

**Symptômes** : Le tunnel est établi mais `ping 10.10.40.x` échoue

**Solutions** :
1. Vérifier les routes statiques
```routeros
/ip route print
# Doit contenir : 10.10.40.0/24 gateway 192.168.200.30
```

2. Vérifier les règles firewall
```routeros
/ip firewall filter print where chain=forward
# Les règles d'accept pour 10.10.40/50/60.0/24 doivent être présentes
```

3. Vérifier le NAT Bypass
```routeros
/ip firewall nat print
# Les règles "Bypass NAT" doivent être AVANT le masquerade
```

### Problème : Les PCs n'obtiennent pas d'IP DHCP

**Solutions** :
1. Vérifier que les serveurs DHCP sont actifs
```routeros
/ip dhcp-server print
# disabled=no pour tous
```

2. Vérifier les pools
```routeros
/ip pool print
```

3. Vérifier le trunk sur le switch Cisco
```cisco
show interfaces trunk
# Gi0/0 doit être en mode trunk avec VLANs autorisés
```

### Problème : Commande `switchport trunk encapsulation dot1q` refusée

**Sur certains switches Cisco (2960)** :
```
% Invalid input detected
```

**Solution** : Supprimer cette ligne, dot1q est le seul mode supporté
```cisco
interface GigabitEthernet0/0
 switchport mode trunk  # Pas besoin de la commande encapsulation
 switchport trunk allowed vlan 10,20,30
```

---

## 📚 Documentation

### Documents inclus
- 📘 **1 - Docs/Doc_Technique.pdf** : Architecture et principes théoriques
- 📗 **1 - Docs/Guide_de_configuration.pdf** : Guide pas-à-pas avec toutes les commandes
- 🖼️ **1 - Docs/Topologie.png** : Schéma réseau complet
- 📋 **1 - Docs/Ordre_de_configuration.png** : Séquence de configuration recommandée

### Ressources externes
- [MikroTik Wiki - IPsec](https://wiki.mikrotik.com/wiki/Manual:IP/IPsec)
- [MikroTik Documentation officielle](https://help.mikrotik.com/docs/)
- [Cisco VLAN Configuration Guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/12-2_55_se/configuration/guide/scg_2960/swvlan.html)
- [EVE-NG Documentation](https://www.eve-ng.net/index.php/documentation/)

### Commandes de référence rapide

**MikroTik** :
```routeros
/system reset-configuration  # Réinitialiser
/export file=backup         # Sauvegarder la config
/ip ipsec policy print      # Vérifier les politiques IPsec
/tool traceroute 10.10.40.1 # Tracer une route
```

**Cisco** :
```cisco
write memory           # Sauvegarder
show vlan brief        # Voir les VLANs
show interfaces trunk  # Voir les trunks
show mac address-table # Voir les MACs apprises
```

---

## 👤 Auteur

**Nelson Bandos**  
📧 Email : [nelson.bandos@proton.me](mailto:nelson.bandos@proton.me)  
🔗 GitHub : [@Nelson2410](https://github.com/Nelson2410)  
📅 Date : Janvier 2026  
📍 Localisation : Abidjan, Côte d'Ivoire

### À propos
Passionné de réseaux et de cybersécurité, ce projet fait partie de mon parcours d'apprentissage des technologies d'infrastructure réseau et de sécurisation des communications inter-sites.

---

## 📝 Licence

Ce projet est sous licence **MIT** - voir le fichier [LICENSE](LICENSE) pour plus de détails.

---

## 🙏 Remerciements

- **MikroTik** pour RouterOS et la documentation
- **Cisco** pour les switches et IOS
- **EVE-NG** pour la plateforme de virtualisation réseau
- La communauté réseau pour le partage de connaissances

---

## 🔄 Améliorations futures

- [ ] Ajouter la haute disponibilité (VRRP/HSRP)
- [ ] Implémenter le routage dynamique (OSPF/BGP)
- [ ] Ajouter un firewall centralisé (pfSense/FortiGate)
- [ ] Configurer QoS pour la VoIP
- [ ] Mettre en place un monitoring (Zabbix/PRTG)
- [ ] Ajouter un serveur DNS/DHCP centralisé (Windows Server)

---

## 📞 Support

Pour toute question ou problème :
1. Ouvrir une [issue GitHub](https://github.com/Nelson2410/MikroTik_VPN_Site_To_Site/issues)
2. Consulter la [documentation](#-documentation)
3. Me contacter par [email](mailto:nelson.bandos@proton.me)

---

<div align="center">

**⭐ Si ce projet vous a été utile, n'hésitez pas à lui donner une étoile ! ⭐**

Nelson Bandos | Janvier 2026

</div>