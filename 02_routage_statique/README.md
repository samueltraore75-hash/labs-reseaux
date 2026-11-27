# Lab de routage statique (Cisco Packet Tracer)

Lab simulé, réalisé dans un but d'apprentissage : 9 routeurs (Cisco 2811) et 7 réseaux locaux.

## Objectif
Faire communiquer les 7 réseaux locaux avec des routes statiques.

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
Les routes statiques visent les réseaux locaux. Les liaisons série non directement connectées n'ont pas de route : un ping vers elles peut échouer.

Exemple sur R3 :

    ip route 192.168.13.0 255.255.255.0 192.168.20.1
    ip route 192.168.14.0 255.255.255.0 192.168.21.2

Les configurations complètes sont dans le dossier `configs/`.

## Tests
Pings depuis un PC du réseau 192.168.12.0 :

| Destination | Résultat observé |
|---|---|
| 192.168.13.2 | 4/4 au second essai (3/4 au premier) |
| 192.168.14.2 | 4/4 |
| 192.168.25.2 | 3/4 (premier paquet perdu) |
| 192.168.26.2 | 4/4 |

## Problèmes rencontrés
- **R2 :** deux routes contenaient des fautes de frappe (`195.168...` et `192.128...`). Elles ont été supprimées.
- **R3 et R4 :** les deux extrémités d'une liaison avaient l'adresse `192.168.21.2`. R3 a reçu `192.168.21.1` et ses next-hops ont été mis à jour.
- Un ping réussi ne garantit pas que toute la configuration est correcte.

## Limites et améliorations
- Les routes sont maintenues manuellement, sans protocole de routage dynamique.
- Pistes : OSPF, accès SSH, ACL.
