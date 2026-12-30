# MerchGo Technologies — Cahier des charges technique

> **Version :** 1.0 — 29 décembre 2026  
> **Porteur :** Mohameth Ba, Mamadou Saliou Diallo  
> **Statut :** architecture de référence proposée, à valider avant implémentation et pilote  
> **Documents de référence :** dossier de projet v1.0 et cahier des charges fonctionnel v1.0  
> **Périmètre :** SaaS B2B collaboratif pour le merchandising ; Umanico et Coca-Cola sont des partenaires potentiels, pas des clients confirmés.

## Sommaire

1. Objectifs et décisions structurantes
2. Architecture globale et déploiement logique
3. Stack technologique et alternatives
4. Architecture du backend et correspondance fonctionnelle
5. Architecture des applications web et mobile
6. Modèle de données technique
7. Authentification, autorisations et isolation
8. Conventions API et contrats
9. Processus métier critiques et transactions
10. Importation Excel et livraisons
11. Communication, notifications et traitement asynchrone
12. Photos, fichiers, anomalies et justificatifs
13. Synchronisation hors connexion
14. Pointage, GPS et préparation de la paie
15. Intelligence artificielle et intégrations futures
16. Organisation du dépôt et environnement local
17. Infrastructure, CI/CD et migrations
18. Sécurité, confidentialité et exploitation
19. Stratégie de tests et traçabilité
20. Performance, capacité et coûts
21. Déploiement progressif, risques et décisions ouvertes
22. Références techniques

## 1. Objectifs et décisions structurantes

Le cahier fonctionnel identifie 19 modules, 109 exigences EF, 30 règles RM, 14 exigences transversales ENF et 20 scénarios REC. Le présent document transforme ces besoins en composants techniques, contrats, invariants, contrôles et livrables vérifiables. Les références EF/RM/ENF/REC sont celles de la version 1.0 du cahier fonctionnel.

- **P0 :** socle et opérations (équipes, magasins, Excel, OVER, planning, visites, photos et communications), avec TripLog encore en parallèle.
- **P1 :** administration complète (temps, GPS, stationnement, exports, mentorat et rapports).
- **P2 :** OCR avancé, IA, optimisation, intégrations et facturation SaaS automatisée.

### 1.1 Décisions d'architecture (ADR)

| ID | Choix | Raison / conséquence |
|---|---|---|
| ADR-01 | Monolithe modulaire FastAPI, applications web et mobile séparées | Adapté à un fondateur technique ; transactions simples ; extraction de services seulement si justifiée. |
| ADR-02 | PostgreSQL managé Supabase et Supabase Auth | Base relationnelle, migrations, identité et stockage intégrés ; contrôler dépendance fournisseur. |
| ADR-03 | FastAPI seul point d'entrée des opérations métier | Garantit règles et audit uniformes ; pas d'écriture métier directe depuis les clients. |
| ADR-04 | Base partagée multi-tenant avec collaboration explicite agence-client | Évite duplications ; impose isolation par RLS, clés de portée et contrôles métier. |
| ADR-05 | Next.js web, Expo/React Native mobile | Web pour gestion ; mobile pour caméra, GPS et hors connexion. |
| ADR-06 | Événements métier persistés + outbox transactionnelle | Notification fiable sans dépendre d'un WebSocket ou d'un push. |
| ADR-07 | API HTTPS REST v1, JSON et OpenAPI | Contrats stables, clients TypeScript générés. |
| ADR-08 | Cloud Run pour API, web et travail asynchrone ; Cloud Tasks + Scheduler | Déploiement conteneurisé, limitation du coût fixe ; opérations asynchrones durables. |
| ADR-09 | Supabase Storage privé pour médias et documents | Un seul stockage d'objets au MVP ; accès temporaire et métadonnées PostgreSQL. |
| ADR-10 | Publication manuelle versionnée ; aucune IA décisionnelle au MVP | Respect du rôle du Sales Executive, des règles OVER et des incertitudes sur les volumes. |
| ADR-11 | Offline-first ciblé pour terrain ; online-required pour validation et publication | Réduit risque de perte et conflits ; pas de réplication de toute la base sur le téléphone. |
| ADR-12 | Journal d'audit et révisions administratives immuables en logique métier | Évite l'effacement silencieux d'heures, trajets ou décisions. |

Les versions précises des outils, la région d'hébergement, la politique de conservation et les limites de service seront figées dans des ADR mises à jour après un prototype technique. Aucun accès ni provisionnement de ressources partenaires n'est réalisé par ce document.

## 2. Architecture globale et déploiement logique

```mermaid
flowchart TB
  subgraph Clients
    M[Mobile Expo - Marchandiseur]
    W[Portail Next.js - SE, REP, agence]
  end
  A[Supabase Auth]
  API[FastAPI / Cloud Run]
  DB[(PostgreSQL / Supabase)]
  ST[Storage privé / Supabase]
  O[Outbox et jobs persistés en DB]
  T[Cloud Tasks + Scheduler]
  WK[Worker privé Cloud Run]
  RT[Realtime privé - invalidations]
  PU[Expo Push / APNs / FCM]
  MON[Logs, métriques et alertes]
  M -->|Connexion| A
  W -->|Connexion| A
  M -->|HTTPS + JWT| API
  W -->|HTTPS + JWT| API
  API -->|Transactions avec contexte| DB
  DB --- O
  API -->|URL temporaire après autorisation| ST
  M -->|Transfert autorisé| ST
  W -->|Transfert autorisé| ST
  O --> T
  T -->|OIDC| WK
  WK --> DB
  WK --> ST
  WK --> RT
  WK --> PU
  M -.-> RT
  W -.-> RT
  PU -.-> M
  API --> MON
  WK --> MON
```

Le diagramme est une vue de responsabilité : la flèche outbox→Cloud Tasks représente un dispatcher applicatif, pas une intégration automatique de PostgreSQL. Ce dispatcher tente d'enfiler les tâches après commit ; un déclenchement Scheduler réconcilie les événements oubliés. Le worker est construit à partir du même backend, avec un point d'entrée privé et un rôle distinct. Les push et Realtime ne sont jamais les sources de vérité.

### 2.1 Flux réseau

- Les clients obtiennent des jetons d'identité via Supabase Auth, puis appellent l'API FastAPI via HTTPS. Les opérations de données métier suivent l'API uniquement.
- Le web Next.js peut utiliser une couche serveur pour transmettre un jeton utilisateur à l'API ; elle ne détient pas de compte PostgreSQL privilégié.
- Le mobile charge un sous-ensemble de données depuis l'API et stocke temporairement les événements non synchronisés.
- Les objets volumineux transitent directement vers Storage via une autorisation ciblée et de courte durée obtenue auprès de l'API.
- PostgreSQL conserve les entités, les états, les liens de stockage et les faits d'audit. Les médias ne sont pas encodés dans les tables.
- Les services de production et de test ne partagent ni les secrets ni les données ; le développement utilise un environnement local ou de test isolé.

## 3. Stack technologique et alternatives

| Couche | Technologie recommandée | Usage et considérations |
|---|---|---|
| Langage backend | Python 3.12 comme base proposée, ou version supportée validée | Cohérent avec les compétences du fondateur ; dépendances verrouillées. |
| API | FastAPI, Pydantic v2, Uvicorn | Validation, OpenAPI, endpoints métier. |
| ORM / pilote | SQLAlchemy 2, psycopg 3 | Transactions et migrations ; commencer avec sessions synchrones et handlers I/O synchrones. |
| Migration | Alembic + migrations SQL versionnées | Source unique des migrations métier ; inclure RLS, rôles et fonctions nécessaires. |
| Base | PostgreSQL via Supabase ; PostGIS P1 si nécessaire | Contraintes transactionnelles, filtres, géographie. Version selon environnement fournisseur. |
| Auth | Supabase Auth, JWT asymétriques | Identité ; autorisations dynamiques dans PostgreSQL. |
| Web | Next.js App Router, TypeScript, React, Tailwind CSS | Portails et formulaires ; TanStack Query pour données serveur, Zod pour validation UI. |
| Mobile | React Native, Expo, Expo Router, TypeScript | Application iOS et Android ; development build pour GPS natif, pas Expo Go pour validation P1. |
| Cache mobile | Expo SQLite, mécanisme de chiffrement validé sur appareils, SecureStore pour petits secrets | Outbox locale, planning limité, événements, jetons sécurisés. |
| Médias | Supabase Storage, expo-camera/image-picker, Pillow pour validation serveur | Photos, justificatifs, miniatures et ré-encodage. |
| GPS | expo-location, expo-task-manager, géodésie/PostGIS | Mesure de trajets autorisés ; solution native à évaluer si contraintes insuffisantes. |
| Import/export | openpyxl, csv standard, pandas facultatif, ReportLab | Référentiels XLSX, exportations administratives, PDF autorisés. |
| Jobs | Cloud Tasks, Cloud Scheduler, DB outbox | Exécution hors requête, retry et réconciliation. |
| Temps réel | Supabase Realtime, canaux privés ; polling de secours | Invalidation de caches et actualisation d'écran. |
| Push | Expo Notifications/Push Service (APNs/FCM sous-jacents) | Notification sans contenu sensible. |
| Cloud | Google Cloud Run, Artifact Registry, Secret Manager, Cloud Logging/Monitoring | Conteneurs, secrets, supervision. |
| Tests | Pytest, Vitest, React Testing Library, Playwright, Maestro (à valider), k6 | Tests métier, interface, E2E, charge. |
| Qualité | Ruff, mypy selon périmètre, ESLint, Prettier, TypeScript strict | Contrôles CI. |
| Livraison | GitHub Actions, Workload Identity Federation, Docker, Expo EAS Build | CI/CD sans clés cloud statiques, builds signés. |
| IA P2 | PyTorch, YOLO (licence à vérifier), scikit-learn/XGBoost, OR-Tools, modèles vision/LLM via adaptateurs | Données autorisées, évaluation, aucune décision automatique. |

### 3.1 Choix non retenus au départ

Microservices, Kubernetes, Kafka, Redis, data warehouse, stockage en double et agents IA généralisés ne sont pas requis au P0. Une file interne en mémoire ou un thread de fond attaché à une requête Cloud Run ne convient pas aux traitements qui doivent survivre à un redémarrage. Redis ne sera envisagé qu'après mesure d'un besoin réel.

Envisager Cloud SQL PostgreSQL + Cloud Storage + fournisseur d'identité si l'hébergement ou les obligations contractuelles rendent Supabase inadapté. Dans ce cas, revoir ADR-02/09, migrations d'identité et temps réel avant de coder les intégrations.

## 4. Architecture du backend et correspondance fonctionnelle

### 4.1 Découpage interne

Chaque module possède son API, commandes/requêtes, services d'application, règles du domaine, référentiels et tests. Les modules accèdent à leurs dépendances via des interfaces et partagent les transactions nécessaires. Aucune logique métier dans React, aucune requête ORM directement dans les contrôleurs, aucune dépendance circulaire entre modules.

| Module fonctionnel | Package backend | Entités principales / responsabilité | Exigences |
|---|---|---|---|
| M01 | identity | organizations, memberships, partnerships, scope_grants | EF-ORG-01 à 06 |
| M02 | retail | commercial_routes, stores, route_stores | EF-ROU-01 à 05 |
| M03 | imports, logistics | import_batches, staging_rows, deliveries | EF-IMP-01 à 08 |
| M04 | services | service_requests, store_services, service_deliveries | EF-SRV-01 à 05 |
| M05 | availability | weekly_patterns, unavailability_requests | EF-DIS-01 à 05 |
| M06 | scheduling | daily_schedules, schedule_versions, assignments, version_items | EF-PLN-01 à 09 |
| M07 | visits | store_visits, visit_events, visit_corrections | EF-VIS-01 à 07 |
| M08 | communication | conversations, messages, notifications, read_receipts | EF-COM-01 à 06 |
| M09 | media | file_assets, visit_photos, upload_intents | EF-PHO-01 à 05 |
| M10 | incidents | operational_incidents, incident_decisions | EF-INC-01 à 05 |
| M11 | quality | quality_issues, photo_comments, annotations | EF-QUA-01 à 05 |
| M12 | timekeeping | work_sessions, punch_events, declared_breaks | EF-TIM-01 à 06 |
| M13 | mileage | trips, trip_samples, mileage_corrections, mileage_rates | EF-KM-01 à 06 |
| M14 | expenses | expense_claims, expense_receipts, expense_decisions | EF-DEP-01 à 05 |
| M15 | payroll_prep | timesheets, timesheet_revisions, payroll_periods, payroll_exports | EF-PAY-01 à 06 |
| M16 | training | training_assignments, training_sessions | EF-FOR-01 à 05 |
| M17 | reporting | requêtes filtrées, vues agrégées, report_jobs | EF-RAP-01 à 05 |
| M18 | intelligence (P2) | datasets référencés, model_runs, recommendations, review | EF-IA-01 à 06 |
| M19 | saas | organization_entitlements, support_grants, usage_records | EF-SAS-01 à 04 |

Les identifiants de table sont indicatifs et seront stabilisés dans le document de modélisation de la base. Les préfixes de modules sont stables.

### 4.2 Couches

```text
api/routers -> application/use_cases -> domain/entities + policies
                                      -> ports/repositories
                                infrastructure/postgres, storage, auth, queue
```

Une commande métier commence par une identité vérifiée et un contexte d'organisation/partenariat. Elle charge les ressources sous contrôles d'accès, valide état et version, exécute la transaction, enregistre les événements/audit/outbox puis renvoie le résultat canonique. Les services de lecture peuvent utiliser des projections spécialisées mais restent soumis aux mêmes règles d'accès.

## 5. Architecture des applications web et mobile

### 5.1 Web Next.js

Organisation par fonctionnalité et rôle, écran adapté au périmètre effectif :

- SE : opérations, planning ordonné, livraisons, demandes OVER, disponibilité, incidents, photos, qualité et formation.
- REP : routes, espaces magasins, demandes OVER, galerie et anomalies.
- AA/RP : employés/rôles, feuilles, remboursements, justificatifs et exports.
- AM : configuration des organisations et support, sans ouverture permanente de données métier.

Composants de tableau paginés, édition de brouillon avec version attendue, état de chargement/erreur, confirmation de publication. Revalidation des caches à chaque notification pertinente. Pas de cache HTML partagé pour pages authentifiées ; sessions et cookies sécurisés avec protection CSRF si authentification par cookie. Autorisations UI pour ergonomie uniquement, contrôles obligatoires côté API.

### 5.2 Mobile Expo

Navigation centrée sur « Aujourd'hui », « Équipe », « Messages », « Administration » et « Profil ». Les actions critiques IN, OUT, premier Punch In, Punch Out, incident et capture photo utilisent des boutons accessibles. Montrer dernière version synchronisée, état réseau, nombre d'éléments en attente, état GPS et avertissements explicites. Ne jamais bloquer une déclaration légitime parce que le réseau ou le GPS manque.

Utiliser TypeScript strict, composants communs et client généré. Le planning est en lecture locale ; les changements officiels viennent du serveur. Le téléphone peut déclarer une visite réellement réalisée hors connexion avec la version connue, mais ne peut pas décider d'une réaffectation officielle.

## 6. Modèle de données technique

### 6.1 Conventions

- Clés internes UUID ; identifiants externes texte, indexés par client/source, afin de préserver les zéros initiaux.
- Instants en timestamptz UTC ; date métier locale America/Toronto. Conserver fuseau, horodatage déclaré par appareil et heure de réception serveur lorsque pertinent.
- Durées brutes en secondes entières ; convertir en minutes/heures à l'export selon une règle de paie validée.
- Distances en mètres entiers, montant en cents CAD, taux stocké en decimal/numeric avec unité et période ; aucun float pour les montants de remboursement.
- Historique d'état, actor_id, created_at, éventuelle version et motif ; pas de suppression physique des faits administratifs par les interfaces.
- Contraintes FK, NOT NULL, CHECK, uniques et index composites incluant la portée de sécurité ; un UUID seul ne prouve pas l'autorisation.

### 6.2 Vue relationnelle principale

```mermaid
erDiagram
    ORGANIZATIONS ||--o{ MEMBERSHIPS : owns
    ORGANIZATIONS ||--o{ PARTNERSHIPS : agency
    ORGANIZATIONS ||--o{ PARTNERSHIPS : client
    PARTNERSHIPS ||--o{ TEAMS : includes
    ORGANIZATIONS ||--o{ COMMERCIAL_ROUTES : owns
    COMMERCIAL_ROUTES ||--o{ ROUTE_STORES : contains
    STORES ||--o{ ROUTE_STORES : belongs
    STORES ||--o{ DELIVERIES : receives
    STORES ||--o{ STORE_SERVICES : concerns
    STORE_SERVICES ||--o{ SERVICE_DELIVERIES : links
    DELIVERIES ||--o{ SERVICE_DELIVERIES : links
    TEAMS ||--o{ DAILY_SCHEDULES : has
    DAILY_SCHEDULES ||--o{ SCHEDULE_VERSIONS : snapshots
    DAILY_SCHEDULES ||--o{ ASSIGNMENTS : contains
    SCHEDULE_VERSIONS ||--o{ VERSION_ITEMS : lists
    ASSIGNMENTS ||--o{ VERSION_ITEMS : appears
    STORE_SERVICES ||--o{ ASSIGNMENTS : requires
    EMPLOYEES ||--o{ ASSIGNMENTS : receives
    ASSIGNMENTS ||--o{ STORE_VISITS : records
    STORE_VISITS ||--o{ VISIT_PHOTOS : documents
    EMPLOYEES ||--o{ WORK_SESSIONS : records
    WORK_SESSIONS ||--o{ TRIPS : includes
    EMPLOYEES ||--o{ EXPENSE_CLAIMS : declares
    EMPLOYEES ||--o{ TIMESHEETS : owns
    TIMESHEETS ||--o{ TIMESHEET_REVISIONS : versioned
```

Vue simplifiée : les droits, liens de visites, demandes OVER et références financières ne sont pas tous présentés. Le modèle physique détaillé fera l'objet du prochain livrable.

### 6.3 Portées et champs structurants

| Table | Champs / contraintes clés |
|---|---|
| organizations | id, type, status, name ; organisation racine |
| memberships | user_id (Auth), organization_id, role, status, valid_from/to ; unicité du rôle actif selon cas |
| partnerships | id, agency_org_id, client_org_id, status, valid_from/to ; agence différente du client |
| teams, scope_grants | partnership_id, scope_type, scope_id, grantee, valid_from/to ; rattachement explicite agence/client |
| employees | id, agency_org_id, user_id, external_employee_id, active ; unique par agence |
| commercial_routes | client_org_id, external_route_id, representative membership, SE scope ; période |
| stores, route_stores | client_org_id, external_store_id, address ; assoc. datée route–magasin, historique |
| deliveries | client_org_id, store_id, source, source_row_key, business_date, arrival_at, raw_fields ; unicité source validée |
| store_services | partnership/operational_scope, store_id, business_date, service_type, status ; OVER ou DELIVERY |
| service_deliveries | service_id, delivery_id ; vérifier client/magasin/date métier, OVER sans association |
| service_requests | store_id, scope_id, reviewer, date souhaitée, état, service_id facultatif |
| daily_schedules | team_id, business_date, current_published_version_id ; unique équipe/date |
| schedule_versions | schedule_id, version_number, status, author, reason, published_at ; unique schedule/version |
| assignments | id stable, schedule_id, employee_id, service_id ; rattachement validé au partenariat |
| version_items | version_id, assignment_id, employee_id, visit_order ; uniques (version, employee, ordre) et (version, assignment) |
| store_visits | assignment_id, employee_id, source_version_id, IN/OUT effectifs, result, status ; plusieurs visites après interruption |
| work_sessions | employee_id, agency_org_id, business_date, état, start/end, policy_version ; une session active par personne |
| trips | employee/session, from_visit_id, destination_visit_id, start/end, measured_m, approved_m, quality, status, method |
| visit_photos | file_asset_id, visit/service/store/author, category, capture_at ; contrôle de cohérence de toutes les références |
| timesheet_revisions | timesheet_id, revision_no, source_refs, policy_version, seconds, meters, cents, status, validated_by/at |
| expense_claims | employee_id, agency_org_id, date, visit_id facultatif, amount_minor, currency, status, revision |
| payroll_exports | agency_org_id, period_id, file_id, revision_refs, hash, actor, generated_at |
| idempotency_records | acteur + opération + clé unique, request_hash, réponse/référence canonique |
| audit_events / outbox_events | portée, aggregate_id, action, event_id, actor, horodatage ; statut d'envoi distinct |

Une affectation d'une version publiée référence un service dont les champs opérationnels qui peuvent changer sont gelés dans la version ou révision liée. Une modification du type, du magasin ou des consignes ne doit pas altérer rétroactivement le sens d'une visite. Les liens de portée redondants sont protégés par FK composites ou vérification transactionnelle ; aucun identifiant d'une autre organisation n'est réutilisable accidentellement.

### 6.4 Invariants et contraintes critiques

- Index unique partiel sur visite individuelle ouverte par travailleur ; index similaire sur session ouverte. Si un événement hors ligne contredit l'état serveur, préserver la déclaration en file de résolution plutôt que créer une deuxième visite active.
- Rang strictement positif dans chaque version ; pas de borne maximale 3.
- OUT postérieur ou égal à IN ; result/status séparés de quality_issue.
- Vérification OVER sans livraison à l'écriture de service_deliveries (règle inter-table via transaction/trigger si nécessaire).
- FK de visite vers affectation stable et version source ; une révision ne change pas les IN/OUT passés.
- Trajets admissibles seulement entre visites professionnelles distinctes et admissibles, liées au même travailleur et à une session valide ; destination non encore confirmée = trajet provisoire.
- Cents et mètres non négatifs ; taux datés sans chevauchement pour la même politique ; total de pause retenu ne dépasse pas la durée brute (sinon correction).
- Révision de feuille validée non modifiable ; correction par nouvelle révision et export d'ajustement.
- FK et index sur scopes, date métier, équipe, magasin, auteur, fil de conversation et état des jobs. Index partiels pour événements non traités, visites ouvertes, demandes et anomalies ouvertes.
- Les rôles de base ne possèdent pas de droit de suppression des événements historiques hors procédure de conservation autorisée.

## 7. Authentification, autorisations et isolation

### 7.1 Authentification

Supabase Auth assure connexion, invitation, session et récupération. Préférer clés JWT asymétriques ; l'API vérifie signature, algorithme attendu, issuer, audience, expiration, identifiant utilisateur et rotation JWKS. Ne pas simplement décoder le JWT. Exiger MFA pour comptes privilégiés avant pilote ; choix des méthodes et identité d'entreprise à valider. [S1]

### 7.2 RBAC + ABAC

Le rôle (SE, REP, MAR, RP, AA, AM) détermine la famille d'actions. Les attributs (organisation, partenariat actif, équipe, route, magasin, propriétaire, période et module activé) déterminent les ressources autorisées.

Politique de base : refus par défaut. Les permissions sont lues côté serveur à chaque commande sensible, non déduites exclusivement d'un JWT ancien ou d'un organization_id transmis par le client. Pour les données métier uniquement nécessaires à l'équipe, l'API renvoie une projection limitée ; le planning collectif ne contient ni motifs privés, ni salaires, ni justificatifs, ni coordonnées GPS détaillées.

**Exemple de décision :** un SE Coca-Cola peut publier pour une équipe avec partenariat actif et mandat de supervision, mais ne peut accéder aux reçus de stationnement. Un RP Umanico peut accéder aux données administratives de ses travailleurs, mais pas aux données d'une autre agence. Le REP lit sa route et crée ses demandes OVER, sans publier le planning.

### 7.3 RLS et accès PostgreSQL

Choix proposé : connexion SQL directe via rôle applicatif non propriétaire, sans BYPASSRLS, sans DDL et limité aux tables nécessaires. RLS activée sur toutes les tables sensibles, avec FORCE ROW LEVEL SECURITY lorsque pertinent ; policies USING et WITH CHECK distinctes. Les tables métier sont dans un schéma non exposé au Data API ; limiter les grants aux autres surfaces. [S2]

Dans chaque transaction, après validation du jeton, l'API fixe un contexte local à la transaction (par exemple set_config('app.actor_id', ..., true) et cadre d'organisation sélectionné). Les politiques résolvent les droits à partir des memberships et collaborations valides, et vérifient les portées liées. Le serveur n'accepte pas un rôle ou acteur choisi par le client. Pas de contexte de session persistant sur pooler.

```sql
-- Pseudo-extrait, incomplet : fonctions et rôles à créer/tester dans les migrations.
BEGIN;
SELECT set_config('app.actor_id', :verified_user_id, true);
SELECT set_config('app.active_scope', :resolved_scope_id, true);
-- Requête paramétrée, exécutée en rôle merchgo_runtime non privilégié.
COMMIT;
```

Les fonctions d'autorisation doivent éviter les récursions RLS, utiliser un search_path explicitement fixé, des grants restreints et être auditées. Aucun SECURITY DEFINER générique. Le rôle migration est séparé du runtime. Pour un worker, contexte métier issu du job persisté, vérification de sa portée et autorisation système limitée à l'opération ; pas d'accès cross-tenant implicite.

Si Supabase Auth/Storage/Realtime nécessitent des rôles spécifiques, ces surfaces ont leurs propres politiques. Ne jamais placer la clé service_role dans le mobile ou web : elle contourne RLS. Le composant autorisé de stockage utilise un secret serveur dédié, après contrôle de l'accès par l'API ; journaliser émission d'autorisation. [S2]

### 7.4 Révocation et support

Révoquer membership, invitation, refresh session selon fournisseur, annuler les accès support temporaires et interrompre l'accès API même si un ancien JWT reste valide. Rafraîchir l'autorisation à la reconnexion ; les messages temps réel et notifications ne contiennent que des signaux d'invalidation opaques. Les URLs signées sont des capacités temporaires ; limiter leur TTL car une révocation Auth ne révoque pas nécessairement les liens déjà émis. [S3] Désactiver les enregistrements privés hors connexion lorsque l'application détecte révocation ; ne pas promettre une suppression instantanée d'un téléphone déconnecté. Le support nécessite demande, autorisation, motif, durée et audit.

## 8. Conventions API et contrats

API REST sous /api/v1. OpenAPI généré par FastAPI, types TS générés par openapi-typescript ou outil équivalent. Contrôles serveur systématiques. Pagination par curseur (ordre stable date/id) pour historiques, messages, galerie ; filtres explicites date, équipe, magasin. Identifiants UUID, date ISO 8601, valeurs enum documentées, champs optionnels explicitement null.

### 8.1 Catalogue indicatif d'endpoints

| Domaine | Méthodes et chemins (préfixe /api/v1) | Accès |
|---|---|---|
| Identity | GET /me ; GET /organizations ; POST /organizations ; POST /invitations ; PATCH /memberships/{id} ; POST /partnerships | AM/AA selon mandat ; /me utilisateur |
| Retail | GET/POST /routes ; PATCH /routes/{id} ; GET/POST /stores ; POST /routes/{id}/stores ; GET /stores/{id} | SE gestion, REP/MAR lecture limitée |
| Imports | POST /imports ; GET /imports/{id} ; GET /imports/{id}/preview ; PATCH /imports/{id}/mappings ; POST /imports/{id}/commit | SE |
| Logistics | GET /deliveries ; GET /stores/{id}/deliveries | SE/REP/MAR selon portée |
| OVER | GET/POST /service-requests ; POST /service-requests/{id}/decision ; POST /store-services | REP soumet, SE décide |
| Availability | GET /availability?date=… ; PUT /employees/{id}/weekly-pattern ; POST /unavailability-requests ; POST /unavailability-requests/{id}/decision | AA/SE/MAR selon mandat |
| Planning | GET/POST /schedules ; POST /schedules/{id}/drafts ; PUT /schedule-versions/{id}/items ; POST /schedule-versions/{id}/publish ; GET /me/schedules ; GET /schedules/{id}/team-view | SE écrit ; MAR/REP lecture |
| Visits | POST /visits/in ; POST /visits/{id}/out ; POST /visits/{id}/corrections ; GET /stores/{id}/visits | MAR propre ; SE/RP suivant droits |
| Communication | GET /conversations ; GET/POST /conversations/{id}/messages ; GET /notifications ; POST /notifications/{id}/ack | Membres habilités |
| Media | POST /upload-intents ; POST /upload-intents/{id}/complete ; GET /files/{id}/download ; GET /stores/{id}/photos | Propriétaire/participants habilités |
| Incidents | POST /incidents ; GET /incidents ; POST /incidents/{id}/decision ; POST /incidents/{id}/close | MAR signale, SE décide |
| Quality | POST /photos/{id}/comments ; POST /quality-issues ; POST /quality-issues/{id}/transition | SE/REP/MAR suivant droits |
| Timekeeping | POST /work-sessions/punch-in ; POST /work-sessions/{id}/punch-out ; POST /work-sessions/{id}/corrections | MAR propre, RP correction |
| Mileage | POST /trips ; POST /trips/{id}/samples ; POST /trips/{id}/finish ; POST /trips/{id}/decision ; GET /me/trips | MAR propre, RP validation |
| Expenses | POST /expense-claims ; POST /expense-claims/{id}/submit ; POST /expense-claims/{id}/decision ; GET /me/expenses | MAR propre, RP validation |
| Payroll | GET /timesheets ; POST /timesheets/{id}/validate ; POST /payroll-exports ; GET /payroll-exports/{id} | RP |
| Training | POST /training-assignments ; GET /training-assignments ; POST /training-assignments/{id}/transition | SE/AA/MAR selon droit |
| Reporting | GET /dashboards/operations ; GET /dashboards/payroll ; POST /report-jobs | Selon rôle |
| Sync | GET /sync/changes ; POST /sync/events | MAR et droits associés |
| SaaS | GET/PATCH /organizations/{id}/entitlements ; POST /support-grants | AM/AA selon autorisation |

Le catalogue est un contrat préliminaire ; les schémas Pydantic, réponses et paramètres exhaustifs seront spécifiés dans OpenAPI durant l'implémentation. L'accès en lecture ne signifie jamais que toutes les colonnes sont visibles.

### 8.2 Exemple publication (P0)

```http
POST /api/v1/schedule-versions/3c9919ac-a321-4d31-bcd8-f35b0df8a111/publish
Authorization: Bearer <access_token>
Idempotency-Key: 5b1a63e8-7348-4f30-adea-295ac8e8a11b
If-Match: "draft-rev-7"
Content-Type: application/json
```

```json
{
  "expected_current_published_version": 2,
  "reason": "Planning quotidien",
  "acknowledged_warning_ids": []
}
```

Réponse exemple (données fictives) :

```json
{
  "schedule_id": "ba376675-0cc3-4eb5-b2ed-89a1af6fbd91",
  "version": 3,
  "status": "PUBLISHED",
  "published_at": "2026-12-29T23:30:00Z",
  "warnings": [],
  "notifications_status": "QUEUED"
}
```

### 8.3 Exemple événement IN mobile (P0)

```json
{
  "event_id": "b501edef-bad2-4e91-9caf-674e946baa76",
  "type": "STORE_IN",
  "assignment_id": "e2ae49ab-7b8d-4220-8f69-4bd4a34d5f4e",
  "schedule_version": 3,
  "occurred_at": "2026-12-30T13:00:00Z",
  "device_timezone": "America/Toronto",
  "depends_on_event_id": null
}
```

Le travailleur et son accès sont déduits du jeton. Le serveur renvoie event_id, visit_id canonique, statut accepted/duplicate/conflict/rejected, heure serveur et motif exploitable. La saisie hors connexion n'est pas une fausse preuve de géolocalisation.

### 8.4 Erreurs et idempotence

| HTTP | Signification |
|---|---|
| 200/201 | Lecture ou traitement persistant terminé |
| 202 | Job durable accepté, statut consultable |
| 400/422 | Données invalides, code d'erreur et champs à corriger |
| 401 | Authentification manquante/expirée |
| 403/404 | Refus de l'action ou ressource non visible (sans divulgation) |
| 409/412 | Conflit métier ou version obsolète ; fournir version actuelle si accessible |
| 429 | Limitation, Retry-After si disponible |
| 5xx | Incident serveur ; retry contrôlé des opérations idempotentes |

Réponse d'erreur : code métier stable, message localisable, champs, correlation_id, retryable. Aucun secret ni détail SQL. Les commandes sensibles et événements hors connexion ont une clé d'idempotence générée côté client, scoped par acteur/opération. Enregistrer clé, hash de requête et résultat dans la même transaction que les mutations ; même clé/même contenu retourne même résultat autorisé, même clé/contenu différent retourne 409. Vérifier les accès avant toute relecture de résultat.

## 9. Processus métier critiques et transactions

### 9.1 Publication et révision du planning (RM-03 à 06, RM-09, RM-24)

```mermaid
sequenceDiagram
    actor SE as Sales Executive
    participant API as FastAPI
    participant DB as PostgreSQL
    participant O as Dispatcher/Worker
    participant M as Mobile
    SE->>API: Publier brouillon + version attendue
    API->>DB: Transaction, verrou planning, contrôle droits et versions
    DB-->>API: Brouillon et version actuelle
    API->>API: Valider services, portées, rangs et conflits
    API->>DB: Figer snapshot, pointer version publiée, audit, outbox
    DB-->>API: Commit
    API-->>SE: Version publiée
    O->>DB: Lire outbox persistée
    O-->>M: Signal de mise à jour
    M->>API: Charger version publiée et collègues autorisés
    API-->>M: Planning canonique
```

Algorithme :

1. Vérifier rôle SE, équipe/partenariat actif et module autorisé.
2. Verrouiller la ligne daily_schedules par SELECT FOR UPDATE ou utiliser mise à jour conditionnelle atomique.
3. Vérifier expected_version et If-Match ; une divergence donne 409/412 avec version actuelle.
4. Contrôler portées des services/travailleurs, rangs uniques, absence de références invalides. Détecter indisponibilités, formation, couverture et nombre de magasins inhabituel. Distinguer erreurs bloquantes (droits, données incohérentes) et avertissements (4 magasins, disponibilité à clarifier).
5. Figer snapshot et lien aux révisions des services ; publier uniquement après décision humaine. Calculer différence des affectations et destinataires en comparant les versions.
6. Écrire version, audit et outbox atomiquement ; ne pas appeler push dans la transaction.
7. Notifications rejouables et chargement de la nouvelle version ; acknowledgment individuel des consignes si demandé.

Le réordonnancement modifie visit_order dans le snapshot, pas la route commerciale. La photo ou visite d'une version ancienne reste associée à son fait réel. Une personne peut avoir des rangs différents de ses collègues pour un même magasin. Un retour au magasin après incident n'est pas une duplication du service.

### 9.2 Services et OVER

La machine d'état distingue demande (soumise, retenue, reportée, refusée, planifiée, clôturée), service (à planifier, planifié, en cours, terminé, interrompu, reporté, annulé), affectation et visite réelle. Le représentant ne peut publier une demande ni affecter un travailleur. Un OVER doit être créé sans obligation de livraison. Un DELIVERY conserve une relation aux livraisons connues ou un indicateur de donnée manquante. Plusieurs livraisons d'un magasin sont journalisées distinctement. Aucune conversion des volumes en nombre de travailleurs n'est imposée.

### 9.3 Visites et incidents

Les commandes IN/OUT portent assignment_id et source_version_id. Si une visite est déjà ouverte, la seconde déclaration ne doit pas créer une durée supplémentaire. Une déclaration à partir d'une ancienne version peut être conservée comme fait à vérifier par le SE, même si le magasin a entre-temps été retiré. Distinguer conflit de planification et fait observé.

Un incident conserve le temps de présence/attente, la décision du SE et sa portée. En cas de redirection, la mise à jour du planning et l'enregistrement de la décision sont atomiques si elles sont publiées dans la même commande. Sinon le statut indique « instruction en attente de publication ». Le statut du magasin est dérivé des résultats des affectations, et non de la seule dernière photo ou du dernier OUT. Aucune validation qualité obligatoire pour OUT.

Les corrections de visite conservent événement original, valeur proposée, justification, décision, heure et acteur. La vue de lecture reconstruit la valeur effective. Les modifications touchant une feuille de temps déjà validée déclenchent un processus de révision.

## 10. Importation Excel et livraisons

### 10.1 Adaptateurs d'import

- planning Excel : adaptateur dédié au modèle quotidien en blocs de travailleurs, ordre vertical des magasins, lignes de séparation, congé et OVER ;
- Alpha List : adaptateur tabulaire à en-tête configurable, références logistiques et heures ;
- disponibilités : adaptateur P1 après validation de la signification des codes.

Parser openpyxl en lecture seule quand compatible avec le besoin ; gérer cellules fusionnées avec lecture adaptée, pas de recalcul de formules, préserver type réel et valeurs brutes. Pour formules, utiliser valeurs en cache si disponibles et signaler absence ou incohérence ; ne jamais exécuter macro. Limiter taille, nombre de feuilles/lignes et expansion ZIP, vérifier type XLSX, refuser fichiers corrompus ou actifs. Produire fixtures synthétiques, sans noms, numéros ou données internes réelles.

### 10.2 Pipeline

```mermaid
flowchart LR
  U[Upload privé] --> C[Contrôle fichier]
  C --> P[Parseur versionné]
  P --> S[Staging et erreurs]
  S --> N[Normalisation prudente]
  N --> R[Rapprochement identifiants]
  R --> V[Prévisualisation et résolution manuelle]
  V --> B[Commit brouillon / livraisons]
  B --> E[Historique, audit et rapport]
  R -->|Ambigu| V
```

import_batches : fichier, sha256, type, version parseur, business_date, portée, initiateur, état (uploaded, parsing, awaiting_review, committed, failed, cancelled). staging_rows : sheet, row/column origine, données brutes, normalisées, erreur, mapping choisi. Prévisualisation n'écrit rien dans les tables actives ; commit explicitement validé par SE, en transaction (ou lots atomiques avec statut cohérent pour gros volumes). En cas d'erreur, rollback et rapport précis.

### 10.3 Mapping et rapprochement

| Champ source | Cible | Règle |
|---|---|---|
| Nom travailleur / contact | employee externe ou mapping temporaire | Prioriser identifiant approuvé ; pas de fusion par simple nom |
| Nom, code, adresse, ville magasin | store_id référentiel | Priorité identifiant stable client ; ambiguïté à résoudre |
| Rang de ligne dans bloc travailleur | visit_order | Respect de l'ordre, éliminer séparateurs sans réordonner |
| Colonne Livraison | service_type / schedule_delivery_hint | OVER sans heure ; heure parsing local ; congé/valeurs ambiguës à traiter |
| Shipping Order, Shipment Number, Tour ID, Seqno, Route Item | champs de livraison identifiants texte | Conserver valeurs brutes ; Tour ID n'est pas route commerciale |
| Customer, Name 1, Street, City | référence magasin, libellé et adresse | Rapprochement explicite |
| Arrival time | delivery_arrival_at ou heure locale associée à date validée | Ne pas confondre heure d'intervention |
| Dlv.Cube, #SKU | raw_fields + valeur numérique si interprétable | Aucune unité ni conversion inventée |
| Codes de disponibilité | mapping métier configurable P1 | Valeur inconnue préservée et signalée |

Identifiant source de livraison à confirmer (Q-03/Q-04). Ne pas supposer qu'une seule colonne est unique. Tant que la clé n'est pas validée, utiliser hash de fichier/ligne pour duplication exacte et rapprochement manuel pour révisions ; préserver commandes multiples. Un fichier identique importé dans le même périmètre/date ne crée pas de doublon. Un fichier modifié produit une différence et une nouvelle révision ; il ne remplace pas automatiquement le planning publié.

## 11. Communication, notifications et traitement asynchrone

### 11.1 Source durable et temps réel

Chaque message est une ligne durable avec conversation, scope, auteur, heure, body/attachment, reply_to, event_id éventuel. Les événements système générés depuis la visite ou le planning sont uniques par type/source. L'API fournit pagination par curseur et recherche autorisée. Un événement métier (par exemple SchedulePublished ou VisitOutRecorded) est indépendant du push.

Realtime : canaux privés par utilisateur (topic opaque) avec politique d'adhésion stricte ; les clients ne diffusent pas de messages métier directement. Les messages ne contiennent qu'une demande de resynchronisation, pas noms, photos ou données paie. Le serveur vérifie destinataires et droits au moment du dispatch. À chaque signal, relire l'API ; reconnexion ou polling de secours (par exemple toutes les 30 s en écran actif, paramétrable) pour compenser perte de signal. Désactiver les canaux publics et tester explicitement leurs politiques. [S4]

Push : enregistrer device token associé à utilisateur/appareil avec révocation. Contenu générique (« Votre planning a changé ») sur écran verrouillé ; l'app authentifiée charge le détail. État queued/sent/provider_error/acknowledged en distinguant réception technique, lecture et prise de connaissance. Aucun accusé fictif si fournisseur ne confirme pas. Les appels restent disponibles pour urgences.

### 11.2 Outbox et jobs

| Type événement/job | Effet |
|---|---|
| schedule.published | Avis aux affectés, projection planning |
| visit.in / visit.out | Événement discussion et actualisation |
| incident.reported / decision | Avis ciblés, nouvelle version éventuelle |
| over.requested / decided | Avis au SE/REP |
| photo.finalized / quality.issue | Galerie, contrôle qualité, avis |
| import.parse | Parsing et staging ; état de traitement |
| media.validate | Type/décodage/scan, retrait métadonnées, miniatures |
| export.generate | Générer fichier à partir des révisions figées |
| reminder / reconciliation | Détecter données incomplètes, jobs orphelins et reprises |

Insérer outbox dans la même transaction que la commande. Dispatcher exécuté via appel opportuniste après commit et réconciliation périodique Scheduler authentifiée. Réserver les lignes avec verrou/lease, puis créer Cloud Tasks à nom déterministe dérivé de l'event ID ; envoyer l'event ID seulement, pas données personnelles dans payload. Job persisté DB avec tentative, état, next_retry_at, lease_until, dernier code d'erreur. Worker Cloud Run privé, appel OIDC par service account spécifique. [S5]

Les tâches peuvent être répétées ; utiliser traitements idempotents et contraintes uniques. Un envoi externe peut rester double si la réponse fournisseur est perdue : enregistrer tentative, ne pas promettre exactly once ; les notifications dans l'app sont dédupliquées. Réessais exponentiels avec aléa, plafond configurable, erreurs permanentes vers état failed/dead_letter (table interne), relance contrôlée et audit. Découper les traitements volumineux, ou utiliser Cloud Run Jobs si la durée dépasse celle adaptée aux tâches HTTP. [S6]

## 12. Photos, fichiers, anomalies et justificatifs

### 12.1 Stockage et métadonnées

Buckets séparés privés : operational-media, administrative-receipts, import-quarantine, exports. Le chemin d'objet comprend une portée et des identifiants imprévisibles générés par serveur, pas de nom de travailleur ni d'adresse. Un file_asset contient bucket, object_key, type prévu/détecté, size_bytes, checksum, statut, owner, portée, created_at et catégorie de conservation. Les liens visit_photos ou expense_receipts contrôlent la lecture métier.

Proposition de limites initiales à mesurer : photo 10 MB, justificatif PDF 10 MB, import XLSX 20 MB, upload multiple 20 photos par lot, pagination 30. Formats JPEG/PNG et PDF pour reçus ; autoriser HEIC seulement après validation de conversion iOS. Le téléphone optimise les photos (cible 1 à 2 MB, qualité lisible), conserve la source locale jusqu'à confirmation et retire EXIF superflu, notamment GPS. Éviter compression rendant texte ou produits illisibles.

### 12.2 Flux d'envoi

1. Client prépare photo et identifiant local, catégorie rayon/réserve, contexte de visite.
2. POST upload-intents : API valide permission, format annoncé, quota et association, crée intent avec TTL et objet unique.
3. Client téléverse directement via URL temporaire, avec progression/retry ; aucune permission list bucket.
4. POST complete : vérifier existence, taille, intégrité/type et état ; job de validation média en quarantaine si nécessaire.
5. Après scan/décodage et validation, passer statut accepted, créer lien photo ou reçu et outbox ; afficher « envoyé » uniquement après confirmation serveur.
6. En cas d'échec, statut explicite, retry sur intent compatible ou nouvelle autorisation ; nettoyage contrôlé des orphelins expirés.
7. Lecture : API contrôle permission et émet URL courte (cible 60–300 s selon type) ou sert via proxy lorsque révocation immédiate requise. [S3]

Vérifier extensions et magic bytes, décoder les images avec limites de pixels, scanner fichiers PDF/XLSX dans un composant testé avant partage. Si un scanner réel est nécessaire au pilote, son déploiement et son efficacité sont critères de sortie, pas une fonctionnalité supposée acquise.

### 12.3 Qualité et dépenses

Les commentaires et annotations sont des objets séparés du fichier original : type, message, coordonnées normalisées sur image (0 à 1), auteur, date, résolution et lien réponse. Ne jamais modifier l'original pour dessiner une annotation. L'absence de photo attendue déclenche une exception/motif et n'empêche pas OUT.

Les reçus sont isolés des galeries et ne sont visibles que par employé concerné et RP autorisé. Empreinte fichier et tuple montant/date/magasin peuvent déclencher un doublon potentiel, sans refus automatique. La version de justificatif traitée est référencée dans la décision de remboursement.

## 13. Synchronisation hors connexion

### 13.1 Données et état local

Le mobile conserve uniquement le dernier planning publié autorisé, référentiel minimal des magasins/équipes nécessaires, messages récents et événements locaux en attente. Aucun cache complet de paie d'autres personnes. SQLite local avec chiffrement ou protection système renforcée à valider ; fichiers temporaires dans stockage privé et purge selon politiques. Les jetons sont dans SecureStore, pas dans AsyncStorage en texte clair. Ne pas stocker de secret administrateur dans une build.

### 13.2 Outbox mobile

| Champ | Rôle |
|---|---|
| event_id UUID | Identité stable de la déclaration, générée avant action locale |
| type | STORE_IN, STORE_OUT, PUNCH_IN, PUNCH_OUT, TRIP_SAMPLE_BATCH, MESSAGE, etc. |
| aggregate_id | Ressource/identifiant local, résolu avec mapping serveur |
| source_version | Version de planning connue |
| payload | Données minimales et horodatage local |
| depends_on_event_id | Dépendance IN avant OUT, upload avant photo validée |
| state | pending, sending, acked, conflict, failed |
| attempts / next_retry | Politique de reprise |
| canonical_id | Référence serveur après succès |

Écrire l'événement dans une transaction locale avant d'afficher action enregistrée localement. POST /sync/events par lot borné (ex. 50 événements) ; serveur répond pour chaque événement, respect des dépendances. Mapping local→canonique lorsque l'IN crée une visite serveur. Retry avec même event_id. GET /sync/changes via curseur opaque attribué au périmètre autorisé ; changement de droits invalide cache/cursor si nécessaire. Le serveur retourne tombstones des données devenues inaccessibles sans divulguer leur contenu, et peut exiger snapshot complet.

### 13.3 Gestion de conflits

| Cas | Traitement |
|---|---|
| Événement déjà reçu | Même résultat canonique, aucun nouvel effet |
| Planning révisé hors ligne | Conserver fait déclaré et source_version ; SE traite exception ; afficher version actuelle |
| OUT précède IN côté réseau | Mettre en attente dépendance et réessayer ; ne pas créer durée négative |
| Horloge appareil incohérente | Stocker déclaré et reçu ; signaler doute ; correction traçable |
| Visite ouverte sur autre appareil | Conflit explicite, résolution et conservation des déclarations |
| Permission révoquée | Refuser synchronisation non autorisée ; conserver uniquement le minimum local selon procédure de récupération convenue |
| Photo partiellement envoyée | Reprendre ou renégocier autorisation ; ne jamais marquer photo validée prématurément |

Pas de stratégie globale last-write-wins pour pointages, ordre, dépenses ou paie. Les faits de terrain sont append-only ; les décisions et modifications métier sont versionnées. Purge locale après synchronisation vérifiée et délai convenu, et lors d'une déconnexion selon traitement des données non envoyées.

## 14. Pointage, GPS et préparation de la paie

### 14.1 Pointage distinct des visites

P0 : IN/OUT fonctionnent sans TripLog intégré et sans session MerchGo P1 obligatoire. P1 : une work_session couvre le service journalier. Action combinée premier Punch In + IN : opération transactionnelle en ligne, ou groupe d'événements ordonnés hors ligne. Les deux horodatages peuvent être identiques, mais sont deux objets différents. Le dernier OUT ne clôture pas tout seul la journée si une autre tâche légitime reste à accomplir ; Punch Out explicite, pause et commentaire.

```text
durée_brute_s = fin_session_utc - début_session_utc
durée_nette_estimée_s = durée_brute_s - pauses_non_rémunérées_validées_s
durée_présence_visite_s = OUT_utc - IN_utc
```

La durée de présence magasin, les trajets et l'attente sont des informations distinctes, pas des sommes supplémentaires à ajouter à une session qui les couvre déjà. Si pause, temps d'attente ou règle d'arrondi inconnus, état à vérifier ; ne pas déduire automatiquement 30 minutes. Les règles de rémunération sont configurées et versionnées après validation Umanico, y compris l'heure d'été/hiver, périodes chevauchantes et ajustements. Exemple synthétique : 08 h–16 h 30, pause 30 min non rémunérée approuvée, durée nette 8 h.

### 14.2 GPS : machine d'état proposée

```mermaid
stateDiagram-v2
    [*] --> Off
    Off --> Armed: OUT et prochain magasin confirmé + session ouverte
    Armed --> Recording: Déplacement professionnel détecté
    Armed --> Off: Annulation / arrêt / délai maximal
    Recording --> Closed: IN magasin de destination
    Recording --> Suspended: Déplacement personnel ou arrêt volontaire
    Recording --> Incomplete: GPS interrompu / collecte douteuse
    Recording --> Incomplete: Punch Out avant arrivée
    Suspended --> Recording: Reprise professionnelle confirmée
    Suspended --> Incomplete: Clôture avec destination non confirmée
    Closed --> Off
    Incomplete --> Off
```

Le suivi est armé uniquement si un déplacement professionnel entre magasins est réellement prévu. Après dernier OUT, sans prochain magasin confirmé, aucun armement. Avant premier IN, domicile ou repos, aucune collecte nécessaire. Si la planification est modifiée à distance pendant le trajet, l'application conserve destination initiale et modification ; demander confirmation de la destination effective et reviewer si ambiguïté. Un trajet non terminé est provisoire, pas automatiquement remboursé.

La détection automatique du mouvement ne démarre pas seule en dehors du contexte professionnel. La fonction P1 doit être précédée d'un spike de permissions, background tasks, qualité mesure et batterie. Expo Location exige un build adapté au suivi arrière-plan ; la fermeture volontaire de l'app et les restrictions OS peuvent interrompre la collecte. [S7] Prévoir état visible, arrêt, remise en service, saisie de correction et message d'information au travailleur, sans fausse promesse d'enregistrement continu.

### 14.3 Algorithme de distance

1. Recevoir échantillons GPS seulement pendant le trajet armé/actif : timestamp, latitude, longitude, précision horizontale, vitesse si disponible, numéro de séquence. Ne pas collecter le domicile.
2. Dédupliquer par trip_id/sequence, ordonner par timestamp, filtrer mesures hors fenêtre, invalides ou précision médiocre.
3. Détecter sauts et gaps ; fournir seuils initiaux de test (précision > 50 m, gap > 90 s, vitesse incohérente > 160 km/h) à calibrer et non règles de paie.
4. Calculer la distance sur segments acceptés par formule haversine / géodésie WGS84 ou PostGIS geography ; éliminer jitter à l'arrêt selon tests de terrain. Ne pas interpoler sur de longs gaps comme si la mesure était réelle.
5. Afficher distance mesurée, couverture et indicateur qualité. La distance cartographique estimée, si option autorisée, reste distincte de la mesure GPS.
6. Associer visite de destination quand IN confirmé. Marquer trajet incomplete ou à vérifier si manque de données ; soumettre correction motivée (ex. kilométrage documenté).
7. RP approuve la valeur admissible selon règles Umanico, notamment trajets personnels ou covoiturage. Le GPS ne décide pas du paiement.

Fréquence initiale expérimentale : 10 à 20 secondes en mouvement avec seuil de distance 15–30 m, adaptation et arrêt dès arrivée. Tester téléphone verrouillé, autorisation refusée, batterie faible, réseau absent, app tuée, tunnels et stationnement. Le prototype peut traiter les échantillons sur appareil et transmettre distance/qualité ; si des traces brutes sont requises pour vérification, limiter leur accès au RP habilité, chiffrer et appliquer conservation courte à valider. Aucune carte de localisation des travailleurs en continu pour leurs collègues.

### 14.4 Calcul des indemnités et frais

```text
distance_admissible_m = somme(trips.approved_m de la période)
remboursement_km_cents = arrondi_validé(distance_admissible_m / 1000 × taux_CAD_par_km × 100)
frais_approuvés_cents = somme(declarations_approuvees non déjà remboursées)
```

En présence de taux successifs, calculer par sous-période politique avant agrégation selon règle d'arrondi convenue. Pas de taux de production par défaut. Cas fictif : 17 km × 0,60 CAD/km = 10,20 CAD. Préserver measured_m et approved_m séparément. N'utiliser aucun algorithme de reconnaissance de fraude comme décision automatique.

### 14.5 Feuilles de temps et export

Projection journalière et hebdomadaire/période configurable à partir des événements effectifs, corrections approuvées, règles appliquées et versions de politique. Lors de la validation RP, figer un snapshot : source IDs/révisions, durée brute, pause déclarée/retenue, net estimé ou validé, périodes, distances, taux, frais et anomalies résolues. Stocker le hash de données et export. La génération CSV/XLSX est un job qui lit ce snapshot, jamais les valeurs mutables courantes. Protéger cellules contre injection de formules Excel (=, +, -, @ notamment dans textes libres) et distinguer colonnes nombres/textes.

Colonnes proposées : employee_external_id, period_start, period_end, timesheet_revision_id, worked_minutes, approved_distance_m, mileage_amount_cents, parking_amount_cents, currency, flags, validation_at. Les identifiants et unités exactes seront définis avec le responsable de la paie. Un export ne signifie pas paiement confirmé. Correction via révision et différence à régulariser ; ne pas écraser version initiale ni doubler un remboursement.

## 15. Intelligence artificielle et intégrations futures

### 15.1 Architecture P2

Créer des interfaces Provider indépendantes et traitements asynchrones. Les modèles n'accèdent pas directement à la base ni aux outils de mutation ; passer par lectures filtrées et propositions structurées. Contrats : input sources autorisées, model_version, output, confidence, références, limitations, review_status et auteur de validation. Aucun envoi de photos ou reçus à un fournisseur IA externe sans contrat, autorisation et évaluation.

- **OCR tickets** : Google Document AI ou moteur PaddleOCR évalué ; extraction date, montant, fournisseur, confiance ; confirmation humaine ; images non utilisées pour entraînement par défaut.
- **Vision** : commencer par contrôle de flou, objets visibles et classification sur jeu d'images autorisé. Ensuite YOLO ou autre modèle spécialisé avec catalogue/planogrammes autorisés ; vérifier licence exacte et compatibilité commerciale. Mesurer précision/recall par catégorie, erreurs par magasin et éclairage. Pas de connaissance des stocks cachés ou des dates non visibles.
- **Estimation charge** : confirmer unités Dlv.Cube et #SKU, collecter données pertinentes et présence/attente ; baseline régression, XGBoost seulement si amélioration démontrée. Split temporel et par magasin, prévention fuite de cible, MAE et incertitude.
- **Optimisation** : OR-Tools (VRP/contraintes), disponibilités, distances, mentorat, ordre et ressources ; pas d'heure de merchandising imposée. Planning candidat isolé en brouillon, décision finale SE. Ne pas déduire automatiquement les performances individuelles.
- **Assistant** : Google ADK/LLM via adaptateurs facultatifs, citations des enregistrements, outils read-only respectant les droits. Filtrer les injections d'instructions dans messages/fichiers, éviter exécution arbitraire et montrer limites.

### 15.2 Intégrations externes

L'Alpha List et le planning XLSX constituent un pont initial. Aucun accès API aux systèmes Coca-Cola, TripLog, WhatsApp ou paie n'est supposé ; pas de scraping ni récupération de comptes privés. Chaque future intégration exige autorisation, sandbox, documentation, mapping, idempotence, rapprochement, secrets dédiés et mode dégradé.

Google Maps Platform ou fournisseur équivalent pourra fournir géocodage/cartographie ou distances estimées pour l'optimisation après étude des coûts et politiques ; ne pas confondre distance recommandée et GPS enregistré. Stripe ou système de facturation SaaS P2 pour abonnements seulement, pas paie des travailleurs.

## 16. Organisation du dépôt et environnement local

Monorepo GitHub proposé, privé avant diffusion, avec un environnement Windows/WSL2 ou Linux. Séparer les packages TypeScript à l'aide de pnpm workspaces et le Python via uv/pyproject.toml. Versions verrouillées avec lockfiles ; utiliser Node LTS compatible Expo/Next.js vérifié au démarrage.

```text
merchgo-technologies/
  README.md
  .env.example
  .gitignore
  .github/workflows/
    ci.yml
    staging.yml
    production.yml
  docs/
    project.md
    functional-spec.md
    technical-spec.md
    adr/
    data-model/
    openapi/
  apps/
    web/
      app/
      features/
      components/
      lib/
      tests/
    mobile/
      app/
      features/
      sync/
      location/
      local-db/
      tests/
  packages/
    api-client/
    ui-contracts/
    shared-validation/
  backend/
    pyproject.toml
    uv.lock
    alembic.ini
    migrations/
    src/merchgo/
      main.py
      config.py
      core/
      modules/
        identity/
        retail/
        imports/
        logistics/
        services/
        availability/
        scheduling/
        visits/
        communication/
        media/
        incidents/
        quality/
        timekeeping/
        mileage/
        expenses/
        payroll_prep/
        training/
        reporting/
        intelligence/
        saas/
      worker/
    tests/
      unit/
      integration/
      security/
      contract/
  supabase/                  # config locale; migrations métier pilotées par Alembic
  fixtures/synthetic/
  infra/
    docker/
    terraform/
  scripts/
    seed_local.py
    generate_api_types.sh
  docker-compose.yml
  pnpm-workspace.yaml
  pnpm-lock.yaml
```

Ce dépôt n'a pas encore été créé ; l'arborescence décrit la cible. Workflow Git : main protégée, branches feat/EF-PLN-03-visit-order ou fix/REC-08-incident-history, PR courtes, revue de migration, tests obligatoires, tags de version. Issues rattachées aux IDs EF/ENF et scénario REC.

### 16.1 Environnement développeur

- Installer Git, Docker Desktop/WSL2, Python et uv, Node/pnpm, Supabase CLI, Expo/EAS selon plateformes.
- Services locaux : Supabase local (Auth, DB, Storage), FastAPI et web ; téléphone via réseau local sécurisé ou environnement de test. Le conteneur PG seul ne reproduit pas Auth/Storage/RLS Realtime.
- Bootstrap cible : démarrer Supabase local ; configurer env de test ; appliquer migrations versionnées ; seed synthétique ; lancer API, web, application mobile ; vérifier OpenAPI et tests.
- Les commandes exactes seront écrites et testées dans le README du dépôt initialisé. Ne pas lancer directement des migrations de développement sur le projet cloud.
- Variables d'environnement : API_BASE_URL, SUPABASE_URL, SUPABASE_PUBLISHABLE_KEY (public si restrictions), DATABASE_URL_RUNTIME, DATABASE_URL_MIGRATOR (CI dédiée), STORAGE_SERVER_SECRET, GCP_PROJECT_ID, QUEUE_NAME, APP_ENV. Les secrets ne portent jamais le préfixe NEXT_PUBLIC_ ou EXPO_PUBLIC_. Utiliser .env.example avec placeholders et .gitignore pour fichiers réels.

## 17. Infrastructure, CI/CD et migrations

### 17.1 Environnements

| Environnement | Usage | Données / accès |
|---|---|---|
| local | Développement et tests | Synthétiques ; services locaux |
| CI | Tests PR, migration from scratch | Éphémère ; jeux synthétiques |
| staging | Démonstration et test intégration | Projet Supabase et GCP séparés ; données synthétiques |
| pilot/production | Utilisateurs autorisés seulement | Accès contrôlés, contrats et validation préalable |

Déployer trois images/services Cloud Run : web public authentifié, API accessible en HTTPS avec authentification applicative, worker privé IAM. Port /healthz pour vie et /readyz limité à dépendances indispensables sans informations sensibles. Utiliser Secret Manager, accounts de service par composant, Artifact Registry, budgets/alertes et limites max instances. Infrastructure décrite avec Terraform au moment de l'initialisation (éviter console non reproductible).

### 17.2 Connexions à Supabase

Cloud Run scale horizontalement : chaque instance peut ouvrir plusieurs connexions. Pooler transactionnel Supabase compatible avec connexion courte ; configurer psycopg/SQLAlchemy pour désactiver préparation automatique si pooler choisi ne la supporte pas (par exemple psycopg prepare_threshold=None), SSL avec validation appropriée, timeout et taille de pool bornée. [S8] Éviter état de session persistant ; contexte d'identité local à transaction. Pour migrations, utiliser connexion directe/session validée avec rôle dédié (pas un pooler transactionnel si DDL/session nécessaires). Tester connexion réseau IPv4/IPv6 et région, et le budget total de connexions.

### 17.3 Pipeline CI/CD

```mermaid
flowchart LR
  C[Commit / Pull Request] --> Q[Lint + types + secrets + dépendances]
  Q --> U[Tests unitaires]
  U --> I[Migration DB vide + intégration + RLS]
  I --> O[OpenAPI diff + client TS]
  O --> E[Web E2E + build mobile test]
  E --> B[Images immuables + scan]
  B --> S[Staging + smoke tests]
  S --> A{Approbation manuelle}
  A -->|OK| M[Migration production contrôlée]
  M --> D[Déploiement progressif]
  D --> V[Tests fumée + monitoring]
  V -->|Incident| R[Rollback compatible / correction]
```

Workload Identity Federation pour GitHub Actions ; droits minimaux. Build artefacts reproductibles, image tag SHA/digest, SBOM et scan dépendances/conteneurs. Tests et build obligatoires avant merge. Publication mobile via EAS build interne puis distribution approuvée ; les changements natifs requièrent build compatible, validation iOS/Android.

Migrations Alembic + SQL dans un seul historique : inclure tables, policies, fonctions, index et dépendances. Supabase CLI pour services locaux/configuration, ne pas exécuter une chaîne parallèle concurrente de migrations métier. Tester upgrade sur DB vide et copie synthétique d'un schéma précédent. Stratégie expand/contract : ajouter champs/index, déployer code compatible, migrer par lots, supprimer ancien champ après période de compatibilité. Migration exécutée une fois avant bascule applicative avec verrou d'exécution ; pas au démarrage de chaque instance. Sauvegarde et procédure de restauration testées ; rollback applicatif seulement si schéma compatible, sinon correction forward. Aucune restauration de production qui écrase des heures nouvellement enregistrées sans réconciliation.

## 18. Sécurité, confidentialité et exploitation

### 18.1 Menaces et contre-mesures

| Menace | Contrôle technique proposé |
|---|---|
| Accès horizontal (IDOR) | RLS, vérification scope/FK composites, tests par ID direct, refus par défaut |
| Clé exposée dans mobile/web/CI | Secret Manager, scopes minimaux, scan, rotation, clés serveur non embarquées |
| Accès après départ d'employé | Révocation, contrôles dynamiques, TTL URL, cache minimal |
| Fichier malveillant | Taille/type/décodage/scan, quarantaine, pas d'exécution macros, limites ZIP |
| XSS / injection | Échapper rendu des messages, CSP, SQL paramétré, validation stricte, CSRF adapté |
| Double requête / race condition | Idempotence, transactions, unique partiel, version optimiste et verrou |
| Fuite par logs/exports/notifications | Redaction, export scoped, push générique, interdiction logs token/GPS/reçus |
| Panne ou réseau faible | Outbox local et serveur, backups, retry, alertes, réconciliation |
| GPS abusif ou imprécis | Fenêtre professionnelle explicite, arrêt visible, qualité mesure, validation et rétention limitée |
| Abus administrateur support | Accès temporaire audité, aucun accès global par défaut, séparation de fonctions |

### 18.2 Confidentialité et gouvernance

Avant tout pilote réel : déterminer finalité, responsabilités interentreprises, consentement ou autre fondement applicable à valider, collecte minimale, durée de conservation, région, transferts, droits de consultation/correction, et procédures incidents. Faire valider les obligations applicables au Québec, y compris Loi 25, par les responsables compétents ; le document n'est pas un avis juridique ni une certification. Les régions GCP/Supabase et les garanties d'hébergement sont à confirmer avant acquisition de ressources. Choisir les régions compatibles avec obligations contractuelles et latence, sans prétendre que les données sont exclusivement au Canada avant validation.

Conserver règles d'accès distinctes pour photos, messages, feuilles, trajets GPS, justificatifs, logs et fichiers importés. Les données brutes GPS et justificatifs n'ont pas nécessairement la même durée de conservation. Paramètres de rétention approuvés avant pilote, purge contrôlée et journalisée, exception pour demandes/dossiers en cours. Développement uniquement sur fichiers synthétiques ; aucune exploitation des pièces internes déjà reçues pour entraîner des modèles, sans autorisation.

### 18.3 Observabilité et exploitation

- Logs structurés correlation_id, event_id, scope pseudonymisé, route API, status, latency, version, erreur redacted. Pas de JWT, mot de passe, adresse privée ou montant individuel dans logs techniques.
- Métriques : p50/p95 latency, taux 4xx/5xx, connexions DB, durée import, outbox lag, failed jobs, sync conflicts, photos en attente, notification provider_error, traces GPS incomplètes. Éviter métriques par identité individuelle.
- Alertes : erreur persistante upload/sync, retard outbox, saturation DB, échecs export, job orphelin, incidents d'accès. Runbook : trier, vérifier impact, conserver preuves autorisées, communiquer aux responsables, remédier et effectuer postmortem.
- Sauvegarder DB et fichiers, vérifier que la stratégie Storage couvre les objets (ne pas supposer qu'un backup DB couvre les médias). Restaurer en environnement isolé, comparer nombre/empreintes de fichiers, états de feuilles et audit.
- Cibles initiales à négocier : RPO 24h et RTO 4h pour pilote (améliorer avant usage paie critique, selon exigences). Tester restauration et définir seuils contractuels ; ces cibles ne sont pas des garanties.

## 19. Stratégie de tests et traçabilité

### 19.1 Pyramide de tests

| Niveau | Outil | Vérification |
|---|---|---|
| Unitaire | Pytest, Vitest | Fonctions de règles et transitions, calculs, parsing, reducers sync |
| Intégration | Pytest + PostgreSQL/Supabase local | SQL réel, transaction, RLS, storage policy, job idempotent, migrations |
| Contrat | OpenAPI snapshot/diff, test client TS | Types, erreurs, compatibilité mobile/web |
| UI web | Playwright | Publier planning, import preview, OVER, correction, RP |
| UI mobile | Maestro ou équivalent + appareils | Navigation, IN/OUT, offline, permissions, caméra, GPS |
| Sécurité | Tests d'accès négatifs + scans | Cross-tenant, IDOR, exports, fichiers, révocation, Realtime |
| Charge | k6 | Lecture planning simultanée, sync après coupure, upload/initiation, import et export |
| Recette métier | Fixtures synthétiques + pilote autorisé | REC-01 à 20, comparaison avec méthodes existantes |

### 19.2 Matrice de traçabilité des scénarios

| Scénario fonctionnel | Composants / contrôles à tester |
|---|---|
| REC-01 | identity, memberships, scope_grants, RLS API et DB |
| REC-02 | imports/planning, staging, parser blocs/OVER/congés, réimport |
| REC-03 | logistics, plusieurs livraisons, heures source distinctes |
| REC-04 | services, demande OVER, publish, notification |
| REC-05 | scheduling, affectations many-to-many, rang individuel et snapshot |
| REC-06 | availability, exceptions, motif privé, avertissement |
| REC-07 | visits/media, IN/OUT individuels, galerie collective |
| REC-08 | incidents, versionnement, interruption/reprise et historique |
| REC-09 | sync, version obsolète, accusés explicites |
| REC-10 | offline/outbox locale, retry des fichiers, idempotence |
| REC-11 | quality, photo originale, anomalie distincte |
| REC-12 | timekeeping, pause et calcul, double comptage interdit |
| REC-13 | mileage, filtres trajets, 17 km, domicile exclu |
| REC-14 | GPS interrompu, correction et audit |
| REC-15 | expenses, doublons, accès ticket et validation |
| REC-16 | payroll_prep, snapshot/export/régularisation |
| REC-17 | training, disponibilité, parcours commun validé |
| REC-18 | pointage incomplet, correction et export filtré |
| REC-19 | API/RLS/Storage/exports, accès direct et URL privée |
| REC-20 | IA P2, données invalides, validation humaine |

Associer chaque nouvelle PR aux IDs EF- et RM- concernés. Les 109 exigences ont une couverture de conception par module dans §4 ; le lien unitaire exigence → fichiers de test sera maintenu dans une matrice de recette lors de l'implémentation, aucun test produit n'est déclaré réussi ici.

### 19.3 Cas limites obligatoires

Deux SE publient simultanément ; IN envoyé deux fois ; OUT reçu avant IN ; mobile déconnecté pendant réaffectation ; magasin réaffecté à autre route ; utilisateur désactivé avec jeton encore valide ; téléchargement reçu non autorisé ; Excel dupliqué ; trajet actif lors arrêt app ; heures sur changement DST ; frais corrigés après export. Les tests des autorisations négatives sont bloquants même si les tests fonctionnels positifs réussissent.

## 20. Performance, capacité et coûts

### 20.1 Hypothèses dimensionnement (non effectif réel)

| Paramètre | Pilote de test | Test de croissance synthétique |
|---|---:|---:|
| Marchandiseurs actifs | 10 | 250 |
| Magasins visités/personne/jour | 3 | 3 |
| Photos/personne/magasin | 8 | 8 |
| Visites individuelles/jour | 30 | 750 |
| Photos/jour | 240 | 6 000 |
| Stockage photos à 1,5 MB/photo | 360 MB/jour | 9 GB/jour |
| Stockage photos sur 22 jours ouvrés | 7,92 GB | 198 GB |

Volumes volontairement illustratifs, sans déduplication, miniatures, copies de sauvegarde ni egress. Le nombre de photos par visite est une hypothèse, non une règle de travail. Le pilote peut avoir des volumes très différents.

Cibles techniques proposées : planning visible en moins de 3 s sur réseau stable, API lecture p95 < 500 ms hors latence client, écriture métier p95 < 1 s hors uploads et jobs, test 25 connexions simultanées pilote puis 100 en croissance. Mesurer froid/chaud, région DB et contention ; ajuster après référence. En cas de chute réseau, objectif de reprise sans perte d'événements, pas de garantie de disponibilité hors réseau.

### 20.2 Maîtrise des ressources

Commencer petit : limites max instances API/worker, concurrence par conteneur à mesurer, pool borné, quotas upload, tâches rate-limitées, pagination, images compressées et TTL approuvés. Exemple de configuration exploratoire : API concurrence 20, max 5 instances, pool applicatif 5 connexions sans overflow ; au plus 25 connexions API, plus worker, web et tâches système. Vérifier limites fournisseur et ajuster avant pilote ; pooling ne rend pas la DB infinie.

Coûts à suivre : base managée et sauvegardes, stockage/egress photos, compute web/API/worker, notifications, builds EAS, cartes/API, OCR et logs. Budget réel dépendra de région, plan et volume ; pas de prix fournisseur ni engagement financier dans ce cahier. Utiliser budgets et alertes mais aussi limites techniques (les alertes seules ne plafonnent pas les dépenses). Préparer estimations à partir de devis actualisés avant souscription.

## 21. Déploiement progressif, risques et décisions ouvertes

| Lot | Livrable technique | Critère avant bascule |
|---|---|---|
| L0 | Prototype RLS multi-tenant, import synthétique, spike GPS, ADR et politique de données | Validation des hypothèses à haut risque ; aucun fichier réel utilisé |
| L1 | Repo, CI, Auth, migrations, scopes, rôles, référentiel | REC-01/19 et tests sécurité négatifs |
| L2 | Import, services, disponibilités, planning versionné, OpenAPI, interface SE | REC-02 à 06 |
| L3 | Mobile offline, IN/OUT, upload, communication, anomalies, incidents et dashboards | REC-07 à 11 ; pilote P0 en parallèle des outils existants |
| L4 | Sessions, pauses, GPS, frais, feuilles, export, formation | REC-12 à 18 ; rapprochement TripLog/paie, tests appareils réels, validation RP |
| L5 | OCR/IA, optimisation, intégrations, abonnements | Données et licences autorisées, évaluation, REC-20 |

### 21.1 Risques et sprint de réduction

| Risque | Mesure / preuve attendue |
|---|---|
| Isolation multi-tenant trop complexe | Mettre en place modèle de portées et deux organisations synthétiques dès L0, test query directe et médias |
| Import de format irrégulier | Fixtures en blocs/fusions, mapping manuel et historique ; ne pas automatiser sans exemples autorisés |
| GPS peu fiable en arrière-plan | Spike natif précoce (Android/iOS) ; alternative correction manuelle validée ; TripLog reste jusqu'à comparaison |
| Perte d'événements hors connexion | Simuler kill/restart, réseau intermittent, conflit version et retry ; file durable |
| Calcul paie erroné | Réglementation/politiques validées par Umanico, snapshot et rapprochement ; pas de paie autonome |
| Dérive coûts stockage/compute | Compression, budgets, quotas, mesure ; limites non destructives |
| Adoption et intégration | Pilote réversible, outils actuels maintenus et import Excel en transition |

### 21.2 Décisions nécessaires avant production

- Q-01/Q-10/Q-13 : responsabilités des organisations, accès et confidentialité, conservation, géographie de l'hébergement, politique de sécurité et relation contractuelle.
- Q-02 à Q-05 : codes disponibilité, schéma Alpha List, IDs exacts, règles d'affectation et services mixtes.
- Q-06 à Q-09 : pauses, attente, taux, politique GPS, périodes de paie, export et traitement de frais.
- Q-11/Q-12 : preuves photo, droits de correction, mentorat.
- Q-14/Q-15 : compte facturable, migration et périmètre du pilote.
- Fixer versions, licence des bibliothèques et plans cloud, limites de service, stratégie encryption mobile et tests de récupération des données avant ouverture de production.

Aucun développement, test de sécurité, accès à une infrastructure partenaire, déploiement ou partenariat effectif n'est revendiqué. Le document propose une architecture implémentable et des conditions de validation ; les contrats métiers, limites fournisseurs et schéma physique détaillé devront être finalisés.

## 22. Références techniques

Les documents de référence officiels suivants ont été consultés pour vérifier les contraintes techniques, et non pour justifier des pratiques de Coca-Cola ou Umanico. Les services peuvent évoluer ; confirmer les versions et paramètres lors de l'implémentation.

| ID | Document officiel | Utilisation |
|---|---|---|
| S1 | [Supabase — JSON Web Tokens](https://supabase.com/docs/guides/auth/jwts) | Vérification JWT/JWKS et clés asymétriques |
| S2 | [Supabase — Securing your data](https://supabase.com/docs/guides/database/secure-data) | RLS, Data API, séparation des clés |
| S3 | [Supabase Storage — URL signing keys](https://supabase.com/docs/guides/storage/security/signing-keys) | URLs temporaires et révocation |
| S4 | [Supabase Realtime — Authorization](https://supabase.com/docs/guides/realtime/authorization) | Canaux privés et policies |
| S5 | [Google Cloud — Create Cloud Tasks tasks](https://docs.cloud.google.com/tasks/docs/create-tasks) | Tâches HTTP et identité OIDC |
| S6 | [Cloud Run — Container runtime contract](https://docs.cloud.google.com/run/docs/container-contract), [Request timeout](https://docs.cloud.google.com/run/docs/configuring/request-timeout) | Cycle de vie conteneur, traitements durables |
| S7 | [Expo — Location](https://docs.expo.dev/versions/latest/sdk/location/) | Permissions, arrière-plan, limites mobiles |
| S8 | [Supabase — Connecting to Postgres](https://supabase.com/docs/guides/database/connecting-to-postgres) | Pooler, préparation des requêtes et types de connexion |

**Documents internes :**
- MerchGo Technologies — Dossier de projet, v1.0.
- MerchGo Technologies — Cahier des charges fonctionnel, v1.0.

**Prochaine étape :** document de modélisation de la base de données (ERD complet, dictionnaire physique, SQL initial, clés, contraintes, RLS et données synthétiques), puis initialisation du dépôt et création des premiers tickets de développement en conservant les références EF/RM/ENF/REC.

**MerchGo Technologies — Centraliser. Automatiser. Optimiser.**
