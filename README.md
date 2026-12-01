# Lab AIS · Trunks DTP et routage inter-VLAN

> **Portfolio Administrateur d’infrastructures sécurisées (AIS)**
>
> Maquette Cisco Packet Tracer · Commutation, segmentation et diagnostic réseau

[**Ouvrir la maquette `LAB_DTP.pkt`**](./LAB_DTP.pkt) · [Plan d’adressage](#plan-dadressage) · [Recette technique](#recette-technique)

Trois switches relient des postes d’établissement, des étudiants et des invités. Chaque population dispose de son propre VLAN. Le réseau de gestion des switches utilise le VLAN 99 et un serveur TFTP de sauvegarde est raccordé à une interface dédiée du routeur.

Le lab couvre la négociation des trunks avec **DTP**, la distribution des VLAN avec **VTP**, la gestion des liens redondants avec **STP** et le routage **802.1Q** entre les sous-réseaux. La recette permet de valider chaque mécanisme indépendamment.

## Topologie

```mermaid
flowchart TD
    R1["R1 · Routage inter-VLAN"] ---|"Fa0/0 · Réseau TFTP"| TFTP["Serveur TFTP"]
    R1 ---|"Fa0/1 · Trunk 802.1Q statique"| SW1["SW1 · Serveur VTP"]
    SW1 ---|"2 liens DTP"| SW3["SW3 · Client VTP"]
    SW1 ---|"2 liens DTP"| SW2["SW2 · Client VTP"]
    SW3 ---|"2 liens DTP"| SW2
    SW2 ---|"Fa0/11"| PC10["Établissement · VLAN 10"]
    SW2 ---|"Fa0/18"| PC20["Étudiants · VLAN 20"]
    SW2 ---|"Fa0/6"| PC30["Invités · VLAN 30"]
```

| Liaison | Ports | Mode |
| --- | --- | --- |
| SW1 ↔ SW3 | `Fa0/4 ↔ Fa0/4`, `Fa0/3 ↔ Fa0/3` | `desirable ↔ auto` |
| SW1 ↔ SW2 | `Fa0/2 ↔ Fa0/1`, `Fa0/1 ↔ Fa0/2` | `desirable ↔ auto` |
| SW3 ↔ SW2 | `Fa0/1 ↔ Fa0/3`, `Fa0/2 ↔ Fa0/4` | `desirable ↔ auto` |
| SW1 ↔ R1 | `Fa0/5 ↔ Fa0/1` | Trunk statique 802.1Q |
| R1 ↔ TFTP | `Fa0/0 ↔ Fa0` | Liaison Ethernet routée |

Les liens parallèles restent indépendants. PVST peut mettre certains ports en attente pour éviter les boucles de niveau 2.

## Plan d’adressage

| VLAN | Usage | Sous-réseau | Passerelle | Adresses fixes |
| ---: | --- | --- | --- | --- |
| 10 | Établissement | `172.17.10.0/24` | `172.17.10.1` | PC `172.17.10.21` |
| 20 | Étudiants | `172.17.20.0/24` | `172.17.20.1` | PC `172.17.20.22` |
| 30 | Invités | `172.17.30.0/24` | `172.17.30.1` | PC `172.17.30.23` |
| 99 | Gestion | `172.17.99.0/24` | `172.17.99.1` | SW1 `.11`, SW2 `.12`, SW3 `.13` |
| — | TFTP | `172.17.50.0/24` | `172.17.50.1` | Serveur `172.17.50.254` |

## Configuration de référence

Les configurations sont intégrées à la maquette. Les extraits montrent comment chaque fonction est mise en œuvre.

**DTP et VTP.** SW1 porte le domaine VTP `LAB-DTP` en mode serveur. SW2 et SW3 sont clients. Sur le lien SW1 `Fa0/2` vers SW2 `Fa0/1`, SW1 initie la négociation DTP avec `switchport mode dynamic desirable` et SW2 l’accepte avec `switchport mode dynamic auto`.

**Trunk vers le routeur.** Sur SW1 `Fa0/5`, le trunk est forcé et la négociation désactivée.

```cisco
interface FastEthernet0/5
 switchport mode trunk
 switchport nonegotiate
```

**Routage inter-VLAN.** R1 utilise une sous-interface par VLAN. Pour les étudiants, la sous-interface `Fa0/1.20` reçoit le tag 20 et porte l’adresse de passerelle.

```cisco
interface FastEthernet0/1.20
 encapsulation dot1Q 20
 ip address 172.17.20.1 255.255.255.0
```

## Recette technique

Ouvrir `LAB_DTP.pkt` dans **Cisco Packet Tracer 9.0.1** et attendre la convergence de STP. Le contenu de la maquette a été vérifié. Les résultats ci-dessous sont les **résultats attendus** du test dans Packet Tracer.

| Contrôle | Commande ou action | Résultat attendu |
| --- | --- | --- |
| Vérifier VTP | `show vtp status` sur les trois switches | Domaine `LAB-DTP`, un serveur et deux clients |
| Contrôler les VLAN | `show vlan brief` sur SW2 | VLAN 10, 20, 30 et 99, avec `Fa0/11`, `Fa0/18` et `Fa0/6` dans les VLAN d’accès prévus |
| Vérifier DTP | `show interfaces fa0/1 switchport` sur SW2 | Mode administratif `dynamic auto`, mode opérationnel `trunk` |
| Vérifier STP | `show spanning-tree vlan 10` | Chemin actif et ports redondants en attente selon la topologie calculée |
| Tester le routage | Depuis le PC Établissement, `ping 172.17.10.1` puis `ping 172.17.20.22` | Passerelle et poste d’un autre VLAN joignables |
| Tester TFTP | Depuis R1, `copy running-config tftp:` vers `172.17.50.254`, nom `R1-lab.cfg` | Fichier visible dans **Services → TFTP** du serveur |

Si un test échoue, vérifier dans cet ordre le port d’accès, la présence du VLAN sur les trunks, l’état STP, la sous-interface du routeur et la passerelle du poste. Pour le serveur, contrôler ensuite le service TFTP.

## Lecture AIS · Du lab à la production

| Point de vigilance | Mesure de durcissement |
| --- | --- |
| Négociation sur les liaisons | Forcer le mode access sur les ports utilisateurs. Sur les trunks nécessaires, configurer le mode et la liste des VLAN autorisés explicitement. |
| Accès du VLAN Invités | Appliquer une ACL conforme à la politique réseau. La segmentation VLAN sépare les domaines de broadcast. Le filtrage des échanges routés nécessite une règle dédiée. |
| Gestion des équipements | Limiter l’accès au VLAN 99 et privilégier SSH pour l’administration. |
| Sauvegarde des configurations | Réserver TFTP au lab. En production, utiliser un transfert authentifié et chiffré, par exemple SCP lorsque les équipements le permettent. |

Documentation constructeur · [Cisco Catalyst 2960 — Configuration des trunks VLAN](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/15-2_2_e/configuration/guide/b_1522e_2960_2960c_2960s_2960sf_2960p_cg/m_1522e_vlan_trunk_2960s_cg.html)
