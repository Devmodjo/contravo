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


## 1. Présentation du projet

Contravo est une application web SaaS destinée aux professionnels, freelances, prestataires, entreprises et petites organisations. Elle centralise le processus de contractualisation : rédaction, structuration des clauses, configuration des parties, génération du document, transmission à distance, collecte des signatures, suivi, archivage et téléchargement.

La plateforme doit permettre de formaliser un accord professionnel et de le faire signer à distance, y compris lorsque les signataires ne possèdent pas de compte Contravo.

### 1.1. Vision

Faire de Contravo un outil simple et fiable permettant à deux ou plusieurs parties de transformer un accord professionnel en document formalisé, signé à distance et conservé avec un historique de preuve.

### 1.2. Problématique

Les processus classiques de contractualisation reposent souvent sur des documents bureautiques, des échanges de fichiers, l'impression, la signature manuscrite, la numérisation et le renvoi des documents.

Ces pratiques peuvent entraîner :
- Des échanges dispersés et difficiles à suivre.
- Des oublis dans la rédaction des informations contractuelles.
- Des retards dans la collecte des signatures.
- Des conflits entre plusieurs versions d'un document.
- Une traçabilité insuffisante des actions réalisées.
- Une conservation des contrats répartie sur plusieurs supports.

### 1.3. Objectif général

Concevoir et développer une application web permettant de créer des contrats, de structurer leurs clauses et conditions, de les soumettre à plusieurs parties pour signature électronique et d'en conserver une version finale téléchargeable accompagnée de preuves de validation.

---

## 2. Périmètre fonctionnel

### 2.1. Fonctionnalités du MVP

| Domaine | Fonctionnalités |
|---|---|
| Identité | Inscription, authentification, déconnexion et gestion minimale du profil |
| Contrats | Création, modification, suppression et sauvegarde des brouillons |
| Rédaction | Texte libre et structuration des informations contractuelles |
| Assistance IA | Organisation, reformulation et proposition de structure à partir des informations fournies |
| Parties | Ajout de plusieurs parties et désignation des signataires |
| Configuration | Montant, devise, dates, clauses et conditions |
| Prévisualisation | Vérification du document avant transmission |
| Documents | Génération du PDF initial et du PDF final |
| Invitations | Transmission par lien sécurisé ou par email |
| Signature | Consultation, consentement explicite et signature dessinée |
| Suivi | État des signatures, refus et expirations |
| Intégrité | Empreintes SHA-256 des documents initial et final |
| Historique | Journal des événements importants |
| Archivage | Conservation et téléchargement des contrats par les utilisateurs autorisés |

### 2.2. Hors périmètre du MVP

- Signature qualifiée par certificat et intégration à un prestataire de confiance certifié.
- Paiements intégrés, facturation et comptabilité.
- Application mobile native.
- Marketplace de modèles de contrats.
- Workflow avancé de négociation et gestion avancée des avenants.
- API publique pour intégrations tierces.
- Gestion avancée des équipes et permissions personnalisables.
- OCR et import automatique de contrats papier.

### 2.3. Principe de livraison

Le parcours complet de contractualisation doit fonctionner sans assistance IA. L'IA constitue une amélioration facultative du processus de rédaction, et non une dépendance du noyau fonctionnel.

---

## 3. Acteurs du système

| Identifiant | Acteur | Responsabilités |
|---|---|---|
| A1 | Créateur / propriétaire du contrat | Rédige, configure, envoie, suit et gère ses contrats |
| A2 | Signataire | Consulte le document, consent et signe ou refuse |
| A3 | Administrateur plateforme | Supervise les utilisateurs, paramètres et incidents |
| A4 | Service d'assistance IA | Aide à structurer ou améliorer le contenu à la demande |
| A5 | Service de notification | Transmet les invitations, confirmations, alertes et rappels par email |

**Règle importante :** créateur et signataire sont des rôles métier, pas nécessairement deux catégories d'utilisateurs exclusives. Une même personne peut créer certains contrats et signer ceux d'autres personnes.

---

## 4. Diagramme des cas d'utilisation

Le diagramme ci-dessous représente les interactions fonctionnelles entre les acteurs et Contravo. Il utilise une représentation UML par diagramme Mermaid `flowchart`, car Mermaid ne propose pas de diagramme de cas d'utilisation UML natif.

```mermaid
flowchart LR
    Creator["Créateur / Propriétaire"]
    Signer["Signataire"]
    Admin["Administrateur"]
    AI["Service IA"]
    Mail["Service de notification"]

    subgraph CONTRAVO["Système Contravo"]
        UC01(["Créer un compte"])
        UC02(["S'authentifier"])
        UC03(["Gérer son profil"])
        UC04(["Créer un contrat"])
        UC05(["Modifier un brouillon"])
        UC06(["Structurer le contrat"])
        UC07(["Configurer les parties"])
        UC08(["Définir les clauses et conditions"])
        UC09(["Prévisualiser le contrat"])
        UC10(["Générer le PDF initial"])
        UC11(["Demander une assistance IA"])
        UC12(["Transmettre le contrat"])
        UC13(["Consulter le contrat invité"])
        UC14(["Consentir à la signature"])
        UC15(["Signer le contrat"])
        UC16(["Refuser de signer"])
        UC17(["Suivre les signatures"])
        UC18(["Finaliser le contrat"])
        UC19(["Vérifier l'intégrité"])
        UC20(["Télécharger le PDF final"])
        UC21(["Consulter l'historique"])
        UC22(["Consulter les contrats archivés"])
        UC23(["Administrer la plateforme"])
        UC24(["Envoyer une notification"])
    end

    Creator --> UC02
    Creator --> UC03
    Creator --> UC04
    Creator --> UC05
    Creator --> UC06
    Creator --> UC07
    Creator --> UC08
    Creator --> UC09
    Creator --> UC10
    Creator --> UC11
    Creator --> UC12
    Creator --> UC17
    Creator --> UC20
    Creator --> UC21
    Creator --> UC22

    Signer --> UC13
    Signer --> UC14
    Signer --> UC15
    Signer --> UC16
    Signer --> UC20

    Admin --> UC23
    Admin --> UC21

    AI --> UC11
    Mail --> UC24

    UC04 -.-> UC05
    UC04 -.-> UC06
    UC06 -.-> UC07
    UC06 -.-> UC08
    UC09 -.-> UC10
    UC11 -.-> UC06
    UC12 -.-> UC24
    UC15 -.-> UC18
    UC16 -.-> UC17
    UC18 -.-> UC19
    UC18 -.-> UC20
```

---

## 5. Règles métier

Les règles métier doivent être centralisées dans le backend. Le frontend ne constitue pas une autorité pour valider une opération contractuelle.

| Identifiant | Règle |
|---|---|
| BR-01 | Un contrat nouvellement créé possède le statut `DRAFT`. |
| BR-02 | Seul un brouillon peut être modifié librement. |
| BR-03 | Un contrat ne peut être transmis que si ses informations obligatoires sont valides. |
| BR-04 | Un contrat transmis possède une version documentaire figée. |
| BR-05 | Chaque signataire doit être associé à une invitation de signature valide. |
| BR-06 | Un signataire doit consulter le document et exprimer explicitement son consentement avant de signer. |
| BR-07 | Un signataire peut signer ou refuser de signer. |
| BR-08 | Une signature ne peut être enregistrée qu'une seule fois pour une invitation et une version données. |
| BR-09 | Le contrat est finalisé lorsque toutes les signatures requises ont été recueillies. |
| BR-10 | Une invitation expirée ou révoquée ne permet plus de signer. |
| BR-11 | Une version de contrat déjà soumise à signature ne doit pas être modifiée. |
| BR-12 | Toute modification nécessitant une nouvelle soumission doit produire une nouvelle version et invalider les invitations de l'ancienne version selon les règles retenues. |
| BR-13 | Le téléchargement d'un document est soumis à une autorisation explicite. |
| BR-14 | Les événements importants du cycle de vie doivent être historisés. |
| BR-15 | Les empreintes SHA-256 doivent être calculées sur les fichiers exacts concernés. |

### 5.1. Invitations et durée de validité

Deux modes de transmission sont prévus :

1. **Lien de partage sécurisé :** le créateur récupère une URL contenant un jeton aléatoire permettant au signataire d'accéder au contrat.
2. **Invitation par email :** le système envoie au signataire un email contenant son lien personnel.

Dans les deux cas, l'accès repose sur une invitation sécurisée et limitée dans le temps.

La durée de validité proposée par défaut est de **3 jours**, configurable au moment de l'envoi. Cette durée constitue une décision de conception à confirmer.

Un lien doit pouvoir être révoqué. L'expiration ou la révocation doit être vérifiée côté serveur à chaque accès sensible.

---

## 6. Cycle de vie d'un contrat

```mermaid
stateDiagram-v2
    [*] --> DRAFT

    DRAFT --> PENDING_SIGNATURE : Transmission du contrat
    DRAFT --> CANCELLED : Annulation du brouillon

    PENDING_SIGNATURE --> PARTIALLY_SIGNED : Une partie signe
    PENDING_SIGNATURE --> SIGNED : Toutes les parties signent
    PENDING_SIGNATURE --> REFUSED : Refus d'un signataire
    PENDING_SIGNATURE --> EXPIRED : Expiration des invitations
    PENDING_SIGNATURE --> CANCELLED : Annulation par le créateur

    PARTIALLY_SIGNED --> PARTIALLY_SIGNED : Signature supplémentaire
    PARTIALLY_SIGNED --> SIGNED : Toutes les signatures recueillies
    PARTIALLY_SIGNED --> REFUSED : Refus d'un signataire
    PARTIALLY_SIGNED --> EXPIRED : Expiration selon les règles définies
    PARTIALLY_SIGNED --> CANCELLED : Annulation autorisée

    SIGNED --> [*]
    REFUSED --> [*]
    EXPIRED --> [*]
    CANCELLED --> [*]
```

Les transitions doivent être contrôlées dans le domaine métier. Une requête HTTP ne doit jamais pouvoir imposer directement un statut arbitraire.

---

## 7. Diagrammes de séquence

### 7.1. Création et préparation d'un contrat

```mermaid
sequenceDiagram
    autonumber
    actor Creator as Créateur
    participant Front as Angular
    participant API as Spring Boot API
    participant Contract as Contract Module
    participant DB as PostgreSQL
    participant AI as AI Provider

    Creator->>Front: Saisir les informations du contrat
    Front->>API: POST /api/contracts
    API->>Contract: createDraft(command)
    Contract->>DB: Enregistrer le brouillon
    DB-->>Contract: Contrat créé
    Contract-->>API: ContractResponse
    API-->>Front: 201 Created
    Front-->>Creator: Afficher le brouillon

    opt Assistance IA demandée
        Creator->>Front: Demander une proposition de rédaction
        Front->>API: POST /api/contracts/{id}/ai-assistance
        API->>Contract: requestWritingAssistance(command)
        Contract->>AI: Envoyer les informations autorisées
        AI-->>Contract: Proposition de rédaction
        Contract-->>API: AIProposal
        API-->>Front: 200 OK
        Front-->>Creator: Afficher la proposition
        Creator->>Front: Valider ou modifier la proposition
        Front->>API: PUT /api/contracts/{id}
        API->>Contract: updateDraft(command)
        Contract->>DB: Mettre à jour le brouillon
        DB-->>Contract: Confirmation
        Contract-->>API: ContractResponse
        API-->>Front: 200 OK
    end
```

### 7.2. Transmission du contrat et création des invitations

```mermaid
sequenceDiagram
    autonumber
    actor Creator as Créateur
    participant Front as Angular
    participant API as Spring Boot API
    participant Contract as Contract Module
    participant Invitation as Invitation Module
    participant Document as Document Module
    participant DB as PostgreSQL
    participant Email as Email Provider

    Creator->>Front: Valider et transmettre le contrat
    Front->>API: POST /api/contracts/{id}/send
    API->>Contract: ValidateAndSend(command)
    Contract->>DB: Charger contrat et signataires
    DB-->>Contract: Données du contrat
    Contract->>Contract: Vérifier les règles métier

    Contract->>Document: GenerateInitialPdf(contract)
    Document->>Document: Générer le PDF et calculer SHA-256
    Document->>DB: Enregistrer métadonnées et référence privée
    Document-->>Contract: DocumentVersion

    loop Pour chaque signataire
        Contract->>Invitation: CreateInvitation(party, version)
        Invitation->>Invitation: Générer un token aléatoire
        Invitation->>Invitation: Calculer le hash du token
        Invitation->>DB: Enregistrer invitation et expiration
        DB-->>Invitation: Invitation créée

        opt Mode email sélectionné
            Invitation->>Email: Envoyer le lien personnel
            Email-->>Invitation: Résultat d'envoi
        end
    end

    Contract->>DB: Passer le contrat à PENDING_SIGNATURE
    DB-->>Contract: Confirmation
    Contract-->>API: SendResult
    API-->>Front: 200 OK
    Front-->>Creator: Confirmer la transmission
```

### 7.3. Consultation et signature par un signataire

```mermaid
sequenceDiagram
    autonumber
    actor Signer as Signataire
    participant Front as Angular
    participant API as Spring Boot API
    participant Invitation as Invitation Module
    participant Contract as Contract Module
    participant Signature as Signature Module
    participant DB as PostgreSQL
    participant Audit as Audit Module

    Signer->>Front: Ouvrir le lien personnel
    Front->>API: GET /api/signing-invitations/{token}
    API->>Invitation: ValidateToken(token)
    Invitation->>Invitation: Vérifier le hash du token
    Invitation->>DB: Vérifier expiration, révocation et statut
    DB-->>Invitation: Résultat de validation

    alt Invitation invalide
        Invitation-->>API: Accès refusé
        API-->>Front: 403 Forbidden
        Front-->>Signer: Afficher le lien invalide ou expiré
    else Invitation valide
        Invitation->>Contract: LoadSigningDocument()
        Contract->>DB: Charger la version immuable
        DB-->>Contract: Document
        Contract-->>API: Document à consulter
        API-->>Front: 200 OK
        Front-->>Signer: Afficher le contrat

        Signer->>Front: Accepter les conditions de signature
        Front->>API: POST /api/signatures/consent
        API->>Signature: RecordConsent(command)
        Signature->>DB: Enregistrer le consentement
        DB-->>Signature: Confirmation
        Signature-->>API: Consent enregistré
        API-->>Front: 200 OK

        Signer->>Front: Dessiner et confirmer sa signature
        Front->>API: POST /api/signatures
        API->>Signature: Sign(command)
        Signature->>DB: Vérifier invitation et absence de signature
        DB-->>Signature: Vérifications validées
        Signature->>Signature: Vérifier consentement et version
        Signature->>DB: Enregistrer la signature
        Signature->>Audit: Enregistrer SIGNED
        Signature->>Contract: NotifySignatureRecorded()
        Contract->>DB: Mettre à jour le statut
        DB-->>Contract: Statut mis à jour
        Contract-->>Signature: Résultat
        Signature-->>API: SignatureResponse
        API-->>Front: 201 Created
        Front-->>Signer: Confirmer la signature
    end
```

### 7.4. Finalisation et vérification de l'intégrité

```mermaid
sequenceDiagram
    autonumber
    participant Contract as Contract Module
    participant Signature as Signature Module
    participant Document as Document Module
    participant Hash as Hash Service
    participant Storage as Private Object Storage
    participant DB as PostgreSQL
    participant Audit as Audit Module

    Contract->>Signature: CountRequiredSignatures(contractId)
    Signature->>DB: Charger les signatures requises
    DB-->>Signature: Signatures enregistrées
    Signature-->>Contract: Résultat du contrôle

    alt Toutes les signatures sont présentes
        Contract->>Document: GenerateFinalDocument(contractId)
        Document->>Storage: Charger la version initiale
        Storage-->>Document: PDF initial
        Document->>Document: Produire le PDF final
        Document->>Hash: CalculateSHA256(finalPdf)
        Hash-->>Document: Empreinte SHA-256
        Document->>Storage: Enregistrer le PDF final
        Storage-->>Document: Référence du fichier
        Document->>DB: Enregistrer version finale et empreinte
        DB-->>Document: Confirmation
        Document-->>Contract: FinalDocument
        Contract->>DB: Passer le contrat à SIGNED
        Contract->>Audit: Enregistrer CONTRACT_FINALIZED
        Audit->>DB: Enregistrer l'événement
        DB-->>Audit: Confirmation
    else Signatures manquantes
        Contract-->>Signature: Finalisation impossible
    end
```

---

## 8. Diagramme de classes

Ce diagramme représente le modèle conceptuel préliminaire. Il ne constitue pas encore le schéma relationnel définitif. Les attributs et associations devront être stabilisés lors de la conception détaillée.

```mermaid
classDiagram
    direction TB

    class User {
        +UUID id
        +String email
        +String passwordHash
        +String displayName
        +UserStatus status
        +Instant createdAt
    }

    class Contract {
        +UUID id
        +String reference
        +String title
        +String content
        +Decimal amount
        +String currency
        +ContractStatus status
        +LocalDate startDate
        +LocalDate endDate
        +Instant createdAt
        +Instant updatedAt
    }

    class ContractParty {
        +UUID id
        +String name
        +String email
        +PartyRole role
        +Integer signingOrder
        +PartyStatus status
    }

    class SigningInvitation {
        +UUID id
        +String tokenHash
        +Instant expiresAt
        +Instant revokedAt
        +InvitationStatus status
        +Instant createdAt
    }

    class Signature {
        +UUID id
        +String signatureReference
        +String method
        +Boolean consent
        +Instant consentedAt
        +Instant signedAt
    }

    class ContractDocument {
        +UUID id
        +Integer version
        +String storageKey
        +String documentType
        +String sha256Hash
        +Instant createdAt
    }

    class ContractEvent {
        +UUID id
        +String actor
        +String eventType
        +String metadata
        +Instant occurredAt
    }

    class VerificationProof {
        +UUID id
        +String proofType
        +String data
        +Instant createdAt
    }

    class Clause {
        +UUID id
        +String title
        +String body
        +Integer position
    }

    class ContractStatus {
        <<enumeration>>
        DRAFT
        PENDING_SIGNATURE
        PARTIALLY_SIGNED
        SIGNED
        REFUSED
        EXPIRED
        CANCELLED
    }

    class InvitationStatus {
        <<enumeration>>
        PENDING
        USED
        EXPIRED
        REVOKED
    }

    class PartyStatus {
        <<enumeration>>
        PENDING
        SIGNED
        REFUSED
    }

    class UserStatus {
        <<enumeration>>
        ACTIVE
        DISABLED
    }

    class PartyRole {
        <<enumeration>>
        CREATOR
        SIGNER
        OBSERVER
    }

    User "1" --> "0..*" Contract : owns
    Contract "1" *-- "1..*" ContractParty : includes
    ContractParty "1" --> "0..*" SigningInvitation : receives
    ContractParty "1" --> "0..*" Signature : produces
    Contract "1" *-- "1..*" ContractDocument : versions
    Contract "1" *-- "0..*" ContractEvent : records
    Contract "1" *-- "0..*" Clause : contains
    ContractDocument "1" --> "0..*" Signature : signedVersion
    ContractDocument "1" *-- "0..*" VerificationProof : proofs
    ContractParty --> PartyRole
    ContractParty --> PartyStatus
    Contract --> ContractStatus
    SigningInvitation --> InvitationStatus
    User --> UserStatus
```

### 8.1. Responsabilités des principales classes

- **User :** représente un utilisateur authentifié de la plateforme.
- **Contract :** porte les informations et le cycle de vie du contrat.
- **ContractParty :** représente une partie impliquée dans le contrat et son rôle.
- **SigningInvitation :** contrôle l'accès sécurisé d'un signataire.
- **Signature :** conserve l'acte de signature, le consentement et la référence de la version signée.
- **ContractDocument :** représente une version documentaire immuable et son empreinte.
- **ContractEvent :** conserve les événements importants du cycle de vie.
- **VerificationProof :** représente les données de vérification associées à un document.
- **Clause :** représente une clause structurée lorsque
    UC14 -. "inclut" .-> UC11
    UC21 -. "nécessite" .-> UC20
    UC24 -. "nécessite" .-> UC21
    UC24 -. "nécessite" .-> UC12
    UC27 -. "après" .-> UC24
