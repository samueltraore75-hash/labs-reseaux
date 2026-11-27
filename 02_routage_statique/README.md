# Lab de routage statique (Cisco Packet Tracer)

Lab simulé, réalisé dans un but d'apprentissage : **9 routeurs (Cisco 2811) et 18 réseaux** (7 réseaux locaux + 11 liaisons série), avec connectivité validée entre tous les réseaux locaux.

**Résultat :** connectivité aller-retour validée entre les 7 réseaux locaux via routage statique ; diagnostic et correction de 3 défauts de configuration (fautes de saisie dans des routes, adresse IP dupliquée sur une liaison).

## Objectif
Faire communiquer les 7 réseaux locaux avec des routes statiques, et apprendre à diagnostiquer un routage défaillant avec `show ip route` et `show ip interface brief`.

## Topologie
![Topologie](topologie.png)

## Plan d'adressage
Tous les masques sont en /24 (255.255.255.0).

### Réseaux locaux
| Réseau | Routeur | Interface | Passerelle |
|---|---|---|---|
| 192.168.10.0 | R0 | Fa0/0 | 192.168.10.1 |
| 192.168.11.0 | R1 | Fa0/0 | 192.168.11.1 |
| 192.168.12.0 | R3 | Fa0/0 | 192.168.12.1 |
| 192.168.13.0 | R2 | Fa0/0 | 192.168.13.1 |
| 192.168.14.0 | R5 | Fa0/0 | 192.168.14.1 |
| 192.168.25.0 | R7 | Fa0/0 | 192.168.25.1 |
| 192.168.26.0 | R8 | Fa0/0 | 192.168.26.1 |

### Liaisons série
| Réseau | Extrémité A | Extrémité B |
|---|---|---|
| 192.168.15.0 | R0 Se0/3/0 : .1 | R4 Se0/3/0 : .2 |
| 192.168.16.0 | R0 Se0/1/0 : .1 | R1 Se0/3/0 : .2 |
| 192.168.17.0 | R1 Se0/2/0 : .1 | R4 Se0/0/0 : .2 |
| 192.168.18.0 | R1 Se0/3/1 : .1 | R2 Se0/3/0 : .2 |
| 192.168.19.0 | R4 Se0/0/1 : .1 | R2 Se0/2/0 : .2 |
| 192.168.20.0 | R2 Se0/3/1 : .1 | R3 Se0/3/0 : .2 |
| 192.168.21.0 | R3 Se0/2/0 : .1 | R4 Se0/2/0 : .2 |
| 192.168.22.0 | R5 Se0/3/0 : .1 | R4 Se0/2/1 : .2 |
| 192.168.29.0 | R5 Se0/3/1 : .1 | R6 Se0/1/0 : .2 |
| 192.168.27.0 | R6 Se0/1/1 : .1 | R7 Se0/3/0 : .2 |
| 192.168.28.0 | R6 Se0/3/0 : .1 | R8 Se0/3/0 : .2 |

## Routage
Les routes statiques visent les réseaux locaux. Les liaisons série non directement connectées n'ont pas de route : c'est un choix délibéré — les machines finales n'ont pas besoin d'atteindre les interfaces intermédiaires pour communiquer entre elles. Seul un `traceroute` révèle ces réseaux, car le routeur intermédiaire ne peut pas renvoyer le message « time exceeded » vers la source.

Exemple sur R3 :

    ip route 192.168.13.0 255.255.255.0 192.168.20.1
    ip route 192.168.14.0 255.255.255.0 192.168.21.2

Les configurations complètes des 9 routeurs sont dans le dossier [`configs/`](configs/).

## Tests
Pings depuis un PC du réseau 192.168.12.0 :

| Destination | Résultat observé |
|---|---|
| 192.168.13.2 | 4/4 au second essai (3/4 au premier) |
| 192.168.14.2 | 4/4 |
| 192.168.25.2 | 3/4 (premier paquet perdu) |
| 192.168.26.2 | 4/4 |

Test croisé depuis le réseau 192.168.26.0 (extrémité opposée de la topologie) :

| Destination | Résultat observé |
|---|---|
| 192.168.10.2 | [4/4] |
| 192.168.14.2 | [4/4] |

**Note sur les pings 3/4 :** la perte du premier paquet est due à la résolution ARP (ou à la découverte de voisin) qui s'effectue lors du premier envoi vers une destination inconnue. Les essais suivants partent avec la table ARP déjà remplie, d'où le 4/4 au second essai.

## Problèmes rencontrés et résolus
- **R2 :** deux routes contenaient des fautes de frappe (`195.168...` et `192.128...`). Détectées en comparant `show ip route` au plan d'adressage, puis supprimées et ressaisies.
- **R3 et R4 :** les deux extrémités d'une liaison avaient la même adresse (`192.168.21.2`). Détecté via `show ip interface brief` ; R3 a reçu `192.168.21.1` et ses next-hops ont été mis à jour.
- **Leçon retenue :** un ping réussi ne garantit pas que toute la configuration est correcte — il faut vérifier chaque routeur contre le plan d'adressage.

## Compétences démontrées
- Conception d'un plan d'adressage IPv4 cohérent (/24) pour 18 réseaux.
- Configuration de routage statique sur 9 routeurs Cisco (IOS).
- Diagnostic réseau : lecture de `show ip route` et `show ip interface brief`, détection d'une route manquante ou erronée, d'un doublon d'adresse IP.
- Validation de connectivité aller-retour par tests croisés (ping, traceroute).
- Documentation technique : plan d'adressage, tests, incidents et résolutions.

## Limites et améliorations
- Les routes sont maintenues manuellement : chaque nouveau réseau impose une modification sur plusieurs routeurs, et une panne de lien n'est pas contournée.
- Pistes prévues : routage dynamique **OSPF** (basculement automatique en cas de panne), accès **SSH** sécurisé aux routeurs, **ACL** de filtrage.

## Structure du dépôt
```
labs-reseaux/
├── README.md          # ce document
├── topologie.png      # schéma de la topologie
├── jour_2.pkt    # fichier Packet Tracer
└── configs/           # running-config des 9 routeurs (R0 à R8)
```
