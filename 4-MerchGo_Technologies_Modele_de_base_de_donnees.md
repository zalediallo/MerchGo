# MerchGo Technologies — Modèle de base de données

**Version :** 1.0 — 29 décembre 2026  
**Porteur :** Mohameth Ba, Mamadou Saliou Diallo  
**Statut :** proposition de conception à valider avant migrations et pilote  
**SGBD cible :** PostgreSQL (Supabase) ; API FastAPI ; médias dans Supabase Storage  
**Références internes :** dossier de projet v1.0, cahiers des charges fonctionnel et technique v1.0.

> Ce document définit les modèles conceptuel (MCD), logique (MLD) et physique cible (MPD), les relations, contraintes, règles d'accès, états, historiques et tests. Il ne constitue pas une migration exécutable complète. Les exemples SQL sont des patrons à intégrer et tester dans Alembic. Aucun environnement de production n'est créé. Umanico et Coca-Cola sont des partenaires envisagés, non des clients confirmés.

## 1. Périmètre et conventions

- **C — confirmé dans le récit du porteur :** fonctionnement actuel décrit, non audité indépendamment.
- **H — hypothèse :** volume de livraison influençant les effectifs, sens exact des indicateurs Alpha List, modalités contractuelles et de paie à confirmer.
- **P — proposition :** toutes les tables, cardinalités physiques, politiques d'accès, contraintes et technologies du présent modèle.
- **P0 :** socle, référentiels, planning, interventions, communication, photos, incidents, qualité et rapports opérationnels ; **P1 :** pointage, GPS, dépenses, paie, formation et rapports administratifs ; **P2 :** IA, intégrations et options SaaS avancées. Les fondations transversales P0 sont nécessaires aux phases ultérieures.
- Le modèle couvre une agence employeur, un client donneur d'ordre, leurs collaborations et équipes. Il ne présume pas de contrat conclu ni de transfert de responsabilité employeur à MerchGo.
- Hors périmètre initial : place de marché d'interventions, paie légale complète, paiement automatique, facturation opérationnelle des services aux magasins ; suivi GPS hors travail. La facturation de l'abonnement SaaS est distincte (P2).

## 2. Modèle conceptuel et principes de séparation

| Concept | Définition | Exemple fictif |
|---|---|---|
| Organisation | Agence, client ou opérateur SaaS | Agence A ; Client C |
| Partenariat | Mandat de collaboration agence–client | A fournit des marchandiseurs à C |
| Équipe | Périmètre opérationnel du partenariat | Équipe Montréal Est |
| Route commerciale | Portefeuille de magasins d'un représentant | R-EST-01 |
| Magasin | Point de vente référencé par le client | Magasin X |
| Livraison | Événement logistique indépendant du passage | D-001 à X |
| Service | Travail collectif pour un magasin et une date | OVER à X le 29 décembre |
| Affectation | Lien stable entre un service et un travailleur | A affecté à X |
| Version de planning | Instantané de la liste ordonnée par travailleur | V1 : X, Y, Z |
| Visite | Présence effective individuelle IN/OUT | A à X de 08:00 à 09:10 |
| Session | Pointage journalier individuel Punch In/Out | A de 08:00 à 16:30 |
| Trajet | Déplacement professionnel entre deux visites | A : X → Y |
| Feuille de temps | Agrégat administratif révisable d'une période | Semaine A |

**Intégrité sémantique :** une route commerciale n'est pas une tournée de livraison ni le parcours individuel ; la livraison ne fixe pas l'heure d'intervention ; OVER n'exige pas de livraison récente ; le nombre habituel de magasins (2–3) n'est pas une limite ; les données de paie sont individuelles, même quand le service est collectif. Un contrôle qualité n'est jamais un pointage.

### 2.1 MCD — organisations et référentiels

```mermaid
erDiagram
  ORGANIZATIONS ||--o{ MEMBERSHIPS : accueille
  USERS ||--o{ MEMBERSHIPS : detient
  ORGANIZATIONS ||--o{ PARTNERSHIPS : agence
  ORGANIZATIONS ||--o{ PARTNERSHIPS : client
  PARTNERSHIPS ||--o{ TEAMS : contient
  ORGANIZATIONS ||--o{ EMPLOYEES : emploie
  USERS ||--o{ EMPLOYEES : identifie
  TEAMS ||--o{ TEAM_MEMBERS : contient
  EMPLOYEES ||--o{ TEAM_MEMBERS : rejoint
  MEMBERSHIPS ||--o{ SCOPE_GRANTS : recoit
  ORGANIZATIONS ||--o{ COMMERCIAL_ROUTES : possede
  ORGANIZATIONS ||--o{ STORES : reference
  COMMERCIAL_ROUTES ||--o{ ROUTE_STORES : dessert
  STORES ||--o{ ROUTE_STORES : rattache
  COMMERCIAL_ROUTES ||--o{ ROUTE_RESPONSIBILITIES : mandate
  MEMBERSHIPS ||--o{ ROUTE_RESPONSIBILITIES : exerce
  TEAMS ||--o{ TEAM_ROUTES : exploite
  COMMERCIAL_ROUTES ||--o{ TEAM_ROUTES : couvre
```

### 2.2 MCD — planning / exécution

```mermaid
erDiagram
  STORES ||--o{ DELIVERIES : recoit
  STORES ||--o{ STORE_SERVICES : concerne
  TEAMS ||--o{ STORE_SERVICES : execute
  COMMERCIAL_ROUTES ||--o{ STORE_SERVICES : scope
  STORE_SERVICES ||--o{ SERVICE_REVISIONS : evolue
  SERVICE_REVISIONS ||--o{ SERVICE_DELIVERIES : inclut
  DELIVERIES ||--o{ SERVICE_DELIVERIES : reference
  SERVICE_REQUESTS }o--o| STORE_SERVICES : aboutit
  TEAMS ||--o{ DAILY_SCHEDULES : organise
  DAILY_SCHEDULES ||--o{ SCHEDULE_VERSIONS : versionne
  DAILY_SCHEDULES ||--o{ ASSIGNMENTS : contient
  STORE_SERVICES ||--o{ ASSIGNMENTS : necessite
  EMPLOYEES ||--o{ ASSIGNMENTS : recoit
  SCHEDULE_VERSIONS ||--o{ VERSION_ITEMS : ordonne
  ASSIGNMENTS ||--o{ VERSION_ITEMS : figure
  SERVICE_REVISIONS ||--o{ VERSION_ITEMS : fige
  VERSION_ITEMS ||--o{ STORE_VISITS : origine
  STORE_VISITS ||--o{ VISIT_EVENTS : journalise
  STORE_VISITS ||--o{ VISIT_PHOTOS : documente
```

### 2.3 MCD — suivi administratif

```mermaid
erDiagram
  EMPLOYEES ||--o{ WORK_SESSIONS : declare
  WORK_SESSIONS ||--o{ PUNCH_EVENTS : journalise
  WORK_SESSIONS ||--o{ DECLARED_BREAKS : contient
  WORK_SESSIONS o|--o{ STORE_VISITS : rattache
  WORK_SESSIONS ||--o{ TRIPS : contient
  STORE_VISITS ||--o{ TRIPS : depart
  STORE_VISITS o|--o{ TRIPS : destination
  TRIPS ||--o{ TRIP_SAMPLES : mesure
  EMPLOYEES ||--o{ EXPENSE_CLAIMS : soumet
  EXPENSE_CLAIMS ||--o{ EXPENSE_RECEIPTS : justifie
  PAYROLL_PERIODS ||--o{ TIMESHEETS : couvre
  EMPLOYEES ||--o{ TIMESHEETS : appartient
  TIMESHEETS ||--o{ TIMESHEET_REVISIONS : versionne
  TIMESHEET_REVISIONS ||--o{ TIMESHEET_LINES : fige
  PAYROLL_PERIODS ||--o{ PAYROLL_EXPORTS : regroupe
  PAYROLL_EXPORTS ||--o{ PAYROLL_EXPORT_ITEMS : contient
  TIMESHEET_REVISIONS ||--o{ PAYROLL_EXPORT_ITEMS : exporte
```

### 2.4 MCD — communication, qualité et formation

```mermaid
erDiagram
  TEAMS ||--o{ CONVERSATIONS : ouvre
  CONVERSATIONS ||--o{ MESSAGES : contient
  MESSAGES ||--o{ MESSAGE_ATTACHMENTS : joint
  MESSAGES ||--o{ READ_RECEIPTS : lecture
  FILE_ASSETS ||--o{ VISIT_PHOTOS : stocke
  VISIT_PHOTOS ||--o{ PHOTO_COMMENTS : commente
  STORE_SERVICES ||--o{ QUALITY_ISSUES : signale
  QUALITY_ISSUES ||--o{ QUALITY_EVIDENCE : documente
  VISIT_PHOTOS ||--o{ QUALITY_EVIDENCE : prouve
  STORE_SERVICES ||--o{ OPERATIONAL_INCIDENTS : perturbe
  OPERATIONAL_INCIDENTS ||--o{ INCIDENT_DECISIONS : decision
  EMPLOYEES ||--o{ TRAINING_ASSIGNMENTS : mentor
  EMPLOYEES ||--o{ TRAINING_ASSIGNMENTS : apprenant
  TRAINING_ASSIGNMENTS ||--o{ TRAINING_SESSIONS : suit
```

Dans ces diagrammes, `||` = exactement un, `o|` = zéro ou un, `o{` = zéro à plusieurs. Les schémas sont des vues complémentaires : les liens de portée, l'audit et certains rattachements facultatifs restent détaillés dans le dictionnaire. Une affectation peut apparaître dans plusieurs versions, mais une visite conserve la version d'origine. Le M:N travailleur–service se matérialise dans `assignments`.

## 3. MLD/MPD — dictionnaire des données

### 3.1 Convention physique

Toutes les tables ci-après se trouvent dans le schéma privé `merchgo`, sauf `auth.users` (géré par Supabase). Les noms SQL sont en anglais, snake_case. `users.id` référence `auth.users.id` ; on ne stocke jamais de mot de passe applicatif. Les entités sont identifiées par un `id uuid PRIMARY KEY DEFAULT gen_random_uuid()` **sauf** `users.id` (fourni par Auth). Toutes ont `created_at timestamptz NOT NULL DEFAULT now()` ; les projections mutables ont aussi `updated_at timestamptz NOT NULL DEFAULT now()` et `row_version bigint NOT NULL DEFAULT 1` (concurrence optimiste). Pour journaux et instantanés immuables, pas de mise à jour ordinaire. Ces champs communs ne sont pas répétés dans chaque liste.

Types abrégés : `uuid`, `text`, `bool` = boolean, `int` = integer, `bigint`, `numeric(p,s)`, `date`, `time`, `ts` = timestamptz, `jsonb`, `bytea`. Tous les champs listés sont **NOT NULL sauf suffixe `?`**. `→ table` désigne une clé étrangère sur `table.id` ; `→ table?` est facultative. Les références de portée sont contrôlées en plus de la FK simple. Les champs `state`, `kind`, `role`, `result` sont des `text` avec CHECK sur catalogue versionné ; pas de valeur libre. Les colonnes `*_minor` sont des cents CAD entiers, `*_m` mètres entiers, `*_s` secondes entières. Les dates métier sont locales et les instants UTC ; fuseau IANA stocké sur planning et session. Les références externes sont du texte pour conserver les zéros initiaux. Les montants ne sont pas flottants.

Chaque tableau ci-dessous donne la **structure logique cible**, non garanti DDL prêt à exécuter. Les `jsonb` sont réservés aux données brutes, instantanés et paramètres évolutifs à schéma contrôlé ; les relations requêtées sont normalisées. `UQ(...)` = unique, `CK(...)` = check, `FK` = clé étrangère, `EXCL` = exclusion temporelle, `IDX` = index, `TX` = invariant inter-tables transactionnel, `PRED` = index partiel. Sauf indication, FK `ON DELETE RESTRICT` ; déliaison et rétention suivent une procédure dédiée.

### 3.2 Identité, organisations et routes (M01–M02)

| Table / priorité | Rôle | Attributs spécifiques (type et FK) | Contraintes et règles |
|---|---|---|---|
| `organizations` — P0 | Organisations clientes, agences, opérateur. | `name` text; `kind` text; `state` text; `timezone` text; `external_code` text? | UQ(external_code) si fourni ; kind AGENCY/CLIENT/OPERATOR ; state ACTIVE/SUSPENDED/ARCHIVED. |
| `users` — P0 | Profil commun, séparé des identités Auth. | `id` uuid → auth.users; `display_name` text; `locale` text; `state` text | PK=id Auth ; aucun secret ; noms visibles via projections autorisées. |
| `memberships` — P0 | Rôles d'un utilisateur par organisation. | `user_id` uuid → users; `organization_id` uuid → organizations; `role` text; `state` text; `valid_from` ts; `valid_to` ts? | EXCL intervalles actifs pour utilisateur/org/rôle ; fin > début ; rôle compatible avec kind. |
| `partnerships` — P0 | Collaboration entre agence et client. | `agency_org_id` uuid → organizations; `client_org_id` uuid → organizations; `code` text; `state` text; `valid_from` ts; `valid_to` ts? | UQ(code) ; agency ≠ client ; TX types corrects ; autorisation contractuelle avant ACTIVE. |
| `teams` — P0 | Équipe sous un partenariat. | `partnership_id` uuid → partnerships; `code` text; `name` text; `state` text | UQ(partnership_id,code) ; UQ(id,partnership_id) pour FK composites. |
| `employees` — P0 | Fiche de travailleur rattachée à l'employeur. | `agency_org_id` uuid → organizations; `user_id` uuid → users; `external_employee_id` text?; `state` text; `hired_on` date?; `ended_on` date? | UQ(agency_org_id,user_id) ; UQ(agency_org_id,external_employee_id) si fourni ; pas de salaire requis. |
| `team_members` — P0 | Rattachement historique travailleur–équipe. | `team_id` uuid → teams; `employee_id` uuid → employees; `valid_from` ts; `valid_to` ts?; `state` text | EXCL périodes actives même paire ; TX agence employeur = agence partenariat. |
| `scope_grants` — P0 | Mandat de portée explicite pour un membership. | `membership_id` uuid → memberships; `partnership_id` uuid → partnerships; `team_id` uuid → teams?; `route_id` uuid → commercial_routes?; `store_id` uuid → stores?; `capability` text; `valid_from` ts; `valid_to` ts?; `revoked_at` ts? | Une portée parmi team/route/store ou partenariat seul ; TX appartenance, rôle, période ; pas de wildcard global implicite. |
| `commercial_routes` — P0 | Route commerciale d'un client. | `client_org_id` uuid → organizations; `external_route_id` text; `name` text; `state` text | UQ(client_org_id,external_route_id). |
| `stores` — P0 | Référentiel des magasins du client. | `client_org_id` uuid → organizations; `external_store_id` text; `name` text; `banner` text?; `address_line` text; `city` text; `province` text; `postal_code` text?; `country_code` text; `lat` numeric(9,6)?; `lon` numeric(9,6)?; `instructions` text?; `state` text | UQ(client_org_id,external_store_id) ; coordonnées ensemble et bornées ; magasin commun entre équipes du même client mais droits limités. |
| `route_stores` — P0 | Association datée route–magasin. | `route_id` uuid → commercial_routes; `store_id` uuid → stores; `valid_from` date; `valid_to` date? | EXCL même paire et période ; TX même client ; plusieurs routes simultanées seulement si validées. |
| `route_responsibilities` — P0 | Représentant et Sales Executive mandatés sur route. | `route_id` uuid → commercial_routes; `membership_id` uuid → memberships; `valid_from` ts; `valid_to` ts? | TX membership du client et rôle REP/SE ; EXCL même paire et période ; n'accorde rien sans scope_grant. |
| `team_routes` — P0 | Association équipe–route. | `team_id` uuid → teams; `route_id` uuid → commercial_routes; `valid_from` date; `valid_to` date? | EXCL périodes même paire ; TX client de la route = client partenariat. |

### 3.3 Fichiers, import et logistique (M03/M09)

| Table / priorité | Rôle | Attributs spécifiques (type et FK) | Contraintes et règles |
|---|---|---|---|
| `file_assets` — P0 | Métadonnées privées des objets stockage. | `owner_org_id` uuid → organizations; `partnership_id` uuid → partnerships?; `uploaded_by` uuid → users; `purpose` text; `bucket` text; `object_key` text; `mime_type` text; `size_bytes` bigint; `sha256` text?; `state` text; `captured_at` ts?; `retention_class` text | UQ(bucket,object_key) ; taille >=0 ; READY après contrôle ; purpose fixe domaine d'accès ; aucun URL public. |
| `upload_intents` — P0 | Autorisation d'upload à durée limitée. | `file_asset_id` uuid → file_assets; `actor_id` uuid → users; `expires_at` ts; `state` text; `max_bytes` bigint; `expected_mime` text | TX même acteur et portée ; expiration ; finalisation idempotente ; pas de jeton signé persistant. |
| `import_batches` — P0 | Fichier source et cycle de validation. | `owner_org_id` uuid → organizations; `team_id` uuid → teams?; `file_asset_id` uuid → file_assets; `imported_by` uuid → users; `source_kind` text; `source_date` date?; `mapping_version` text; `source_sha256` text; `state` text; `validated_at` ts?; `applied_at` ts? | UQ(owner_org_id,source_kind,source_sha256,mapping_version) ; propriétaire client autorisé ; appliquer par transaction et conserver rapport. |
| `staging_rows` — P0 | Lignes brutes importées, sans écraser la source. | `import_batch_id` uuid → import_batches; `sheet_name` text; `row_number` int; `cell_block` text; `raw_data` jsonb; `normalized_data` jsonb?; `row_key` text?; `state` text; `issues` jsonb | UQ(batch,sheet_name,row_number,cell_block) ; raw immuable ; IDX(batch,state) ; ligne ambiguë non appliquée. |
| `deliveries` — P0 | Livraison logistique, séparée des versions d'observation. | `client_org_id` uuid → organizations; `store_id` uuid → stores; `source_system` text; `source_key` text; `business_date` date; `source_tour_id` text?; `state` text | UQ(client_org_id,source_system,source_key) ; TX même client ; clé stable validée, sinon rapprochement humain. |
| `delivery_observations` — P0 | Historique des horaires/volumes de plusieurs sources. | `delivery_id` uuid → deliveries; `staging_row_id` uuid → staging_rows?; `source_kind` text; `observed_at` ts; `planned_arrival_at` ts?; `actual_arrival_at` ts?; `cases_count` int?; `pallets_count` numeric(12,3)?; `raw_cube` text?; `raw_sku` text?; `reported_state` text?; `raw_data` jsonb | UQ(staging_row_id,delivery_id) si fourni ; volumes >=0 ; cube et SKU bruts tant que sens non confirmé ; pas de fusion arbitraire. |

### 3.4 Demandes, services et disponibilités (M04–M05)

| Table / priorité | Rôle | Attributs spécifiques (type et FK) | Contraintes et règles |
|---|---|---|---|
| `service_requests` — P0 | Besoin OVER transmis par REP. | `team_id` uuid → teams; `route_id` uuid → commercial_routes; `store_id` uuid → stores; `requested_by` uuid → memberships; `requested_date` date; `description` text; `state` text; `service_id` uuid → store_services? | TX REP mandaté ; service éventuel même équipe/route/magasin, OVER ; service lié obligatoire pour PLANIFIEE/CLOTUREE selon décision ; aucun besoin de livraison. |
| `service_request_decisions` — P0 | Historique des décisions SE sur demandes. | `request_id` uuid → service_requests; `decided_by` uuid → memberships; `decision` text; `reason` text?; `effective_date` date? | Append-only ; TX SE mandaté ; report/refus motivé. |
| `store_services` — P0 | Identité stable d'un service collectif. | `team_id` uuid → teams; `route_id` uuid → commercial_routes; `store_id` uuid → stores; `business_date` date; `kind` text; `state` text; `created_by` uuid → users; `correction_of_service_id` uuid → store_services? | kind DELIVERY/OVER ; plusieurs services même magasin/date possibles ; UQ(id,team_id,store_id,business_date) ; route/magasin/type/date stables après publication ; TX route liée à équipe et magasin à la date, lien correctif même périmètre et sans cycle. |
| `service_revisions` — P0 | Consignes et contexte opérationnel gelés. | `service_id` uuid → store_services; `revision_no` int; `instructions` text?; `requested_workers` int?; `logistics_note` text?; `author_id` uuid → users; `reason` text? | UQ(service_id,revision_no) ; >0 ; requested_workers >0 si fourni ; historique immuable une fois référencé par version publiée. |
| `service_deliveries` — P0 | Livraison(s) associées à une révision DELIVERY. | `service_revision_id` uuid → service_revisions; `delivery_id` uuid → deliveries; `observation_id` uuid → delivery_observations? | UQ(service_revision_id,delivery_id) ; TX même magasin/client ; observation de livraison ; interdit pour OVER ; date différente seulement décision motivée. |
| `weekly_patterns` — P0 | Jour de disponibilité habituel convenu. | `employee_id` uuid → employees; `weekday` int; `is_available` bool; `window_start` time?; `window_end` time?; `valid_from` date; `valid_to` date? | weekday 1–7 ; plages toutes deux présentes ou absentes ; EXCL même employee/weekday/période ; horaire non imposé au service. |
| `unavailability_requests` — P0 | Exception de disponibilité ; motif séparé. | `employee_id` uuid → employees; `starts_at` ts; `ends_at` ts; `submitted_at` ts; `state` text; `decided_by` uuid → users?; `decided_at` ts? | CK fin > début ; retard <7 jours signalé selon règle validée, pas rejet automatique ; aucun détail privé dans projection SE. |
| `unavailability_private_notes` — P0 | Motif privé RH d'une indisponibilité. | `request_id` uuid → unavailability_requests; `note` text; `author_id` uuid → users | UQ(request_id) ; accès employé et RH habilité uniquement. |

### 3.5 Planning et interventions (M06–M07)

| Table / priorité | Rôle | Attributs spécifiques (type et FK) | Contraintes et règles |
|---|---|---|---|
| `daily_schedules` — P0 | Agrégat planning équipe/date. | `team_id` uuid → teams; `business_date` date; `timezone` text; `current_published_version_id` uuid → schedule_versions? | UQ(team_id,business_date) ; FK composite(current_version,id) → schedule_versions(id,schedule_id) ; TX pointeur sur publiée courante. |
| `schedule_versions` — P0 | Instantané de planning publié ou brouillon. | `schedule_id` uuid → daily_schedules; `version_no` int; `state` text; `author_id` uuid → users; `reason` text?; `published_at` ts?; `supersedes_id` uuid → schedule_versions? | UQ(schedule_id,version_no) ; UQ(id,schedule_id) ; un seul PUBLISHED par schedule ; TX supersedes même schedule ; contenu publié immuable, état remplacé permis. |
| `assignments` — P0 | Identité stable de l'affectation MAR–service. | `schedule_id` uuid → daily_schedules; `employee_id` uuid → employees; `service_id` uuid → store_services; `state` text; `assigned_by` uuid → users | UQ(schedule_id,employee_id,service_id) ; TX équipe/date identiques, rattachement admissible ; retirée sans suppression ; nouvelle personne = nouvel ID. |
| `version_items` — P0 | Ordre individuel et service figé dans chaque version. | `version_id` uuid → schedule_versions; `assignment_id` uuid → assignments; `employee_id` uuid → employees; `service_revision_id` uuid → service_revisions; `visit_order` int; `instruction_override` text? | UQ(version_id,assignment_id) ; UQ(version_id,employee_id,visit_order) ; rang >0 ; TX même schedule, employee, service ; aucun plafond 3. |
| `store_visits` — P0 | Visite effective d'une personne (projection des événements). | `source_item_id` uuid → version_items; `assignment_id` uuid → assignments; `employee_id` uuid → employees; `work_session_id` uuid → work_sessions?; `in_at` ts; `out_at` ts?; `state` text; `result` text?; `reason` text?; `review_required` bool | PRED unique employee_id où out_at NULL ; fin >= début ; TX source publiée et même affectation/personne ; session facultative P0 ; rattachement P1 contrôlé. |
| `visit_events` — P0 | Déclarations IN/OUT originales. | `visit_id` uuid → store_visits; `actor_id` uuid → users; `event_kind` text; `occurred_at` ts; `received_at` ts; `device_event_id` uuid; `device_id` text?; `payload` jsonb | UQ(actor_id,device_event_id) ; append-only ; heure déclarée/serveur conservées ; conflits en file dédiée. |
| `visit_corrections` — P0 | Corrections de visite traçables. | `visit_id` uuid → store_visits; `requested_by` uuid → users; `proposed_in` ts?; `proposed_out` ts?; `reason` text; `state` text; `decided_by` uuid → users?; `decided_at` ts? | TX approbation explicite ; conserver origine ; ne pas réécrire exports validés. |

### 3.6 Communication, photos, incidents et qualité (M08–M11)

| Table / priorité | Rôle | Attributs spécifiques (type et FK) | Contraintes et règles |
|---|---|---|---|
| `conversations` — P0 | Espace route ou magasin au sein d'une équipe. | `team_id` uuid → teams; `route_id` uuid → commercial_routes; `store_id` uuid → stores?; `kind` text; `state` text | kind ROUTE/STORE ; STORE exige store_id, ROUTE le laisse NULL ; unicité par team/route/kind/store avec deux index partiels ; accès déduit du mandat. |
| `messages` — P0 | Message ou annonce dans un espace. | `conversation_id` uuid → conversations; `author_id` uuid → users; `reply_to_id` uuid → messages?; `body` text?; `kind` text; `sent_at` ts; `received_at` ts; `client_message_id` uuid; `state` text | UQ(author_id,client_message_id) ; TX réponse même conversation ; texte ou pièce jointe ou type système ; retrait historisé. |
| `message_attachments` — P0 | Pièces jointes d'une conversation. | `message_id` uuid → messages; `file_asset_id` uuid → file_assets | UQ(message_id,file_asset_id) ; TX purpose COMMUNICATION, portée identique ; interdit tickets/paie/GPS. |
| `read_receipts` — P0 | Accusé de lecture explicitement reçu. | `message_id` uuid → messages; `reader_id` uuid → users; `read_at` ts | UQ(message_id,reader_id) ; TX autorisé ; pas de lecture inventée. |
| `notifications` — P0 | Notification durable par destinataire. | `recipient_id` uuid → users; `team_id` uuid → teams?; `kind` text; `source_event_id` uuid → outbox_events?; `target_ref` jsonb; `state` text; `delivered_at` ts?; `read_at` ts? | UQ(recipient_id,source_event_id,kind) si event ; payload opaque pour push ; vérifier droit au clic. |
| `visit_photos` — P0 | Photo rayon ou réserve liée à une visite et un auteur. | `visit_id` uuid → store_visits; `service_id` uuid → store_services; `author_id` uuid → users; `file_asset_id` uuid → file_assets; `category` text; `captured_at` ts; `received_at` ts; `state` text | UQ(file_asset_id) ; TX service dérivé de la visite, auteur habilité ; catégories SHELF/BACKROOM/OTHER/CORRECTION ; READY seulement si fichier validé. |
| `photo_comments` — P0 | Commentaires ciblés sur photo. | `photo_id` uuid → visit_photos; `author_id` uuid → users; `body` text; `reply_to_id` uuid → photo_comments? | TX réponse même photo, droits groupe ; commentaire distinct d'une anomalie. |
| `operational_incidents` — P0 | Livraison absente/retard, empêchement magasin. | `service_id` uuid → store_services; `visit_id` uuid → store_visits?; `reported_by` uuid → users; `incident_kind` text; `description` text; `state` text; `occurred_at` ts | TX visite éventuelle du même service ; pas de paie calculée depuis état incident. |
| `incident_decisions` — P0 | Consignes SE et liens de réaffectation. | `incident_id` uuid → operational_incidents; `decided_by` uuid → memberships; `decision_kind` text; `instruction` text; `target_service_id` uuid → store_services?; `schedule_version_id` uuid → schedule_versions? | Append-only ; TX SE mandaté, version cible même périmètre ; lien vers publication si changement, aucune suppression de visite. |
| `quality_issues` — P0 | Anomalie qualité indépendante de la visite. | `service_id` uuid → store_services; `opened_by` uuid → users; `source_photo_id` uuid → visit_photos?; `description` text; `state` text; `resolved_at` ts?; `resolved_by` uuid → users? | TX galerie du service ; rôle REP/SE ; pas de validation systématique ; correction et clôture tracées. |
| `quality_evidence` — P0 | Preuve originale ou corrective d'une anomalie. | `issue_id` uuid → quality_issues; `photo_id` uuid → visit_photos; `kind` text; `linked_by` uuid → users | UQ(issue_id,photo_id,kind) ; TX même service ou service correctif autorisé explicitement et audité. |
| `quality_events` — P0 | Historique des demandes de correction et réponses. | `issue_id` uuid → quality_issues; `actor_id` uuid → users; `action` text; `body` text?; `prior_state` text?; `next_state` text? | Append-only ; transitions autorisées ; réponses MAR sans droit de clôture implicite. |
| `annotations` — P2 | Annotation graphique sur photo. | `photo_id` uuid → visit_photos; `issue_id` uuid → quality_issues?; `author_id` uuid → users; `geometry` jsonb; `label` text? | Coordonnées normalisées, bornées ; original non modifié. |

### 3.7 Pointage, GPS et politiques (M12–M13)

| Table / priorité | Rôle | Attributs spécifiques (type et FK) | Contraintes et règles |
|---|---|---|---|
| `work_sessions` — P1 | Pointage individuel journalier. | `employee_id` uuid → employees; `agency_org_id` uuid → organizations; `business_date` date; `timezone` text; `policy_id` uuid → payroll_policies?; `started_at` ts; `ended_at` ts?; `closing_comment` text?; `state` text | PRED une session ouverte par employee ; fin >= début ; TX agence ; politique versionnée ; sessions multiples même date seulement règle validée. |
| `punch_events` — P1 | Journal Punch In/Out original. | `session_id` uuid → work_sessions; `actor_id` uuid → users; `kind` text; `occurred_at` ts; `received_at` ts; `device_event_id` uuid; `comment` text? | UQ(actor_id,device_event_id) ; append-only ; correction séparée. |
| `declared_breaks` — P1 | Pause déclarée lors du Punch Out ou correction. | `session_id` uuid → work_sessions; `duration_s` int; `started_at` ts?; `ended_at` ts?; `pay_treatment` text; `source_kind` text; `note` text? | durée >=0 ; couple dates cohérent ; cumul de pauses retenues <= durée brute ; UNKNOWN si non qualifiée. |
| `time_corrections` — P1 | Modification du pointage/pause avec décision RP. | `session_id` uuid → work_sessions; `requested_by` uuid → users; `proposal` jsonb; `reason` text; `state` text; `decided_by` uuid → users?; `decided_at` ts? | JSON validé ; original non altéré ; RP employeur ; nouvelle révision après export. |
| `trips` — P1 | Déplacement entre visites professionnelles. | `session_id` uuid → work_sessions; `employee_id` uuid → employees; `from_visit_id` uuid → store_visits; `destination_visit_id` uuid → store_visits?; `started_at` ts; `ended_at` ts?; `measured_m` bigint?; `approved_m` bigint?; `quality` text; `state` text; `method` text; `eligibility` text | PRED une acquisition active par session ; départ et destination distincts ; TX mêmes employé/session ; admissible seulement destination confirmée, magasins distincts et décision/politique ; mètres >=0. |
| `trip_samples` — P1 | Échantillons GPS uniquement pendant trajet professionnel. | `trip_id` uuid → trips; `device_sample_id` uuid; `sampled_at` ts; `received_at` ts; `latitude` numeric(9,6); `longitude` numeric(9,6); `accuracy_m` numeric(10,2) | UQ(trip_id,device_sample_id) ; bornes lat/lon ; accuracy >=0 ; TX intervalle autorisé ; conservation courte à définir, accès limité. |
| `mileage_corrections` — P1 | Correction de kilométrage motivée. | `trip_id` uuid → trips; `requested_by` uuid → users; `proposed_m` bigint; `reason` text; `evidence_file_id` uuid → file_assets?; `state` text; `decided_by` uuid → users?; `decided_at` ts? | proposed_m >=0 ; RP employeur ; measured_m inchangé ; correction séparée ; preuve privée. |
| `payroll_policies` — P1 | Version des règles administratives de l'employeur. | `agency_org_id` uuid → organizations; `version_no` int; `valid_from` date; `valid_to` date?; `rules` jsonb; `state` text; `approved_by` uuid → users? | UQ(agency_org_id,version_no) ; EXCL périodes actives ; règles heures/pauses/arrondis validées ; aucun taux par défaut inventé. |
| `mileage_rates` — P1 | Taux de remboursement daté. | `agency_org_id` uuid → organizations; `policy_id` uuid → payroll_policies; `rate_per_km` numeric(12,6); `currency` text; `valid_from` date; `valid_to` date? | rate >=0 ; CAD ; EXCL périodes pour même catégorie/politique (une catégorie MVP) ; TX politique même agence. |

### 3.8 Dépenses et paie (M14–M15)

| Table / priorité | Rôle | Attributs spécifiques (type et FK) | Contraintes et règles |
|---|---|---|---|
| `expense_claims` — P1 | Dépense individuelle, stationnement notamment. | `agency_org_id` uuid → organizations; `employee_id` uuid → employees; `visit_id` uuid → store_visits?; `incurred_on` date; `category` text; `amount_minor` bigint; `currency` text; `description` text?; `state` text; `submitted_at` ts?; `correction_of_expense_id` uuid → expense_claims? | amount_minor >=0 ; CAD ; TX employeur/visite du travailleur ; changement après soumission seulement décision/révision contrôlée ; lien correctif même employé/agence, aucun cycle. |
| `expense_receipts` — P1 | Justificatifs privés. | `expense_id` uuid → expense_claims; `file_asset_id` uuid → file_assets; `fingerprint` text? | UQ(expense_id,file_asset_id) ; détecter similitude par agence, avertissement pas rejet automatique ; purpose EXPENSE_RECEIPT. |
| `expense_decisions` — P1 | Journal des décisions et remboursements constatés. | `expense_id` uuid → expense_claims; `actor_id` uuid → users; `decision` text; `approved_minor` bigint?; `reason` text?; `administrative_ref` text? | Montant approuvé 0..montant soumis pour version concernée ; ref externe pour remboursé ; pas de paiement déclenché. |
| `payroll_periods` — P1 | Période de paie définie par Umanico. | `agency_org_id` uuid → organizations; `starts_on` date; `ends_on` date; `state` text | CK ends_on >= starts_on ; EXCL plages période même agence ; bornes inclusives métier converties en plages demi-ouvertes. |
| `timesheets` — P1 | Agrégat employé/période. | `employee_id` uuid → employees; `period_id` uuid → payroll_periods; `agency_org_id` uuid → organizations; `state` text; `current_revision_id` uuid → timesheet_revisions? | UQ(employee_id,period_id) ; TX agence ; pointeur FK composite à révision de même feuille. |
| `timesheet_revisions` — P1 | Instantané administratif versionné. | `timesheet_id` uuid → timesheets; `revision_no` int; `policy_snapshot` jsonb; `gross_s` bigint; `break_s` bigint; `payable_s` bigint; `approved_m` bigint; `mileage_minor` bigint; `expense_minor` bigint; `state` text; `validated_by` uuid → users?; `validated_at` ts?; `reason` text? | UQ(timesheet_id,revision_no) ; UQ(id,timesheet_id) ; non négatif ; break <=gross ; version validée immuable hors métadonnées d'export ; ne pas confondre rémunération et remboursements. |
| `timesheet_lines` — P1 | Sources et valeurs figées par révision. | `revision_id` uuid → timesheet_revisions; `session_id` uuid → work_sessions?; `trip_id` uuid → trips?; `expense_id` uuid → expense_claims?; `source_version` int; `business_date` date; `fact_snapshot` jsonb; `seconds` bigint?; `meters` bigint?; `amount_minor` bigint? | Exactement une FK source ; uniques partiels par source/révision ; TX travailleur/agence/période ; snapshot immuable ; valeurs selon type source. |
| `payroll_exports` — P1 | Export de préparation paie, non transfert bancaire. | `agency_org_id` uuid → organizations; `period_id` uuid → payroll_periods; `generated_by` uuid → users; `file_asset_id` uuid → file_assets?; `format_version` text; `export_kind` text; `state` text; `export_key` uuid; `sha256` text? | UQ(agency_org_id,export_key) ; READY exige fichier/hash ; original ou régularisation ; source exacte et portée vérifiée. |
| `payroll_export_items` — P1 | Révisions incluses et delta éventuel. | `export_id` uuid → payroll_exports; `revision_id` uuid → timesheet_revisions; `baseline_item_id` uuid → payroll_export_items?; `delta_snapshot` jsonb? | UQ(export_id,revision_id) ; TX période/agence ; delta signé si régularisation ; référence précédente ; ledger empêche nouvel export payable doublon. |
| `payroll_export_acknowledgements` — P1 | Confirmation externe de prise en compte. | `export_id` uuid → payroll_exports; `acknowledged_by` uuid → users; `external_ref` text; `acknowledged_at` ts; `outcome` text | UQ(export_id,external_ref) ; rapprochement administratif requis ; pas d'hypothèse de paiement. |

### 3.9 Formation, rapports et IA (M16–M18)

| Table / priorité | Rôle | Attributs spécifiques (type et FK) | Contraintes et règles |
|---|---|---|---|
| `training_assignments` — P1 | Mentorat temporaire entre travailleurs. | `team_id` uuid → teams; `mentor_id` uuid → employees; `trainee_id` uuid → employees; `assigned_by` uuid → memberships; `starts_on` date; `ends_on` date; `state` text; `objectives` text? | mentor ≠ trainee ; fin >= début ; TX même équipe et mandat SE ; durée configurable et mentor expérimenté confirmé humainement. |
| `training_sessions` — P1 | Suivi de séance et progression. | `training_id` uuid → training_assignments; `business_date` date; `mentor_visit_id` uuid → store_visits?; `trainee_visit_id` uuid → store_visits?; `progress_note` text?; `state` text; `recorded_by` uuid → users | TX visites des personnes concernées ; visite commune même service si renseignée ; aucun partage paie. |
| `report_jobs` — P0/P1 | Rapport asynchrone filtré selon droits. | `requested_by` uuid → users; `owner_org_id` uuid → organizations; `team_id` uuid → teams?; `report_kind` text; `parameters` jsonb; `state` text; `file_asset_id` uuid → file_assets?; `expires_at` ts? | TX paramétrage validé ; contrôle autorisation à génération et téléchargement ; rapport sensible sous agence. |
| `model_runs` — P2 | Exécution IA, provenance et version du modèle. | `team_id` uuid → teams; `model_name` text; `model_version` text; `input_manifest` jsonb; `state` text; `metrics` jsonb?; `executed_at` ts? | Données autorisées, minimisées et versionnées ; aucun travailleur évalué automatiquement. |
| `recommendations` — P2 | Proposition IA ou optimisation non exécutoire. | `model_run_id` uuid → model_runs; `service_id` uuid → store_services?; `schedule_version_id` uuid → schedule_versions?; `kind` text; `payload` jsonb; `confidence` numeric(5,4)?; `rationale` text?; `state` text | confiance 0..1 si calibrée ; TX portée ; pas de publication directe ; incertitude visible. |
| `recommendation_reviews` — P2 | Décision humaine sur une proposition. | `recommendation_id` uuid → recommendations; `reviewer_id` uuid → users; `outcome` text; `reason` text?; `applied_version_id` uuid → schedule_versions? | Append-only ; SE pour planning ; application par commande métier ordinaire et audit. |

### 3.10 SaaS et mécanismes transversaux (M19)

| Table / priorité | Rôle | Attributs spécifiques (type et FK) | Contraintes et règles |
|---|---|---|---|
| `organization_entitlements` — P0/P2 | Droits fonctionnels de l'abonnement SaaS. | `organization_id` uuid → organizations; `feature_key` text; `enabled` bool; `valid_from` ts; `valid_to` ts?; `source` text | EXCL période même org/feature ; activation commerciale ne donne aucun accès données. |
| `support_grants` — P0 | Mandat de support temporaire et contrôlé. | `organization_id` uuid → organizations; `agent_membership_id` uuid → memberships; `authorized_by` uuid → memberships; `capability` text; `reason` text; `starts_at` ts; `ends_at` ts; `revoked_at` ts? | fin > début ; TX autorisation organisation ; pas de rôle global ; journaliser chaque accès. |
| `usage_records` — P2 | Métriques d'abonnement, sans contenu des interventions. | `organization_id` uuid → organizations; `metric_key` text; `usage_date` date; `quantity` bigint; `source_key` text | UQ(organization_id,metric_key,source_key) ; quantity >=0 ; définition utilisateur actif à valider. |
| `saas_subscriptions` — P2 | Abonnement SaaS distinct des prestations de terrain. | `organization_id` uuid → organizations; `plan_code` text; `state` text; `starts_on` date; `ends_on` date?; `external_subscription_id` text? | UQ(external_subscription_id) si fourni ; aucun paiement de salaire ; prix et payeur à valider. |
| `idempotency_records` — P0 | Protection contre rejouage de commandes. | `actor_id` uuid → users; `operation` text; `idempotency_key` uuid; `request_hash` text; `result_ref` jsonb?; `state` text; `expires_at` ts | UQ(actor_id,operation,idempotency_key) ; même clé/hash rend résultat antérieur, hash différent conflit ; transaction métier atomique. |
| `sync_conflicts` — P0 | Déclarations hors ligne incompatibles non perdues. | `actor_id` uuid → users; `team_id` uuid → teams?; `device_event_id` uuid; `operation` text; `payload` jsonb; `occurred_at` ts; `received_at` ts; `state` text; `resolved_by` uuid → users?; `resolution_note` text? | UQ(actor_id,device_event_id,operation) ; payload protégé selon domaine, aucun résultat officiel tant que non résolu. |
| `audit_events` — P0 | Journal métier et sécurité append-only. | `actor_id` uuid → users?; `owner_org_id` uuid → organizations; `partnership_id` uuid → partnerships?; `entity_kind` text; `entity_id` uuid?; `action` text; `request_id` uuid; `occurred_at` ts; `changes` jsonb; `reason` text? | Référence polymorphe d'audit non FK ; minimiser contenu sensible, aucun secret ni GPS brut ; rôle INSERT uniquement pour runtime, accès dédié. |
| `outbox_events` — P0 | Événements durables produits avec transaction métier. | `owner_org_id` uuid → organizations; `team_id` uuid → teams?; `aggregate_kind` text; `aggregate_id` uuid; `event_kind` text; `payload` jsonb; `state` text; `available_at` ts; `attempts` int; `published_at` ts? | PRED index événements en attente ; attempts >=0 ; payload minimal ; envoi au moins une fois, consommateurs idempotents. |
| `processed_events` — P0 | Déduplication par consommateur asynchrone. | `event_id` uuid → outbox_events; `consumer_key` text; `processed_at` ts | UQ(event_id,consumer_key) ; atomique avec effet métier. |


## 4. Relations, cardinalités et intégrité référentielle

| Relation | Cardinalité et clé | Règle d'intégrité |
|---|---|---|
| Organisation ↔ utilisateur | M:N via memberships | Rôle et période, plusieurs rôles autorisés ; ne jamais déduire un accès du seul compte. |
| Agence ↔ client | M:N via partnerships | Collaborations distinctes, identifiants différents ; les deux types doivent correspondre. |
| Partenariat → équipe | 1:N | Équipe d'un seul partenariat ; pas de transfert d'équipe entre contrats. |
| Agence → employé | 1:N | Le statut d'un employé ne dépend pas de l'affectation auprès d'un client. |
| Employé ↔ équipe | M:N historique via team_members | Employeur égal à l'agence partenaire ; activité au moment de l'affectation. |
| Route ↔ magasin | M:N dans le temps | Même client ; ne pas réécrire l'historique en cas de transfert. |
| Équipe ↔ route | M:N dans le temps | Même client ; mandat au moment métier. |
| Magasin → livraison | 1:N | Plusieurs arrivages simultanés ou successifs ; identifiants source stables. |
| Livraison → observation | 1:N | Sources divergentes conservées, choix explicite avant décision. |
| Demande OVER → service | 0..1 ; service → 0..N demandes | REGROUPER possible seulement avec décision explicite ; pas de service automatique. |
| Service → révision | 1:N (au moins une avant affectation) | Révision et liens livraison figés dès publication. |
| Révision ↔ livraison | M:N via service_deliveries | OVER : zéro ; DELIVERY : zéro provisoire si livraison non identifiée, puis rapprochement, sans fausse livraison. |
| Planning → version | 1:N | Une publiée courante au maximum ; anciennes accessibles en historique selon droits. |
| Service ↔ employé | M:N via assignments | Un lien stable par employé/service/planning ; pas une ligne par photo. |
| Version ↔ affectation | M:N via version_items | L'ordre appartient au couple version/employé ; même service collectif, ordres éventuellement différents. |
| Affectation → visite | 1:N | Une visite interrompue peut être suivie d'une autre ; pas de seconde visite ouverte simultanément par personne. |
| Visite → photo | 1:N | Galerie commune par service, photo attribuée à l'auteur ; origine individuelle conservée. |
| Session → visite | 1:N ; visite : 0..1 session | P0 sans pointage, P1 rattachement contrôlé ; même employé, fenêtre compatible. |
| Session → trajet | 1:N | Deux visites distinctes du même employé/session ; destination facultative tant que provisoire. |
| Employé → dépense | 1:N | Employeur et preuve administrative séparés du groupe opérationnel. |
| Période ↔ employé | M:N via timesheets | Une feuille unique par paire ; plusieurs révisions figées. |
| Révision feuille ↔ export | M:N via payroll_export_items | Réexport technique du même fichier ≠ nouvelle déclaration payable ; ajustement explicite. |
| Formation ↔ employés | Deux relations N:1, mentor et apprenant | Personnes distinctes, équipe compatible et intervalle valide. |

### 4.1 Contrôles de portée de bout en bout

Le chemin d'autorité d'une ressource opérationnelle est `partnership → team → service ou planning → assignment → visit → photo`. La route du service est explicite pour éviter un accès REP ambigu lorsqu’un magasin appartient à plusieurs routes. Le magasin et la route sont contrôlés par le côté client du partenariat. Le chemin administratif est `agency → employee → work_session/trip/expense → timesheet/period/export`. L'identifiant d'un objet enfant n'autorise pas à lui seul l'accès au parent. Les jointures doivent partir d'un accès habilité, non d'une liste de UUID reçue du client.

| Donnée redondante | Règle de cohérence |
|---|---|
| `assignments.employee_id` et `version_items.employee_id` | FK composite vers (assignment_id, employee_id) ; employé jamais édité sur une affectation existante. |
| `assignments.schedule_id` et `schedule_versions.schedule_id` | Même planning via FK composite avec colonne technique ou validation/trigger transactionnel. |
| `version_items.service_revision_id` | Révision appartient au service de l'affectation ; même principe de FK composite ; si changement de magasin/type/date, nouveau service. |
| `store_visits.source_item_id` | L'item d'origine référence l'affectation et l'employé de la visite ; version précédemment publiée, pas un brouillon. |
| `visit_photos.service_id`, `visit_id` | Service dérivé de l'affectation ; auteur vérifié dans l'espace opérationnel ; aucune FK de photo vers un reçu. |
| `trips.employee_id` et session/visites | Même employé ; même session pour deux visites admises ; origine et destination réelles, distinctes. |
| `work_sessions.agency_org_id`, `expense_claims.agency_org_id`, `timesheets.agency_org_id` | FK composite vers employees(id, agency_org_id) ; période et taux de même agence. |
| `file_assets.owner_org_id`, `partnership_id`, `purpose` | Owner et usage assignés serveur ; la preuve d'une dépense appartient à l'agence, une galerie au périmètre opérationnel convenu ; jamais de changement de purpose par le client. |

Lorsque la portée n'apparaît pas dans les champs, utiliser une jointure vérifiée en transaction (ou matérialiser uniquement les colonnes nécessaires aux FK composites, en les ajoutant au MPD de migration). Les contrôles multi-tables importants doivent être testés sous concurrence et protégés au niveau DB (FK, triggers, verrous), pas seulement dans l'interface. Une révocation ne supprime jamais les faits historiquement déclarés ; l'autorisation de lecture future et la validité historique de l'acte sont deux questions séparées.

## 5. États métier et conservation de l'historique

Le catalogue ci-dessous est proposé pour le MPD. Les valeurs technique anglophones mappent les libellés du cahier fonctionnel. Les transitions se font via services métier, pas via PATCH arbitraire de `state`. Un changement et son événement d'audit sont atomiques. Les tables auxiliaires ont leurs propres états : compte ACTIVE/SUSPENDED/ARCHIVED, fichiers PENDING/SCANNING/READY/REJECTED/DELETED, import UPLOADED/STAGED/REVIEWED/APPLIED/REJECTED, événement QUEUED/PROCESSING/DONE/FAILED, notification PENDING/SENT/FAILED/READ, correction SUBMITTED/APPROVED/REJECTED, décision IA PENDING/ACCEPTED/REJECTED/APPLIED. Les valeurs précises des petits catalogues (kinds, raisons, capacités) restent à figer dans les migrations et contrats API.

| Agrégat | États proposés | Acteur / condition principale |
|---|---|---|
| Demande OVER | SUBMITTED, ACCEPTED, DEFERRED, REJECTED, SCHEDULED, CLOSED | REP soumet ; SE décide ; liée à une affectation publiée pour SCHEDULED. |
| Service | TO_PLAN, PLANNED, IN_PROGRESS, COMPLETED, INTERRUPTED, DEFERRED, CANCELLED, NEEDS_REVIEW | Présences et résultats individuels + décision SE ; pas d'automatisme qualité. |
| Version planning | DRAFT, PUBLISHED, SUPERSEDED, ARCHIVED | SE publie ; une transaction remplace ancienne version, pointeur et notification. |
| Affectation | ASSIGNED, IN_PROGRESS, COMPLETED, INTERRUPTED, WITHDRAWN | SE affecte/retire ; visites déterminent progression ; état administratif non déduit. |
| Visite | OPEN, COMPLETED, INTERRUPTED, NEEDS_REVIEW | IN/OUT individuels ; résultat déclaré séparé (DONE, PARTIAL, NOT_DONE, NO_DELIVERY, OTHER). NEEDS_REVIEW ne signifie pas forcément fermée : out_at définit si ouverte. |
| Incident | OPEN, INSTRUCTED, RESOLVED, CLOSED | MAR signale ; SE instruit/clôture. |
| Anomalie qualité | OPEN, CORRECTION_REQUESTED, RESOLVED, CLOSED | REP/SE commente, demande et clôture ; MAR fournit preuve. |
| Session | OPEN, CLOSED, NEEDS_CORRECTION | Punch In/Out ; RP traite correction. ended_at null définit l'ouverture technique. |
| Trajet | TRACKING, MEASURED, INCOMPLETE, NEEDS_REVIEW, APPROVED, EXCLUDED | Mesure ≠ approbation ; eligibility PENDING/ELIGIBLE/INELIGIBLE. |
| Dépense | DRAFT, SUBMITTED, NEEDS_INFO, APPROVED, REJECTED, REIMBURSED | RP décide ; REIMBURSED seulement confirmation administrative. |
| Feuille et révision | DRAFT, SUBMITTED, NEEDS_REVIEW, VALIDATED, EXPORTED, REVISED | RP valide/exporte ; agrégat REVISED si nouvelle révision ; contenu validé immuable. |
| Formation | PLANNED, ACTIVE, SUSPENDED, COMPLETED | SE, avec période et mentor choisi. |

### 5.1 Publication et modification du planning

```mermaid
sequenceDiagram
  participant SE as Sales Executive
  participant API as API FastAPI
  participant DB as PostgreSQL
  participant Q as Outbox
  SE->>API: Publier planning V2
  API->>DB: BEGIN et verrou sur daily_schedules
  API->>DB: Vérifier habilitation, rangs, révisions et concurrence
  API->>DB: V1 SUPERSEDED, V2 PUBLISHED, pointeur V2
  API->>DB: Audit et outbox dans même transaction
  API->>DB: COMMIT
  DB-->>API: Publication confirmée
  Q-->>SE: Notification et rafraîchissement
```

- Le retrait d'un item de V2 n'efface ni l'item V1 ni ses visites. Si une affectation est interrompue, la réutiliser pour un retour au même service ; une nouvelle visite possède un nouvel ID. Réajout d'une affectation retirée : changement audité, pas d'écrasement de l'histoire.
- La V2 peut changer l'ordre de passage. Les trajets mesurés, les heures et photos V1 ne sont pas recalculés selon V2.
- Dès publication, les révisions de service, items et liens livraison sont immuables. La révision suivante reprend les champs utiles et indique le motif ; on ne change jamais rétroactivement une source de visite.
- Si l'arrivée se produit hors connexion avec une version connue mais remplacée, conserver l'événement dans `sync_conflicts` sans le faire passer silencieusement pour une visite V2 ; une décision autorisée peut confirmer un fait V1 ou créer un rattachement correct documenté.

### 5.2 Faits, projections et sources de vérité

| Fait immuable | Projection dérivée | Correction |
|---|---|---|
| visit_events (IN/OUT) | store_visits.in_at/out_at/state | visit_corrections + audit |
| punch_events | work_sessions.started_at/ended_at | time_corrections + audit |
| trip_samples / résultat mesuré | trips.measured_m et approved_m séparés | mileage_corrections ; conserver mesure brute tant que rétention autorisée |
| staging_rows / delivery_observations | deliveries.state et affichage logistique | Nouvelle observation, jamais écrasement arbitraire |
| schedule_versions / version_items publiés | daily_schedules.current_published_version_id | Nouvelle version |
| expense_decisions | expense_claims.state | Décision complémentaire, annulation et resoumission référencées |
| timesheet_revisions et lines validées | timesheets.current_revision_id | Nouvelle révision + régularisation |

La projection mutable et l'événement original sont écrits ensemble. Pour une dépense déjà soumise, changement de montant : conserver le montant d'origine dans une décision/audit structuré ; après approbation ou export, préférer une nouvelle demande corrective référencée (lien `correction_of_expense_id`) et ajustement comptable plutôt que modifier une ligne exportée. Les preuves et sources d'export sont gelées dans les instantanés ; la durée de rétention peut entraîner suppression contrôlée de données brutes, sans masquer qu'une preuve a été purgée.

## 6. Contraintes SQL critiques — patrons PostgreSQL

Ces extraits explicitent les contraintes à porter dans les migrations Alembic. Ils supposent l'existence des tables et colonnes du dictionnaire ; les rôles, policies, triggers et migrations complètes seront générés et testés dans la prochaine étape de développement. Ne pas exécuter directement en production. Les noms de contraintes sont illustratifs.

```sql
-- Une seule version publiée courante par planning et un ordre unique par personne.
CREATE UNIQUE INDEX uq_schedule_published
  ON merchgo.schedule_versions(schedule_id) WHERE state = 'PUBLISHED';
ALTER TABLE merchgo.schedule_versions
  ADD CONSTRAINT uq_schedule_version_number UNIQUE (schedule_id, version_no),
  ADD CONSTRAINT uq_schedule_version_owner UNIQUE (id, schedule_id),
  ADD CONSTRAINT ck_schedule_version_positive CHECK (version_no > 0);
ALTER TABLE merchgo.daily_schedules
  ADD CONSTRAINT fk_schedule_current_version
  FOREIGN KEY (current_published_version_id, id)
  REFERENCES merchgo.schedule_versions(id, schedule_id) ON DELETE RESTRICT;
ALTER TABLE merchgo.version_items
  ADD CONSTRAINT uq_item_order UNIQUE (version_id, employee_id, visit_order),
  ADD CONSTRAINT uq_item_assignment UNIQUE (version_id, assignment_id),
  ADD CONSTRAINT ck_order_positive CHECK (visit_order > 0);
ALTER TABLE merchgo.assignments ADD CONSTRAINT uq_assignment_employee
  UNIQUE (id, employee_id);
ALTER TABLE merchgo.version_items ADD CONSTRAINT fk_item_employee
  FOREIGN KEY (assignment_id, employee_id) REFERENCES merchgo.assignments(id, employee_id);
-- Un pointeur vers une version du même planning ne garantit pas le statut PUBLISHED :
-- vérifier aussi le statut et la publication atomique sous verrou, y compris en trigger.
```

```sql
-- Un employé ne peut avoir deux visites ou sessions ouvertes à la fois.
CREATE UNIQUE INDEX uq_open_visit ON merchgo.store_visits(employee_id)
  WHERE out_at IS NULL;
CREATE UNIQUE INDEX uq_open_session ON merchgo.work_sessions(employee_id)
  WHERE ended_at IS NULL;
ALTER TABLE merchgo.store_visits ADD CONSTRAINT ck_visit_interval
  CHECK (out_at IS NULL OR out_at >= in_at);
ALTER TABLE merchgo.work_sessions ADD CONSTRAINT ck_session_interval
  CHECK (ended_at IS NULL OR ended_at >= started_at);
ALTER TABLE merchgo.employees ADD CONSTRAINT uq_employee_agency
  UNIQUE (id, agency_org_id);
ALTER TABLE merchgo.work_sessions ADD CONSTRAINT fk_session_agency
  FOREIGN KEY (employee_id, agency_org_id) REFERENCES merchgo.employees(id, agency_org_id);
ALTER TABLE merchgo.expense_claims ADD CONSTRAINT fk_expense_agency
  FOREIGN KEY (employee_id, agency_org_id) REFERENCES merchgo.employees(id, agency_org_id);
ALTER TABLE merchgo.trips ADD CONSTRAINT ck_trip_metrics CHECK (
  (destination_visit_id IS NULL OR destination_visit_id <> from_visit_id)
  AND (ended_at IS NULL OR ended_at >= started_at)
  AND (measured_m IS NULL OR measured_m >= 0)
  AND (approved_m IS NULL OR approved_m >= 0)
  AND (state <> 'APPROVED' OR (destination_visit_id IS NOT NULL AND approved_m IS NOT NULL AND eligibility = 'ELIGIBLE'))
);
-- Contrôles complémentaires inter-tables : même session, deux magasins distincts,
-- source de départ fermée, destination IN confirmée, politique et acteur autorisés.
```

```sql
-- Une ligne administrative amène exactement un fait source.
ALTER TABLE merchgo.timesheet_lines ADD CONSTRAINT ck_timesheet_line_source
  CHECK (num_nonnulls(session_id, trip_id, expense_id) = 1);
CREATE UNIQUE INDEX uq_timesheet_line_session
  ON merchgo.timesheet_lines(revision_id, session_id) WHERE session_id IS NOT NULL;
CREATE UNIQUE INDEX uq_timesheet_line_trip
  ON merchgo.timesheet_lines(revision_id, trip_id) WHERE trip_id IS NOT NULL;
CREATE UNIQUE INDEX uq_timesheet_line_expense
  ON merchgo.timesheet_lines(revision_id, expense_id) WHERE expense_id IS NOT NULL;
ALTER TABLE merchgo.timesheet_revisions ADD CONSTRAINT ck_timesheet_metrics CHECK (
  gross_s >= 0 AND break_s >= 0 AND break_s <= gross_s AND payable_s >= 0
  AND approved_m >= 0 AND mileage_minor >= 0 AND expense_minor >= 0
);
-- La durée payée peut différer selon règles validées ; aucune règle de paie inventée.
```

```sql
-- Les périodes de paie d'une agence ne se chevauchent pas.
-- Extension à vérifier dans l'environnement cible : btree_gist, sous rôle de migration.
CREATE EXTENSION IF NOT EXISTS btree_gist;
ALTER TABLE merchgo.payroll_periods ADD CONSTRAINT ck_period_order
  CHECK (ends_on >= starts_on);
ALTER TABLE merchgo.payroll_periods ADD CONSTRAINT excl_payroll_period
  EXCLUDE USING gist (
    agency_org_id WITH =,
    daterange(starts_on, ends_on, '[]') WITH &&
  );
-- Même logique pour les périodes de rattachement, taux, habilitations et disponibilités.
-- Pour dates de fin nullable : daterange(valid_from, valid_to, '[)') ; convention fin exclusive.
```

**Règles inter-tables à faire respecter avec contraintes composites/trigger/transaction :**

| Invariant | Mécanisme prévu |
|---|---|
| Lien service–livraison interdit pour OVER | Trigger vérifie service via révision et même magasin/client ; protéger kind immuable après publication ; verrou commun service/révision. |
| Création d'une affectation pour un autre employeur ou hors équipe | FK composites lorsque possible ; vérification des rattachements et mandat datés sous transaction. |
| Immutabilité des items publiés, y compris associations | Trigger refuse INSERT/UPDATE/DELETE si version publiée/obsolète, révisions de service déjà référencées ; migration et procédure d'archivage séparées. |
| IN/OUT contradictoires | Index unique, verrou employé, ordre des événements ; conflit conservé ; pas de suppression du fait rejeté. |
| Somme des pauses retenues > durée brute | Vérification agrégée au Punch Out et correction ; déclencher NEEDS_CORRECTION, pas de net négatif. |
| Export payable dupliqué | Verrou sur feuille/ligne source ; clé d'export idempotente, baseline export précédente, une seule régularisation approuvée par chaîne ; état de prise en compte externe explicite. |
| Déplacement non confirmé | APPROVED interdit tant que destination/admissibilité/correction absentes ; aucun kilomètre estimé assimilé à mesuré. |
| Formation incohérente | Mentor et apprenant distincts, même équipe pendant période, lien visite optionnel ; ne pas publier automatiquement. |

## 7. Sécurité multi-tenant et gouvernance des données

Le contrôle combiné RBAC + ABAC du cahier technique est conservé : rôle + mandats actifs + périmètres + propriétaire + action + relation commerciale. Prévoir schéma privé hors Data API, rôle runtime non propriétaire sans BYPASSRLS, RLS activée et forcée sur tables sensibles, policies USING et WITH CHECK distinctes, aucune clé privilégiée sur le téléphone. Authentifier le JWT côté API, résoudre les autorisations côté serveur, puis déclarer le contexte transactionnel avec une valeur vérifiée. Les fonctions d'autorisation sont à concevoir avec search_path fixe, sans récursion et privilèges minimaux. Aucun accès métier permanent pour l'opérateur MerchGo.

| Domaine | MAR | SE | REP | RP / AA agence | AM |
|---|---|---|---|---|---|
| Profils et équipe | Identité propre + nom collègues autorisés | Équipe mandatée (projection) | Route autorisée | Agence selon rôle | Support temporaire |
| Planning et visites | Lire équipe autorisée, écrire ses visites | Gérer équipe/route mandatée | Lire route | Lecture utile selon accord | Aucun par défaut |
| Messages, photos, qualité | Espaces autorisés ; écrire selon rôle | Équipe mandatée | Route mandatée | Si accord explicite, jamais via droit paie | Aucun par défaut |
| Indisponibilité | Propre | Statut/jours utiles, pas motif | Aucun | AA habilité motif, RP aucun par défaut | Aucun |
| Pointage et pauses | Propres | Seulement projection convenue, pas droit implicite | Aucun | RP et AA mandaté | Aucun |
| GPS brut, tickets, dépenses | Propres | Aucun | Aucun | RP habilité ; AA sauf mandat exclu | Aucun |
| Feuilles et exports | Propres récapitulatifs | Aucun | Aucun | RP habilité ; AA sauf mandat exclu | Aucun |
| Support | Pas d'accès aux autres | Pas d'accès aux autres | Pas d'accès aux autres | Autorise support borné selon rôle | Mandat limité, audit |

**Accès par jointure :** une photo de service visible ne donne pas un droit sur tous les `file_assets` de l'auteur. Le service API vérifie la relation et purpose pour autoriser le téléchargement (URL courte durée). Les fichiers de paie et tickets ont des buckets/règles propres. Une notification ou un identifiant de conversation ne constitue pas une autorisation. Les consultations historiques des équipes révoquées doivent être cadrées par la politique contractuelle ; par défaut pas de lecture nouvelle après révocation hors mandat explicite.

**Exemple de politique candidat (non déployable seule) :**

```sql
-- L'API vérifie le JWT puis fixe le contexte de transaction pour le rôle runtime.
BEGIN;
SELECT set_config('app.actor_id', :verified_user_id, true);
-- Lire/écrire dans la transaction seulement. Le paramètre est lié côté serveur.
COMMIT;
-- Après implémentation des fonctions d'autorisation auditées :
ALTER TABLE merchgo.expense_claims ENABLE ROW LEVEL SECURITY;
ALTER TABLE merchgo.expense_claims FORCE ROW LEVEL SECURITY;
CREATE POLICY expense_read ON merchgo.expense_claims FOR SELECT
  TO merchgo_runtime
  USING (merchgo.can_read_expense(id));
CREATE POLICY expense_create ON merchgo.expense_claims FOR INSERT
  TO merchgo_runtime
  WITH CHECK (merchgo.can_submit_own_expense(employee_id, agency_org_id));
-- Pas de policy UPDATE générique : commandes spécifiques avec contraintes/permissions.
```

**Rétention et suppression :** durées à valider avec partenaires et responsables confidentialité. Séparer identité, GPS brut, médias opérationnels, justificatifs, rapports paie, journaux et backups. Ne pas collecter les trajets domicile ↔ magasin. Purger les échantillons GPS après durée approuvée tout en gardant distance et méthode si nécessaire ; ne pas stocker coordonnées dans audit/outbox. Les notifications n'incluent pas d'informations privées. Archivage et anonymisation contrôlés, journal de purge, restauration testée, droit de rectification traité par processus dédié. Toute donnée réelle utilisée hors production exige autorisation ; développement sur données synthétiques. La conception ne constitue pas un avis de conformité réglementaire.

## 8. Index, volumes, normalisation et performance

Les PK, UQ et EXCL définis constituent les index de base. Ajouter les index FK côté enfant lorsqu'utiles aux jointures ; ne pas dupliquer un index existant. Tous filtrages tenant via les chemins de portée. Les index ci-dessous sont candidats à valider par EXPLAIN sur données synthétiques représentatives ; pas de chiffres de performance garantis.

| Table | Index candidats / justification |
|---|---|
| memberships, scope_grants | (user_id, organization_id, state) ; (membership_id, partnership_id, revoked_at), plus team/route/store selon policy |
| team_members, team_routes, route_stores | (team_id, employee_id, valid_from), (route_id, store_id, valid_from) ; index inverse pour recherches métier |
| stores, deliveries | (client_org_id, external_store_id) unique ; (client_org_id, store_id, business_date), (store_id, business_date) |
| daily_schedules, version_items | (team_id, business_date) unique ; (version_id, employee_id, visit_order) unique ; (assignment_id, version_id) |
| store_services, visits | (team_id, business_date, store_id), (assignment_id, in_at), (employee_id, in_at DESC) ; ouvert unique partiel |
| messages, visit_photos | (conversation_id, sent_at DESC, id), (service_id, captured_at DESC, id) ; pagination curseur |
| operational_incidents, quality_issues | (service_id, state, created_at DESC) ; index partiel ouverts si volume justifie |
| work_sessions, trips, expense_claims | (agency_org_id, employee_id, business_date), (session_id, started_at), (agency_org_id, employee_id, incurred_on) |
| trip_samples | (trip_id, sampled_at), éventuellement partitionnement par temps après mesure des volumes ; contraintes uniques à adapter avant partitionnement |
| timesheets, payroll_exports | (agency_org_id, period_id, state) ; (timesheet_id, revision_no) unique ; (period_id, created_at) |
| audit_events, outbox_events | (owner_org_id, occurred_at DESC), (aggregate_kind, aggregate_id), (available_at, id) partiel state QUEUED/FAILED ; archivage planifié |

**Normalisation :** relationnel en troisième forme normale pour référentiels, associations et données métier ; duplications contrôlées de scope pour sécurité/performance et projections de faits pour lectures rapides ; pas de listes de magasins/IDs dans une colonne texte. Les instantanés publiés/validés dénormalisent volontairement des valeurs nécessaires à la reproductibilité. Les fichiers restent en objet privé, seuls leurs attributs en base. Les vues de rapports incluent les filtres de portée et ne contournent pas les règles RLS. Les rapports et tableaux de bord se construisent via requêtes et `report_jobs`, pas via une duplication de toutes les données métier en P0.

## 9. Scénario de données synthétiques (de bout en bout)

Les identifiants symboliques ci-dessous ne sont pas des UUID réels. Les données ne reprennent aucun nom de travailleur, numéro de magasin ou adresse d'un document d'entreprise. Tous les horaires et montants sont illustratifs et ne constituent pas les règles d'Umanico.

| Table | Identifiant et données |
|---|---|
| organizations | A = Agence Démo ; C = Client Démo ; B = Agence concurrente test |
| partnerships / teams | AC → A–C, T1 → AC |
| employees / team_members | E1, E2 (A) membres de T1 ; E3 (B) non membre |
| commercial_routes / route_stores | R1 (C) → X, Y, Z |
| deliveries / observations | D1 = X à 07:45 (source planning), autre observation 08:10 (Alpha) ; D2 = Y retardée ; aucune livraison pour Z |
| store_services | SX = DELIVERY X ; SY = DELIVERY Y ; SZ = OVER Z, tous date 2026-12-29 |
| service_requests | O1, REP demande un OVER Z ; SE retient et planifie via SZ |
| daily_schedules / schedule_versions | S1 (T1/date), V1 PUBLISHED |

### 9.1 Affectations ordonnées

| Version | Employé | Rang | Affectation | Service | Magasin |
|---|---|---:|---|---|---|
| V1 | E1 | 1 | A1 | SX | X |
| V1 | E1 | 2 | A2 | SY | Y |
| V1 | E1 | 3 | A3 | SZ | Z |
| V1 | E2 | 1 | A4 | SZ | Z |
| V1 | E2 | 2 | A5 | SX | X |

E1 et E2 voient qu'ils travaillent tous deux à X et Z, mais leurs rangs diffèrent. E1 seul est prévu à Y. E3 ne peut accéder ni au planning, ni aux galeries, ni aux noms des employés A.

### 9.2 Visites et changement de planning

| Visite | Affectation | Employé | IN | OUT | Résultat |
|---|---|---|---|---|---|
| VST1 | A1 | E1 | 08:00 | 09:10 | DONE |
| VST2 | A2 | E1 | 09:30 | 09:40 | NO_DELIVERY |
| VST3 | A3 | E1 | 10:00 | 12:15 | DONE |
| VST4 | A2 | E1 | 13:00 | 16:30 | DONE |

Le SE publie V2 pendant l'incident avec ordre Z puis Y pour les affectations restantes (historique des items utilisés conservé dans V1 ; V2 peut inclure X comme terminé si choisi par convention UI, mais jamais deux rangs identiques). VST4 référence l'item A2 de V2 ; VST2 demeure rattachée à V1. E2 conserve ses propres visites, même si les photos des deux travailleurs sont visibles en galerie collective. L'anomalie sur photo de réserve de X peut être ouverte après OUT sans transformer VST1 en visite ouverte.

### 9.3 Pointage, distance, frais et paie

- Session E1 Punch In 08:00, Punch Out 16:30 = 30 600 s (8 h 30) ; pause non rémunérée de 1 800 s selon une **politique de test**, soit 28 800 s (8 h) net estimatif. La durée des visites et trajets est déjà comprise dans l'intervalle journalier ; aucun double comptage. Les temps d'attente ou écarts ne sont pas déduits automatiquement.
- Variante indépendante de test REC-13 : X→Y 12 000 m, Y→Z 5 000 m ; total 17 000 m, trajet domicile→X et Z→domicile exclu. Sur taux **fictif** 0,60 CAD/km, estimation 1 020 cents. Le retour supplémentaire VST4 du scénario précédent n'est pas inclus dans cette variante ; s'il existe, son trajet réel sera traité séparément selon admissibilité.
- Ticket stationnement 850 cents associé à E1 et VST1. Si accepté : `expense_claims` + `expense_receipts` + `expense_decisions` ; un doublon est signalé sans perte de déclaration. Ni SE ni E2 ne voient le reçu.
- Feuille pour E1 / période test : révision 1, valeurs sources et politique figées, validation RP. Après export original, correction d'heure acceptée : révision 2 et export de la différence référencé ; pas de modification de la révision 1.

**Formules candidates :** `gross_s = ended_at - started_at`, `net_estimatif_s = gross_s - pauses_non_remunerees_validées`, `km_admissibles = sum(approved_m)/1000`, `remboursement_km_minor = arrondi(sum(approved_m/1000 × rate_per_km × 100))` selon granularité et arrondi approuvés. Les valeurs réelles d'arrondis, heures supplémentaires, politique de pauses, taux, périodes, remboursements et format de paie sont à confirmer. Les sessions à cheval sur minuit ou période nécessitent une règle de ventilation ; version initiale peut les placer en NEEDS_REVIEW plutôt que calculer arbitrairement.

## 10. Correspondance avec le cahier des charges fonctionnel

| Module | Entités principales | Priorité |
|---|---|---|
| M01 Authentification et organisations | organizations, users, memberships, partnerships, employees, teams, team_members, scope_grants | P0 |
| M02 Routes et magasins | commercial_routes, stores, route_stores, route_responsibilities, team_routes | P0 |
| M03 Imports Excel et livraisons | import_batches, staging_rows, deliveries, delivery_observations | P0 |
| M04 Services et OVER | service_requests, service_request_decisions, store_services, service_revisions, service_deliveries | P0 |
| M05 Disponibilités | weekly_patterns, unavailability_requests, unavailability_private_notes | P0 |
| M06 Planning quotidien | daily_schedules, schedule_versions, assignments, version_items | P0 |
| M07 Visites terrain | store_visits, visit_events, visit_corrections | P0 |
| M08 Communication | conversations, messages, message_attachments, read_receipts, notifications | P0 |
| M09 Photos | file_assets, upload_intents, visit_photos | P0 |
| M10 Incidents | operational_incidents, incident_decisions | P0 |
| M11 Qualité | quality_issues, photo_comments, quality_evidence, quality_events, annotations | P0/P2 |
| M12 Pointage | work_sessions, punch_events, declared_breaks, time_corrections | P1 |
| M13 Kilométrage | trips, trip_samples, mileage_corrections, mileage_rates | P1 |
| M14 Dépenses | expense_claims, expense_receipts, expense_decisions | P1 |
| M15 Préparation paie | payroll_policies, payroll_periods, timesheets, timesheet_revisions, timesheet_lines, payroll_exports, payroll_export_items, payroll_export_acknowledgements | P1 |
| M16 Formation | training_assignments, training_sessions | P1 |
| M17 Rapports | report_jobs, projections filtrées | P0/P1 |
| M18 IA | model_runs, recommendations, recommendation_reviews | P2 |
| M19 Configuration et support | organization_entitlements, support_grants, usage_records, saas_subscriptions | P0/P2 |
| Transversal | idempotency_records, sync_conflicts, audit_events, outbox_events, processed_events | P0 |

### 10.1 Traçabilité des 30 règles métiers

| Règle | Statut source | Traduction en modèle / contrôle |
|---|---|---|
| RM-01 | C | employees.agency_org_id distinct du mandat SE sur partnership/team. |
| RM-02 | C | commercial_routes + conversations ROUTE/STORE, espace par équipe/route/magasin. |
| RM-03 | C | Autorité SE contrôlée à publication de schedule_versions. |
| RM-04 | C | staging_rows conservent l'ordre ; version_items.visit_order ; SE seul exception ordonnée. |
| RM-05 | C | Rang positif uniquement ; alerte si charge atypique, pas de plafond 3. |
| RM-06 | C | assignments M:N, lecture filtrée des collègues et leurs magasins. |
| RM-07 | C | store_services.kind ; service_deliveries interdit pour OVER. |
| RM-08 | C | service_requests REP, service_request_decisions SE. |
| RM-09 | C | delivery_observations horaires distincts de IN/OUT ; aucun créneau forcé. |
| RM-10 | C | visit_events individuels IN/OUT. |
| RM-11 | C | visit_photos SHELF/BACKROOM, galerie service/magasin accessible selon mandat. |
| RM-12 | C | photo_comments et quality_issues distincts du résultat visite. |
| RM-13 | C | operational_incidents, incident_decisions, version planning, visite interrompue conservée. |
| RM-14 | C | work_sessions et punch_events journaliers distincts de visites. |
| RM-15 | C | closing_comment et pauses déclarées à Punch Out ; traitement paie à valider. |
| RM-16 | C | trips entre visites réelles distinctes ; exclusion domicile ; GPS brut limité. |
| RM-17 | C | timesheets et exports de préparation paie ; RP valide, parallèle TripLog. |
| RM-18 | C | expense_claims et receipts privés du RP, remplace courriel à terme. |
| RM-19 | C | weekly_patterns et unavailability_requests ; signalement délai, pas rejet automatique. |
| RM-20 | C | training_assignments et training_sessions, mandat SE. |
| RM-21 | H | requested_workers et observations volumes ; aucune formule automatique. |
| RM-22 | H | staging_rows et delivery_observations raw_cube/raw_sku ; mapping à confirmer. |
| RM-23 | P | Faits individuels et galerie/message collectif, contrôles de portée. |
| RM-24 | P | Versions planning et événements append-only ; jamais de cascade de suppression métier. |
| RM-25 | P | Avertissement sur disponibilités/charge ; pas de refus automatique. |
| RM-26 | P | Validation RP, export seulement, aucun paiement automatique. |
| RM-27 | P | trip_samples limités aux trajets professionnels ; données GPS non partagées aux collègues. |
| RM-28 | P | quality_issues et qualité indépendantes de visite/service. |
| RM-29 | P | commercial_routes, deliveries.source_tour_id, version_items.visit_order distincts. |
| RM-30 | P | Idempotency, événements originaux, corrections, audit et nouvelles révisions. |

## 11. Ordre de création des migrations et périmètre évolutif

Les 81 tables constituent le **modèle cible**, pas un prérequis à la première version. Les tables P2 restent documentées mais ne sont pas déployées tant que le besoin n'est pas validé. Préférer des migrations petites, testables et réversibles quand cela ne cause pas de perte de données. Le rôle migration possède les DDL ; runtime n'en possède aucune. Pas de données réelles dans les seeds.

| Lot | Migrations / dépendances | Livrable et condition |
|---|---|---|
| DB-00 | Schéma privé, rôle runtime, extensions validées, conventions dates et UUID, intégration auth.users | Test connexion runtime, migration, rollback de développement. |
| DB-01 | organizations/users/memberships/partnerships/employees/teams ; référentiels magasin et route puis scopes/rattachements ; audit/idempotency/outbox | Tests isolation entre A, B et C ; grants temporaires support ; seed fictif. |
| DB-02 | file_assets/upload_intents, import_batches/staging_rows, deliveries/observations ; disponibilités ; store_services, service_revisions, links, requests | RLS fichiers et import idempotent ; contrôler OVER. |
| DB-03 | daily_schedules puis schedule_versions, assignments, version_items ; ajouter FK de pointeur après création de versions | Publication transactionnelle, conservation V1 et ordre individuel. |
| DB-04 | store_visits, visit_events/corrections, sync_conflicts, communication, photos, incident/qualité, report_jobs | MVP opérationnel P0 ; ajout de `work_session_id` différé jusqu'à DB-05. |
| DB-05 | payroll_policies/rates, work_sessions/events/breaks/corrections, trips/samples/corrections | Ajouter FK nullable `store_visits.work_session_id`, tester appareil et calculs avec TripLog en parallèle. |
| DB-06 | expenses/receipts/decisions, periods, timesheets/revisions/lines, exports/items/acknowledgements ; FK pointeur feuille après révisions ; formation | Recettes administratives et rapprocher paies avant remplacement. |
| DB-07 | annotations, IA, usage, subscriptions et futures options | Suite du pilote, contrôle humain et accord données. |

À DB-01, créer aussi `organization_entitlements`, `support_grants` et `processed_events` après leurs parents ; notifications après outbox. Pour toute référence circulaire, créer les parents sans FK cyclique, créer les enfants, ajouter ensuite la contrainte. `service_requests.service_id` est nullable et posé après store_services. Les FK à des tables P1 n'existent pas dans le DDL P0 ; elles sont ajoutées par migration additive, pas sous forme de UUID orphelins. À chaque lot, vérifier migrations à partir d'une DB vide et d'une DB du lot précédent, transactionnalité, RLS, cohérence des données, tests de charge et restauration. Pour la prod, déploiement compatible avec anciennes versions API/mobile, stratégie expand–migrate–contract, migrations destructives soumises à revue et sauvegarde.

## 12. Recette de la base et qualité des données (tests à implémenter)

| Recette fonctionnelle | Test des contraintes et résultats DB attendus |
|---|---|
| REC-01 | A/C avec scope SE et B/C hors mandat ; tester SELECT, INSERT, UPDATE, accès par FK forgée et requêtes jointes. Aucun objet B lisible. |
| REC-02 | Rejouer import même hash/mapping ; batch unique, staging préservé, pas de service dupliqué ; congé non transformé en visite. |
| REC-03 | Deux livraisons réelles même magasin ; deux observations contradictoires ; aucun écrasement ni fusion automatique. |
| REC-04 | REP soumet OVER, SE affecte ; tentative service_deliveries sur OVER échoue ; aucune livraison obligatoire. |
| REC-05 | V1 : E1 X/Y/Z, E2 Z/X ; unicité des rangs par employé ; deux collègues visibles seulement dans portée. |
| REC-06 | Exception J-3 acceptée et avertissement ; aucun motif RH lisible par SE ou collègue. |
| REC-07 | Deux personnes même service, visites différentes ; tentative seconde visite ouverte même personne échoue ; galerie commune. |
| REC-08 | Livraison absente, V2 et retour ; source_item V1 conservé ; OUT interrompu + nouvelle visite ; aucun historique réécrit. |
| REC-09 | V1 hors ligne après V2 ; déclaration conservée en conflit ; résolution auditable. |
| REC-10 | Répéter événements et upload ; même réponse si hash identique, conflit si divergent ; photos READY uniquement après validation objet. |
| REC-11 | Ouvrir anomalie après OUT ; nouvelle preuve ; état visite inchangé. |
| REC-12 | Session 8 h 30, pause validée 30 min, net test 8 h ; aucune double addition visite/trajet. |
| REC-13 | Admettre 17 km entre trois magasins, exclure domicile ; taux fictif et calcul exact en cents. |
| REC-14 | GPS manquant → INCOMPLETE ; correction et décision ; mesure d'origine non remplacée. |
| REC-15 | Deux justificatifs ressemblants, détection ; une seule dépense approuvée ; REP interdit d'accès. |
| REC-16 | Export V1 confirmé, correction → V2 et delta ; relancer même export sans double déclaration. |
| REC-17 | Mentor ≠ apprenant, même équipe ; modification de parcours par SE ; aucune publication automatique. |
| REC-18 | Session sans Punch Out et proposition de correction ; non exportable comme validée. |
| REC-19 | URL de photo/ticket/export d'autrui, id forgé, accès après révocation ; refus et aucun leak de métadonnées. |
| REC-20 | Volume inconnu et recommandation IA ; incertitude, proposition non appliquée sans décision et publication par SE. |

**Tests techniques complémentaires :** concurrence de publication, de Punch In et de validation paie ; mutation d'item publié et de source de révision ; violation de FK composite ; révocation de mandat pendant requête ; ordre inverse des événements offline ; réessai après panne outbox ; accès direct Storage ; aucune policy permissive excessive ; aucun secret dans journal ; période chevauchante ; purge GPS sans corruption des totaux ; passage heure d'été/hiver ; sessions à cheval sur jours/périodes ; export de rapprochement avec fichier invalide ; restauration des contraintes et des objets privés.

Aucun de ces tests n'a été exécuté sur PostgreSQL dans ce livrable : ce sont les critères d'acceptation de la future implémentation. La vérification du document couvre la présence des entités et la cohérence textuelle des références, pas les politiques déployées.

## 13. Décisions ouvertes avant validation du modèle physique

| ID | Décision / question | Responsable proposé / impact |
|---|---|---|
| DBQ-01 | Périmètre exact des mandats SE/REP, droits Umanico, comptes et durée d'accès historique | Partenaires, bloque pilote réel. |
| DBQ-02 | Références externes stables des employés, magasins, tournées et livraisons ; magasins multiroutes | SE, Umanico, logistique ; import/identité. |
| DBQ-03 | Sens Dlv.Cube, #SKU, heures Alpha List, disponibilité X/pm/soir/congé | SE/logistique ; mapping Excel, éviter interprétations inventées. |
| DBQ-04 | Plusieurs services OVER/DELIVERY même jour, lien retour, report et date de livraison différente | SE/REP ; règles de services et affectations. |
| DBQ-05 | Début/fin du temps payé, pauses, attente, heures supplémentaires, arrondis, sessions de nuit | Umanico ; bloque calcul paie réel. |
| DBQ-06 | GPS autorisé, détours, trajets incomplets, covoiturage, taux daté, fréquence, règles d'arrondi | Umanico ; bloque remboursement réel. |
| DBQ-07 | Périodes, format export, rapprochement et correction après export, intégration TripLog | RP ; définir clés fournisseur et confirmation. |
| DBQ-08 | Justificatifs stationnement, devise, remboursement et politique de doublons | RP ; contenu et décisions. |
| DBQ-09 | Politique photos, qualité, mentorat, conservation et confidentialité | Partenaires ; accréditation pilote. |
| DBQ-10 | Hébergement, propriété et traitement des données, accès support, rétention, résidence | Responsables désignés ; sécurité et conformité. |
| DBQ-11 | Payeur SaaS, métriques utilisateurs actifs et données admissibles pour IA | Fondateur/partenaires ; P2 et gouvernance. |

## 14. Synthèse et suite du projet

Ce modèle est cohérent avec l'objectif de centraliser d'abord les opérations terrain actuellement réparties entre Excel et WhatsApp, puis la préparation administrative actuellement gérée avec TripLog et les courriels. La séparation des services collectifs et faits individuels est au cœur de la conception. Les données des partenaires restent isolées, l'évolution du planning est historisée et les corrections ne doivent pas effacer les faits.

**Décisions de conception prises dans ce document (propositions) :** 81 tables cibles normalisées par domaine, UUID, instantanés de planning et de paie, observations de livraison distinctes, états opérationnels séparés des états de qualité/paie, identités d'affectations stables, RLS et habilitations datées, médias privés et outbox. Pour les versions physiques, les migrations et contraintes détaillées restent à créer et tester ; ajuster selon les décisions ouvertes plutôt que figer toutes les tables dès le MVP.

**Prochaine étape recommandée :** réaliser les diagrammes UML (cas d'utilisation, classes par module, séquences publication/IN–OUT/incident/pointage/paie) puis transformer le modèle DB-00 à DB-04 en migrations PostgreSQL/Alembic et seeds synthétiques, avec tests automatisés, avant tout pilote réel.

**MerchGo Technologies — Centraliser. Automatiser. Optimiser.**
