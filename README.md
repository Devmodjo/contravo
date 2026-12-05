<div align="center">

# CONTRAVO

### Contract Management & Electronic Signature Platform

**Plateforme de gestion de contrats, de contractualisation et de signature électronique**

[![Status](https://img.shields.io/badge/status-in--development-orange)]()
[![Version](https://img.shields.io/badge/version-0.1.0-blue)]()
[![Backend](https://img.shields.io/badge/backend-Spring%20Boot-6DB33F?logo=springboot)]()
[![Frontend](https://img.shields.io/badge/frontend-Angular-DD0031?logo=angular)]()
[![Database](https://img.shields.io/badge/database-PostgreSQL-4169E1?logo=postgresql)]()
[![Architecture](https://img.shields.io/badge/architecture-Modular%20Monolith-purple)]()
[![License](https://img.shields.io/badge/license-TBD-lightgrey)]()

---

**Formaliser un accord. Le partager. Le faire signer. Le conserver.**

Initiated and developed by **MV-TECH**

</div>

---

# Table des matières

1. [Présentation](#1-présentation)
2. [Contexte et problématique](#2-contexte-et-problématique)
3. [Vision et objectifs](#3-vision-et-objectifs)
4. [Périmètre fonctionnel](#4-périmètre-fonctionnel)
5. [Acteurs et responsabilités](#5-acteurs-et-responsabilités)
6. [Exigences fonctionnelles](#6-exigences-fonctionnelles)
7. [Exigences non fonctionnelles](#7-exigences-non-fonctionnelles)
8. [Règles métier](#8-règles-métier)
9. [Cas d'utilisation](#9-cas-dutilisation)
10. [Processus de contractualisation](#10-processus-de-contractualisation)
11. [Diagrammes de séquence](#11-diagrammes-de-séquence)
12. [Modèle conceptuel et diagramme de classes](#12-modèle-conceptuel-et-diagramme-de-classes)
13. [Cycle de vie et états](#13-cycle-de-vie-et-états)
14. [Architecture logicielle](#14-architecture-logicielle)
15. [Organisation des packages backend](#15-organisation-des-packages-backend)
16. [Organisation du frontend](#16-organisation-du-frontend)
17. [Conception de la base de données](#17-conception-de-la-base-de-données)
18. [Gestion des documents et intégrité](#18-gestion-des-documents-et-intégrité)
19. [Invitations et partage sécurisé](#19-invitations-et-partage-sécurisé)
20. [Sécurité](#20-sécurité)
21. [Tests et assurance qualité](#21-tests-et-assurance-qualité)
22. [Installation et configuration](#22-installation-et-configuration)
23. [Structure du dépôt](#23-structure-du-dépôt)
24. [Gestion du projet avec GitHub](#24-gestion-du-projet-avec-github)
25. [Roadmap](#25-roadmap)
26. [Conventions de développement](#26-conventions-de-développement)
27. [Risques et limitations](#27-risques-et-limitations)
28. [Décisions de conception à confirmer](#28-décisions-de-conception)
29. [Contribution](#29-contribution)
30. [Licence](#30-licence)

---

# 1. Présentation

Contravo est une application SaaS de gestion et de contractualisation
électronique destinée aux professionnels, freelances, prestataires,
entreprises et petites organisations.

La plateforme centralise les différentes étapes du processus
contractuel : rédaction, structuration des clauses, configuration
des parties, génération documentaire, transmission à distance,
collecte des signatures, suivi, archivage et téléchargement.

Contravo vise à simplifier la formalisation des accords professionnels
en réduisant les échanges dispersés, les manipulations documentaires
et les difficultés liées à la signature à distance.

La plateforme permet également à une personne invitée de consulter
et de signer un contrat sans nécessairement posséder de compte.

## 1.1. Positionnement

Contravo se positionne comme un logiciel de contractualisation et
de gestion documentaire.

Il ne constitue pas un cabinet juridique et ne prétend pas remplacer
un conseil juridique qualifié.

L'assistance par intelligence artificielle est une fonctionnalité
complémentaire destinée à aider l'utilisateur à structurer et
améliorer ses contenus contractuels.

## 1.2. Proposition de valeur

> Formaliser un accord, le partager pour signature et conserver une
> version vérifiable depuis un même espace.

---

# 2. Contexte et problématique

La formalisation des accords professionnels repose encore fréquemment
sur des documents bureautiques, des échanges par email ou messagerie
et des signatures manuscrites suivies de scans.

Ces pratiques peuvent entraîner :

- Des délais de validation importants.
- Des versions concurrentes d'un même contrat.
- Des oublis de clauses ou d'informations importantes.
- Des difficultés de suivi des signataires.
- Une dispersion des documents.
- Une traçabilité insuffisante.
- Des manipulations répétitives.

## 2.1. Problématique générale

Comment concevoir et développer une application web sécurisée
permettant aux professionnels de formaliser leurs accords,
de faciliter la rédaction de contrats et de faire signer
les différentes parties à distance, tout en assurant
l'intégrité, la traçabilité et la conservation des documents ?

---

# 3. Vision et objectifs

## 3.1. Objectif général

Concevoir et réaliser une application web de gestion de contrats
permettant aux utilisateurs de créer des documents contractuels,
de structurer les clauses et conditions, de les soumettre à
plusieurs parties pour signature électronique et d'en conserver
une version finale téléchargeable accompagnée de preuves de validation.

## 3.2. Objectifs spécifiques

1. Créer et gérer des contrats en ligne.
2. Faciliter la rédaction grâce à une assistance IA facultative.
3. Définir les parties, obligations, montants, échéances et conditions.
4. Transmettre des invitations via des liens de signature sécurisés.
5. Permettre une signature électronique avec consentement explicite.
6. Tracer les événements importants du cycle de vie.
7. Vérifier l'intégrité des documents grâce à des empreintes cryptographiques.
8. Générer des PDF lisibles, imprimables et téléchargeables.
9. Suivre les états des signatures.
10. Centraliser et archiver les documents contractuels.

---

# 4. Périmètre fonctionnel

## 4.1. Fonctionnalités du MVP

| Domaine | Fonctionnalités |
|---|---|
| Identité | Inscription, authentification, déconnexion et profil |
| Contrats | Création, modification et suppression des brouillons |
| Rédaction | Rédaction libre et structuration du contenu |
| Assistance IA | Organisation, reformulation et proposition de structure |
| Parties | Gestion des parties contractantes et signataires |
| Configuration | Montants, devises, dates, clauses et conditions |
| Prévisualisation | Vérification avant transmission |
| Documents | Génération du PDF initial |
| Invitations | Partage par lien ou envoi par email |
| Consultation | Accès sécurisé sans création de compte |
| Consentement | Manifestation explicite du consentement |
| Signature | Signature électronique dessinée |
| Suivi | Consultation des états et refus |
| Finalisation | Génération du PDF final |
| Intégrité | Empreintes SHA-256 initiale et finale |
| Audit | Journal des événements |
| Archivage | Conservation et téléchargement |

## 4.2. Fonctionnalités hors MVP

- Signature qualifiée par certificat.
- Intégration à un prestataire de confiance certifié.
- Paiements et facturation.
- Application mobile native.
- Marketplace de modèles.
- Négociation avancée et gestion complète des avenants.
- API publique.
- Gestion avancée des équipes.
- OCR et import automatique de contrats papier.

## 4.3. Évolutions possibles

Les fonctionnalités hors MVP pourront être évaluées après
validation du parcours principal :

- Modèles spécialisés.
- Espaces d'équipe.
- Signature renforcée.
- Personnalisation de marque.
- API et intégrations tierces.
- Gestion avancée des avenants.
- Paiements.
- Abonnements.

---

# 5. Acteurs et responsabilités

| ID | Acteur | Responsabilités |
|---|---|---|
| A1 | Créateur / propriétaire | Rédiger, configurer, envoyer et suivre ses contrats |
| A2 | Signataire | Consulter, consentir, signer ou refuser |
| A3 | Administrateur | Superviser la plateforme et gérer les incidents |
| A4 | Service IA | Structurer et améliorer le contenu à la demande |
| A5 | Service de notification | Envoyer les invitations et notifications |

## 5.1. Principes concernant les rôles

Les rôles de créateur et de signataire sont des rôles métier.

Ils ne correspondent pas nécessairement à deux catégories
d'utilisateurs distinctes.

Une même personne peut créer des contrats et signer ceux
d'autres personnes, ou signer un contrat qu'elle a créé.

Le système doit donc distinguer les permissions et les contextes
d'action plutôt que d'imposer un rôle métier unique à chaque compte.

---

# 6. Exigences fonctionnelles

Les identifiants suivants sont conservés à partir du cahier des charges.

| ID | Fonctionnalité | Description |
|---|---|---|
| FR-01 | Inscription | Création d'un compte |
| FR-02 | Authentification | Connexion et déconnexion |
| FR-03 | Profil | Gestion des informations professionnelles |
| FR-04 | Création | Création d'un contrat en brouillon |
| FR-05 | Édition | Modification d'un brouillon |
| FR-06 | Assistance IA | Proposition de structure et de rédaction |
| FR-07 | Parties | Ajout des parties et désignation des signataires |
| FR-08 | Configuration | Montants, devises, dates, clauses et conditions |
| FR-09 | Prévisualisation | Vérification du document |
| FR-10 | PDF | Génération du document PDF |
| FR-11 | Envoi | Transmission aux signataires |
| FR-12 | Consultation | Consultation par un signataire autorisé |
| FR-13 | Consentement | Consentement explicite |
| FR-14 | Signature | Signature électronique |
| FR-15 | Suivi | Suivi du statut des signataires |
| FR-16 | Finalisation | Finalisation après signatures requises |
| FR-17 | Intégrité | Vérification des empreintes |
| FR-18 | Téléchargement | Téléchargement par les parties autorisées |
| FR-19 | Historique | Conservation des événements |
| FR-20 | Archivage | Consultation des contrats archivés |
| FR-21 | Refus | Refus de signature |
| FR-22 | Expiration | Expiration des contrats en attente selon les règles |
| FR-23 | Notifications | Notifications associées au processus |

Les exigences supplémentaires de partage par lien et par email
sont des précisions de conception de FR-11 et FR-12. Elles ne
remplacent pas les exigences initiales.

---

# 7. Exigences non fonctionnelles

| ID | Catégorie | Exigence |
|---|---|---|
| NFR-01 | Sécurité | Contrôle d'accès par permissions et contexte |
| NFR-02 | Confidentialité | Documents non exposés publiquement |
| NFR-03 | Intégrité | Détection des modifications |
| NFR-04 | Traçabilité | Événements importants protégés |
| NFR-05 | Performance | Traitements lourds séparés des requêtes synchrones |
| NFR-06 | Disponibilité | Gestion des interruptions et reprise |
| NFR-07 | Utilisabilité | Interface claire et responsive |
| NFR-08 | Maintenabilité | Organisation modulaire |
| NFR-09 | Évolutivité | Architecture permettant les évolutions |
| NFR-10 | Idempotence | Absence de duplication des opérations critiques |
| NFR-11 | Compatibilité | Documents PDF lisibles et imprimables |
| NFR-12 | Auditabilité | Conservation des éléments de preuve |

---

# 8. Règles métier

Les règles métier constituent les invariants du système.

| ID | Règle |
|---|---|
| BR-01 | Seul le propriétaire autorisé peut modifier un brouillon |
| BR-02 | Un contrat envoyé devient immuable |
| BR-03 | Une modification substantielle nécessite une nouvelle version |
| BR-04 | Une signature est associée à une version documentaire précise |
| BR-05 | Une signature exige un consentement explicite |
| BR-06 | Une double signature doit être empêchée |
| BR-07 | Un refus empêche la finalisation normale |
| BR-08 | Toutes les signatures obligatoires sont nécessaires |
| BR-09 | Une invitation expirée ne permet plus l'accès |
| BR-10 | Une invitation révoquée ne permet plus l'accès |
| BR-11 | Les événements importants doivent être horodatés |
| BR-12 | Un hash permet de vérifier l'intégrité, pas l'identité |
| BR-13 | Un document privé ne peut être téléchargé sans autorisation |
| BR-14 | Une opération répétée ne doit pas créer de doublon |

Les règles métier sont appliquées côté backend et ne doivent
jamais dépendre exclusivement de validations frontend.

---

# 9. Cas d'utilisation

## 9.1. Diagramme global des cas d'utilisation

Le diagramme ci-dessous représente les interactions entre
les acteurs externes et les fonctionnalités du système.

Mermaid ne propose pas de syntaxe native UML Use Case.
Le diagramme utilise donc un flowchart pour représenter
les acteurs, cas d'utilisation et relations.

```mermaid
flowchart LR

    Creator["Acteur A1<br/>Créateur / Propriétaire"]
    Signer["Acteur A2<br/>Signataire"]
    Admin["Acteur A3<br/>Administrateur"]
    AI["Acteur A4<br/>Service IA"]
    Email["Acteur A5<br/>Service Email"]

    subgraph CONTRAVO["SYSTÈME CONTRAVO"]

        subgraph IDENTITY["Gestion des identités"]
            UC01(["FR-01 Inscription"])
            UC02(["FR-02 Authentification"])
            UC03(["FR-03 Gestion du profil"])
        end

        subgraph CONTRACT["Gestion contractuelle"]
            UC04(["FR-04 Créer un contrat"])
            UC05(["FR-05 Modifier un brouillon"])
            UC06(["FR-06 Assistance IA"])
            UC07(["FR-07 Gérer les parties"])
            UC08(["FR-08 Configurer le contrat"])
            UC09(["FR-09 Prévisualiser"])
        end

        subgraph DOCUMENT["Gestion documentaire"]
            UC10(["FR-10 Générer le PDF"])
            UC11(["Gérer les versions"])
            UC12(["Calculer SHA-256"])
            UC13(["FR-18 Télécharger"])
        end

        subgraph INVITATION["Invitations"]
            UC14(["FR-11 Envoyer le contrat"])
            UC15(["Partager un lien"])
            UC16(["Envoyer par email"])
            UC17(["Valider une invitation"])
            UC18(["Gérer expiration et révocation"])
        end

        subgraph SIGNATURE["Signature"]
            UC19(["FR-12 Consulter"])
            UC20(["FR-13 Consentir"])
            UC21(["FR-14 Signer"])
            UC22(["FR-21 Refuser"])
        end

        subgraph TRACKING["Suivi et archivage"]
            UC23(["FR-15 Suivre les signatures"])
            UC24(["FR-16 Finaliser"])
            UC25(["FR-17 Vérifier intégrité"])
            UC26(["FR-19 Consulter historique"])
            UC27(["FR-20 Archiver"])
            UC28(["FR-22 Expiration du contrat"])
            UC29(["FR-23 Notifications"])
        end

        UC30(["Administrer la plateforme"])
    end

    Creator --> UC01
    Creator --> UC02
    Creator --> UC03
    Creator --> UC04
    Creator --> UC05
    Creator --> UC06
    Creator --> UC07
    Creator --> UC08
    Creator --> UC09
    Creator --> UC10
    Creator --> UC13
    Creator --> UC14
    Creator --> UC15
    Creator --> UC16
    Creator --> UC18
    Creator --> UC23
    Creator --> UC25
    Creator --> UC26
    Creator --> UC27

    Signer --> UC17
    Signer --> UC19
    Signer --> UC20
    Signer --> UC21
    Signer --> UC22
    Signer --> UC13

    Admin --> UC30

    AI --> UC06
    Email --> UC16
    Email --> UC29

    UC14 -. "inclut" .-> UC10
    UC14 -. "inclut" .-> UC12
    UC14 -. "inclut" .-> UC11
    UC21 -. "nécessite" .-> UC20
    UC24 -. "nécessite" .-> UC21
    UC24 -. "nécessite" .-> UC12
    UC27 -. "après" .-> UC24
