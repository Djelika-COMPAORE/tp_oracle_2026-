# Base de données relationnelle Oracle 19c (`bddevoir`)

Ce projet présente la création, le peuplement et la vérification d'une base de données relationnelle sous **Oracle Database 19c** via l'invite de commandes (CMD) et **SQL*Plus**.

## Contexte & Objectif
Modélisation et implémentation d'un système de gestion de réception d'ordinateurs, d'agents et de suivi des défaillances matérielles.

## Structure de la base (`bddevoir`)
L'instance Oracle **`bddevoir`** (statut `OPEN`) comprend **9 tables relationnelles**, chacune peuplée avec **10 enregistrements** de test :

| Table | Nombre de lignes |
| :--- | :---: |
| `MARQUES_ORD` | 10 |
| `TYPES_ORD` | 10 |
| `TYPES_DEF` | 10 |
| `CLIENTS` | 10 |
| `AGENTS` | 10 |
| `ORDINATEURS` | 10 |
| `RECEPTION` | 10 |
| `DEFAILLANCES` | 10 |
| `QUALIFICATIONS` | 10 |

## Contenu du dépôt
* **Fichier de trace SQL*Plus (`.txt` / `.log`)** : historique complet des commandes exécutées et des résultats (`SPOOL`, `CONNECT / AS SYSDBA`, vérification de `v$instance` et décompte des lignes par table).

## Aperçu & Captures

##Demarage du service et connexion à la base de données 
![Schéma de la connexion ](captures/démarrage du service -connexion à la BD.png)

### Schéma de la base de données
![Schéma de la base](captures/schema-mcd.png)

### Résultats SQL*Plus (comptage des 9 tables)
![Résultats SQL*Plus](captures/resultats-sqlplus.png)

### Contenu des tables de référence
![Contenu des tables de référence](captures/contenu-tables-reference.png)

### Description des tables et aperçu
![Description des tables et aperçu](captures/desc-tables-apercu.png)

## Technologies utilisées
* **SGBD** : Oracle Database 19c Enterprise Edition
* **Outils** : CMD Windows, SQL*Plus

## Auteur
**COMPAORE Djelika** — Étudiante en Licence 3 (IT3) Informatique