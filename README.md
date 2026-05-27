# Cisco-Packet-Tracer

# TP Synthèse Réseau — Infrastructure Cisco Multi-Services

Projet final réalisé sur Cisco Packet Tracer dans le cadre de la formation AIS27 (LiveCampus). Conception et configuration complète d'une infrastructure réseau d'entreprise intégrant routage dynamique, segmentation VLAN, redondance de passerelle et translation d'adresses.

---

## Objectif

Concevoir et déployer une infrastructure réseau d'entreprise complète avec :

- Segmentation par VLAN
- Routage inter-VLAN et routage dynamique OSPF
- Redondance de passerelle vers Internet
- Translation d'adresses (PAT) pour la sortie vers Internet
- Administration sécurisée à distance via SSH

---

## Architecture

```
                                        WAN (Internet simulé)
                                              |
                          +-------------------+-------------------+
                          |                                       |
                       R-Box  --- HSRP (Active) -------------- R-Backup
                          |       IP virtuelle 172.17.0.1        |
                          +--------------+------------------------+
                                         |
                                  SW4 (LAN 172.17.0.0/24)
                                         |
                                        R2
                                         |
                                        R1
                          +--------------+--------------+
                          |              |              |
                        SW-L3          SW2            SW3
                       (3560)        (2960)          (2960)
                  VLAN 10/20/30/77   PC7            PC8
                          |
              +-----------+-----------+
            SW1                     PC5, PC6
       (PC1, PC2, PC3, PC4)
```

---

## Équipements utilisés

| Équipement          | Modèle           | Rôle                                      |
|---------------------|------------------|-------------------------------------------|
| SW1, SW2, SW3, SW4  | Cisco 2950/2960  | Switches L2 d'accès                       |
| SW-L3               | Cisco 3560       | Switch L3 — routage inter-VLAN, SVI       |
| R1, R2              | Cisco            | Routeurs internes — OSPF                  |
| R-Box, R-Backup     | Cisco            | Routeurs de sortie — HSRP + PAT           |
| R-Internet          | Cisco            | Simulation du WAN / Internet              |
| 8 PC                | Génériques       | Postes utilisateurs répartis sur 3 VLAN   |

---

## Technologies et protocoles mis en œuvre

- VLAN (IEEE 802.1Q) pour la segmentation par service (Direction, Ventes, Marketing, Management)
- Trunk dot1q avec native VLAN dédié et filtrage du VLAN 1
- SVI (Switched Virtual Interface) sur switch L3 pour le routage inter-VLAN
- OSPF (Open Shortest Path First) — routage dynamique
- HSRP (Hot Standby Router Protocol) — redondance de passerelle avec preempt
- PAT (Port Address Translation) — translation surchargée vers Internet
- ACL (Access Control List) pour filtrer les VLAN autorisés à sortir
- SSH v2 pour l'administration sécurisée à distance

---

## Plan d'adressage

| Zone              | Réseau                    | Description                       |
|-------------------|---------------------------|-----------------------------------|
| VLAN 10           | 192.168.10.0/24           | Direction                         |
| VLAN 20           | 192.168.20.0/24           | Ventes                            |
| VLAN 30           | 192.168.30.0/24           | Marketing                         |
| VLAN 77           | 192.168.77.0/24           | Management (interdit Internet)    |
| VLAN 222          | Native                    | VLAN natif sur les trunks         |
| LAN derrière SW2  | 172.16.0.0/17             |                                   |
| LAN derrière SW3  | 172.16.128.0/17           |                                   |
| Liens routés      | 10.0.0.0/30, 10.0.0.4/30  |                                   |
| LAN HSRP          | 172.17.0.0/24             | IP virtuelle 172.17.0.1           |
| WAN               | 1.0.0.0/30, 2.0.0.0/30    |                                   |

---

## Compétences développées

**Conception**

- Lecture et interprétation d'une topologie réseau
- Définition d'un plan d'adressage IP cohérent
- Choix des protocoles adaptés au besoin (statique vs dynamique, HSRP vs VRRP, NAT vs PAT)

**Configuration**

- Configuration de switches L2 (VLAN, trunk, accès, SVI de management)
- Configuration d'un switch L3 (routage inter-VLAN, interface routée)
- Configuration OSPF mono-aire et multi-aire (déclaration réseaux, wildcard masks, router-id)
- Mise en place de la redondance HSRP avec priorité et preempt
- Configuration du PAT avec ACL de filtrage
- Sécurisation de l'accès distant via SSH (clé RSA, authentification locale)

**Troubleshooting**

- Diagnostic de connectivité de bout en bout (ping, traceroute)
- Analyse des tables de routage (`show ip route`, `show ip ospf neighbor`)
- Identification de routes manquantes (notamment routes retour)
- Vérification HSRP (`show standby brief`) et bascule de passerelle
- Analyse des translations NAT (`show ip nat translations`)
- Diagnostic de liens série (DCE/DTE, clock rate)

---

## Ce que je sais faire désormais

- Concevoir une infrastructure réseau multi-sites avec segmentation logique
- Déployer un routage dynamique OSPF et comprendre la propagation des routes
- Mettre en place une haute disponibilité sur la passerelle Internet (HSRP)
- Configurer la translation d'adresses pour permettre à un LAN privé d'accéder à Internet
- Sécuriser l'administration à distance d'équipements réseau
- Diagnostiquer et résoudre des problèmes de connectivité de manière méthodique, de la couche 1 à la couche 7
- Documenter une configuration réseau et l'exporter pour archivage ou livraison

---

## Contenu du dépôt

```
.
├── README.md
├── TP-S2-Synthese.pkt
├── configs/
│   ├── SW1-StartupConfig.txt
│   ├── SW2-StartupConfig.txt
│   ├── SW3-StartupConfig.txt
│   ├── SW4-StartupConfig.txt
│   ├── SW-L3-StartupConfig.txt
│   ├── R1-StartupConfig.txt
│   ├── R2-StartupConfig.txt
│   ├── R-Box-StartupConfig.txt
│   ├── R-Backup-StartupConfig.txt
│   └── R-Internet-StartupConfig.txt
└── topologie.png
```

---

## Rejouer le TP

1. Ouvrir le fichier `.pkt` avec Cisco Packet Tracer
2. Tester la connectivité depuis chaque PC :

```
ping 172.17.0.1     (passerelle HSRP)
ping 8.8.8.8        (Internet simulé, sauf depuis le VLAN 77)
```

3. Tester la bascule HSRP en éteignant R-Box — le trafic doit basculer sur R-Backup
4. Se connecter en SSH :

```
ssh -l tech 10.0.0.2       (R1)
ssh -l tech 192.168.10.1   (SW-L3)
```

---

## Formation

Projet réalisé dans le cadre du cursus AIS27 — LiveCampus, année 2026.