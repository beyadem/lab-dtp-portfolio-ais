# Lab AIS · Routage inter-VLAN et DHCP

> **Portfolio Administrateur d’infrastructures sécurisées (AIS)**
>
> Cisco Packet Tracer · Commutation 802.1Q, VTP, adressage automatique et sauvegarde TFTP

[**Télécharger la maquette Packet Tracer**](./LAB_InterVLAN_DHCP.pkt) · [Plan d’adressage](#plan-dadressage) · [Configurations](#configurations-ios) · [Recette](#recette-dans-packet-tracer)

Un établissement doit raccorder trois populations sur des VLAN distincts. R1 assure le routage inter-VLAN et fournit automatiquement aux postes une adresse, un masque, une passerelle et le DNS. Les switches conservent leurs adresses de gestion fixes. Un serveur TFTP simule la sauvegarde et la restauration des configurations.

## Topologie

```mermaid
flowchart TD
    TFTP["TFTP · 172.17.50.254"] ---|"Fa0/0 de R1"| R1["R1 · Routage et DHCP"]
    R1 ---|"Fa0/1 de R1 · 802.1Q"| S1["S1 · Serveur VTP"]
    S1 ---|"2 trunks"| S3["S3 · Client VTP"]
    S1 ---|"2 trunks"| S2["S2 · Client VTP"]
    S3 ---|"2 trunks"| S2
    S2 ---|"Fa0/11"| PC10["Établissement · VLAN 10"]
    S2 ---|"Fa0/18"| PC20["Étudiants · VLAN 20"]
    S2 ---|"Fa0/6"| PC30["Invités · VLAN 30"]
```

| Liaison | Ports | Mode |
| --- | --- | --- |
| S1 ↔ S3 | `Fa0/4 ↔ Fa0/4`, `Fa0/3 ↔ Fa0/3` | Trunks statiques |
| S1 ↔ S2 | `Fa0/2 ↔ Fa0/1`, `Fa0/1 ↔ Fa0/2` | Trunks statiques |
| S3 ↔ S2 | `Fa0/1 ↔ Fa0/3`, `Fa0/2 ↔ Fa0/4` | Trunks statiques |
| S1 ↔ R1 | `Fa0/5 ↔ Fa0/1` | Trunk 802.1Q |
| R1 ↔ TFTP | `Fa0/0 ↔ Fa0` | Liaison Ethernet routée |

Le VLAN natif **99** est configuré aux deux extrémités de chaque trunk. Les liens parallèles restent indépendants et PVST maintient certains ports en attente pour éviter les boucles. Le domaine VTP **`ciscool`** est commun aux trois switches.

## Plan d’adressage

| VLAN | Usage | Réseau | Passerelle | Attribution |
| ---: | --- | --- | --- | --- |
| 1 | VLAN par défaut | `172.17.1.0/24` | `172.17.1.1` | DHCP, aucun PC représenté |
| 10 | Établissement | `172.17.10.0/24` | `172.17.10.1` | DHCP · S2 `Fa0/11–17` |
| 20 | Étudiants | `172.17.20.0/24` | `172.17.20.1` | DHCP · S2 `Fa0/18–24` |
| 30 | Invités | `172.17.30.0/24` | `172.17.30.1` | DHCP · S2 `Fa0/6–10` |
| 99 | Gestion et VLAN natif | `172.17.99.0/24` | `172.17.99.1` | Fixe · S1 `.11`, S2 `.12`, S3 `.13` |
| — | TFTP | `172.17.50.0/24` | `172.17.50.1` | Fixe · serveur `172.17.50.254` |

Les pools DHCP excluent chacun leur passerelle et distribuent le DNS `8.8.8.8` et le domaine `afpa.fr`. Les clients obtiennent leurs paramètres auprès de R1 sur leurs VLAN respectifs. Le DNS externe est une valeur distribuée par DHCP. La maquette fonctionne sur un réseau de simulation local.

## Configurations IOS

Les configurations sont intégrées à la maquette. Les fichiers CLI permettent de consulter ou de reconstruire les réglages.

| Équipement | Fichier | Fonction |
| --- | --- | --- |
| R1 | [R1.txt](./configs/R1.txt) | Sous-interfaces 802.1Q, quatre pools DHCP, réseau TFTP |
| S1 | [S1.txt](./configs/S1.txt) | Serveur VTP, création des VLAN, trunk vers R1 |
| S2 | [S2.txt](./configs/S2.txt) | Client VTP, plages de ports des postes |
| S3 | [S3.txt](./configs/S3.txt) | Client VTP, liaisons redondantes |

Le routeur de cette maquette utilise `FastEthernet0/0` et `FastEthernet0/1`. Si tu reconstruis le lab avec le routeur des notes manuscrites, adapte les noms des interfaces dans la CLI. Les mots de passe console et VTY manuscrits sont laissés hors de la maquette. Le mot de passe VTP est celui de l’exercice.

## Recette dans Packet Tracer

Ouvre `LAB_InterVLAN_DHCP.pkt` avec **Cisco Packet Tracer 9.0.1** et attends la convergence de STP. Les réglages ont été contrôlés dans le fichier. Le tableau décrit les résultats attendus de cette nouvelle version en simulation.

| Étape | Action | Résultat attendu |
| --- | --- | --- |
| 1 · Trunks et STP | Sur S2, `show interfaces trunk` puis `show spanning-tree vlan 99` | Trunks 802.1Q avec VLAN natif 99. STP affiche les chemins actifs et les ports redondants en attente. |
| 2 · VLAN et VTP | Sur S1, S2 et S3, `show vtp status`. Sur S2, `show vlan brief`. | Domaine `ciscool`, un serveur, deux clients et les ports d’accès dans les bons VLAN. |
| 3 · Baux DHCP | Sur chaque PC, **Desktop → IP Configuration → DHCP**. Au besoin, cliquer sur **Static**, puis **DHCP**. Sur R1, `show ip dhcp binding`. | Un bail dans chaque réseau utilisateur, passerelle en `.1` et DNS `8.8.8.8`. |
| 4 · Routage inter-VLAN | Depuis le PC Établissement, faire un ping vers `172.17.10.1`, puis vers l’IP attribuée au PC Étudiants et au PC Invités. | La passerelle et les deux postes répondent. |
| 5 · Sauvegarde TFTP | Sur R1, `copy running-config tftp:`, serveur `172.17.50.254`, fichier `R1-intervlan-dhcp.cfg`. | IOS affiche `[OK]` et le fichier apparaît dans **Services → TFTP**. |

Pour exercer la restauration sur une **copie de la maquette**, lancer `copy tftp: running-config` sur R1. Indiquer `172.17.50.254` et le nom du fichier sauvegardé. IOS fusionne le fichier avec la configuration courante. Vérifier la configuration résultante avant de la sauvegarder.

Si un PC ne reçoit pas de bail, vérifier son port d’accès et son VLAN, puis le trunk, la sous-interface de R1 et le pool correspondant avec `show ip dhcp pool`.

## Lecture AIS · Du lab à la production

- Limiter chaque trunk aux VLAN nécessaires et contrôler l’accès au réseau de gestion.
- Filtrer les flux du VLAN Invités avec des ACL. Les VLAN séparent les domaines de broadcast.
- Remplacer le transfert TFTP par une sauvegarde authentifiée et chiffrée, selon les capacités des équipements.

Maquette adaptée de l’exercice **LAB Inter-VLANs VTP DHCP**.

**Réalisation du lab et documentation · Adem Beyyoudh**
