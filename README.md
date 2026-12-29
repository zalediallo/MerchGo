# MerchGo Technologies

Plateforme collaborative de gestion des opérations de merchandising

**Dossier de projet entrepreneurial, fonctionnel et technique**<br>
Porteur du projet : Mohameth Ba, Mamadou Saliou Diallo<br>
Marché initial : Québec, Canada<br>
Partenaires potentiels : Umanico et Coca-Cola<br>
Version 1.0 — 29 décembre 2026<br>
Statut : conception et validation des besoins<br>

*Document de travail interne — aucun partenariat confirmé*

## Sommaire et guide de lecture
1. Résumé exécutif et positionnement
2. Analyse de l’existant (AS-IS)
3. Acteurs, responsabilités et collaboration
4. Processus cible et règles de planification
5. Gestion des routes, services et importations
6. Application terrain : visites et communication
7. Administration : temps, déplacements et dépenses
8. Disponibilités, formation et qualité
9. Architecture technique et modèle de données
10. Sécurité, confidentialité et fiabilité
11. Modèle économique et budget
12. Feuille de route MVP et critères de recette
13. Partenariat pilote, indicateurs et risques
14. Questions ouvertes, sources et prochaines étapes

### Convention de lecture

| **Statut**    | **Signification**                                                                                                                                              |
|---------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Confirmé (C)  | Déclaré par le porteur du projet au sujet de son équipe actuelle, ou observé dans les extraits Excel déjà analysés. Ne constitue pas un audit de l’entreprise. |
| Proposé (P)   | Choix fonctionnel, technique ou commercial pour la future plateforme, à valider.                                                                               |
| Hypothèse (H) | Information incertaine ou estimation à vérifier avant toute décision.                                                                                          |

## 1. Résumé exécutif et positionnement

MerchGo Technologies est un projet de logiciel SaaS B2B spécialisé dans la gestion des équipes de merchandising. Son objectif est de réunir dans une même plateforme les opérations aujourd’hui réparties entre Excel, WhatsApp, TripLog et les courriels de justificatifs. Le projet vise d’abord à accompagner les agences et leurs clients, non à recruter ou placer du personnel.

Le premier cas d’usage envisagé est la collaboration entre Umanico, employeur des marchandiseurs, et Coca-Cola, dont le Sales Executive organise les interventions sur le terrain. Une application mobile permettra aux marchandiseurs de travailler avec un planning unique, tandis que des portails web distincts faciliteront le suivi opérationnel et administratif.

### Proposition de valeur (P)

- Pour le Sales Executive : préparer et publier le planning ordonné, suivre les visites, modifier les affectations et retrouver les photos par magasin.

- Pour le représentant : consulter sa route, soumettre les besoins OVER et commenter les anomalies photographiques.

- Pour le marchandiseur : accéder aux magasins et aux collègues affectés, communiquer, déclarer IN/OUT, pointer, suivre le kilométrage et transmettre les justificatifs.

- Pour Umanico : consolider les données nécessaires à la préparation de la paie et aux remboursements, sans remplacer nécessairement son logiciel de paie.

### Vision et périmètre

La priorité est un logiciel de gestion opérationnelle fiable, commercialisable auprès de différentes organisations. Les recommandations intelligentes, l’OCR avancé et la vision par ordinateur viendront progressivement. La marketplace de merchandising à la demande, envisagée à plus long terme, ne fait pas partie du MVP et dépendra des engagements commerciaux.

### Profil du porteur

Mamadou Saliou Diallo associe une formation de maîtrise en informatique à l’Université de Montréal, des compétences en Python, traitement documentaire, IA et cloud, et une expérience de terrain en merchandising chez Coca-Cola via Umanico. Cette connaissance du métier motive la conception du produit.

## 2. Analyse de l’existant (AS-IS)

Les observations suivantes proviennent des échanges avec le porteur et des extraits Excel analysés précédemment. Elles concernent son contexte de travail ; leur généralisation à toutes les équipes d’Umanico ou de Coca-Cola n’est pas établie.

| **Canal actuel (C)** | **Usage observé**                                                                              | **Limite potentielle (H)**                                        |
|----------------------|------------------------------------------------------------------------------------------------|-------------------------------------------------------------------|
| Excel quotidien      | Planning par travailleur, magasins dans l’ordre, indicateur OVER ou heure de livraison.        | Relecture manuelle et mise à jour difficile en cas de changement. |
| Alpha List Excel     | Liste logistique de livraisons, magasins, heures d’arrivée et indicateurs de volume.           | Rapprochement des fichiers et estimation de charge à valider.     |
| WhatsApp             | Communauté par route/représentant ; groupe par magasin ; messages IN/OUT, photos et consignes. | Historique dispersé entre groupes et données de pointage.         |
| TripLog              | Punch In au premier magasin, Punch Out journalier, pause en commentaire, GPS entre magasins.   | Données séparées des visites et photos.                           |
| Courriel             | Envoi des tickets de stationnement au responsable de la paie Umanico.                          | Suivi des justificatifs distinct de la feuille de temps.          |

### Données Excel déjà observées (C)

« Horaire 29 dec .xlsx » : feuilles HORAIRE WILSON HCG (planning) et DISPONIBILITÉ EMPLOYÉ (jours, ville et indications d’absence). « Copie de Montreal Alpha List Dec 29 BK.xlsx » : 167 lignes de commandes, 155 identifiants de clients distincts et 26 Tour ID, selon l’analyse antérieure. Les champs Dlv.Cube et \#SKU sont présents, mais leurs unités et leur sens exact restent à confirmer.

Pour deux magasins communs, l’heure Alpha List et l’heure du planning différaient (10 h 16 contre 11 h 15 ; 11 h 38 contre 13 h 00). Cela ne prouve pas une marge de sécurité : la cause reste à vérifier. Les identités, contacts et données détaillées des fichiers ne sont pas reproduits ici.

## 3. Acteurs, responsabilités et collaboration

| **Acteur**                | **Responsabilité observée (C)**                                                                               | **Accès cible (P)**                                                               |
|---------------------------|---------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| Umanico                   | Employeur ; récupère heures et km TripLog pour la paie ; reçoit les tickets par mail.                         | Dossiers, feuilles de temps, km, frais, exports et accès opérationnel autorisé.   |
| Sales Executive Coca-Cola | Crée communautés/routes et groupes magasins ; planifie, affecte, ordonne, réoriente et organise la formation. | Gestion opérationnelle de son périmètre, publication et incidents.                |
| Représentant Coca-Cola    | Route commerciale ; transmet les besoins OVER ; intervient sur les anomalies selon le contexte.               | Magasins de sa route, demandes OVER, photos et commentaires.                      |
| Marchandiseur Umanico     | Exécute les services, suit l’ordre, déclare IN/OUT, photos, pointage, pauses, km et tickets.                  | Planning individuel et collectif autorisé, interventions et données personnelles. |
| MerchGo Technologies      | Futur fournisseur SaaS, sans partenariat conclu.                                                              | Administration technique limitée, support et maintenance sous contrôle.           |

### Collaboration interentreprises (P)

Les deux organisations disposent d’espaces distincts. Une relation de partenariat autorisée relie les utilisateurs et données nécessaires à une équipe ou un contrat. Le Sales Executive n’accède pas par défaut aux salaires, aux justificatifs de remboursement ni aux données RH sensibles ; Umanico ne reçoit que les informations opérationnelles nécessaires et autorisées.

Une route commerciale est un ensemble de magasins associé à un représentant. Elle ne doit pas être confondue avec une tournée de livraison (Tour ID) ou le parcours quotidien ordonné d’un marchandiseur.

### Décision structurante

Le Sales Executive conserve la décision finale pour les affectations, l’ordre des visites, les changements en journée et la formation. Le logiciel n’impose ni créneaux horaires de merchandising ni affectation automatique dans le MVP.

## 4. Processus cible et règles de planification

### Préparation quotidienne (P)

- Importer le planning Excel existant et, si utile, l’Alpha List ; contrôler les correspondances, les doublons et les lignes ambiguës.

- Consulter les demandes OVER des représentants et les disponibilités calculées à partir des jours habituels et exceptions.

- Créer ou modifier les affectations ; indiquer l’ordre individuel des magasins et le service.

- Vérifier les conflits et publier le planning. Chaque travailleur reçoit une notification et consulte son parcours, ses collègues et leurs affectations autorisées.

### Règles métier confirmées

| **ID** | **Règle**                                                                                                                                        |
|--------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| R01    | Planning quotidien défini et publié actuellement via Excel par le Sales Executive ; ordre des lignes à respecter.                                |
| R02    | Deux à trois magasins par jour en général, sans plafond obligatoire indiqué.                                                                     |
| R03    | Plusieurs travailleurs peuvent intervenir au même magasin ; chacun peut avoir plusieurs magasins et connaître les affectations de ses collègues. |
| R04    | L’heure de livraison est une information logistique, distincte de l’heure réelle IN/OUT ; aucun créneau de travail proposé ou imposé.            |
| R05    | Le Sales Executive décide des changements ; les collègues ne réordonnent pas eux-mêmes le parcours.                                              |
| R06    | Un service OVER ne nécessite pas de livraison ; le représentant transmet le besoin au Sales Executive.                                           |

### Exemple fictif d’affectation

| **Ordre** | **Magasin / type**   | **Livraison**  | **Équipe**          |
|-----------|----------------------|----------------|---------------------|
| 1         | Magasin A / OVER     | Sans livraison | Mamadou, collègue A |
| 2         | Magasin B / Delivery | 11 h 15        | Mamadou, collègue B |
| 3         | Magasin C / Delivery | 13 h 00        | Mamadou, collègue A |

## 5. Gestion des routes, services et importations

| **Module (P)**                | **Fonctionnalités essentielles**                                                                                                               |
|-------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| Organisations et utilisateurs | Invitations, rôles, relations Umanico–Coca-Cola, équipes et périmètres.                                                                        |
| Routes et magasins            | Répertoire, identifiant stable, adresse, association route–magasin, espace de discussion, documents et historique.                             |
| Delivery                      | Service de mise en rayon des produits nouvellement livrés ; heure prévue et données de livraison disponibles.                                  |
| OVER                          | Réapprovisionnement depuis la réserve, indépendamment d’une livraison. Demande par représentant ; décision et affectation par Sales Executive. |
| Planning collaboratif         | Vue par travailleur, par magasin et par équipe ; ordre individuel ; brouillons, publication, notifications et versions.                        |
| Import Excel                  | Lecture des deux formats, prévisualisation, rapprochement, réconciliation et validation avant écriture.                                        |

### Flux d’import et qualité des données (P)

L’import Alpha List conserve les identifiants logistiques, le client, l’adresse, l’heure d’arrivée et les valeurs Dlv.Cube / \#SKU sans les interpréter prématurément. Le planning utilise l’ordre des magasins pour chaque personne et distingue OVER d’une heure de livraison.

Le parseur doit gérer cellules fusionnées, blocs de travailleurs, congés, valeurs vides, variations orthographiques, identifiants avec zéros initiaux et formats horaires. Le rapprochement privilégie un identifiant magasin stable ; une correspondance ambiguë est proposée à l’utilisateur plutôt que fusionnée automatiquement. Conserver la date, la version source, les erreurs et le résultat de l’import ; réimporter sans doublons.

### Demandes OVER (P)

Le représentant soumet une demande depuis son magasin : date souhaitée, commentaire et priorité facultative. Le Sales Executive peut la retenir, la reporter ou la refuser puis affecter une équipe. Les statuts de demande, du service et de la visite individuelle sont distincts.

## 6. Application terrain : visites et communication

### Parcours quotidien (C → P)

Le travailleur pointe au premier magasin puis signale IN et OUT dans chaque groupe. MerchGo propose un premier IN pouvant déclencher le Punch In après confirmation ; le pointage journalier reste indépendant des visites. À chaque magasin, le travailleur effectue IN, réalise le service, transmet les photos, puis OUT. En fin de journée, il déclare sa pause et clôture son Punch Out.

| **Module**            | **Comportement cible (P)**                                                                                                                                  |
|-----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Visites individuelles | Enregistrer IN/OUT horodatés, durée de présence, événements de discussion et état de visite. Autoriser un retour ultérieur sans écraser la première visite. |
| Messagerie            | Espace par route (annonces) et par magasin (messages, photos, documents, consignes). Notifications ciblées et recherche.                                    |
| Photos                | Envoi multiple depuis caméra ou galerie ; catégories rayon après remplissage et réserve ; association automatique à magasin, service, visite, auteur, date. |
| Incidents             | Signalement de livraison absente/retardée ; possibilité d’appeler ; instruction du Sales Executive, notification et accusé de lecture.                      |
| Planning dynamique    | Réordonner, ajouter, reporter ou annuler une affectation après publication ; conserver l’ancienne version et les données déjà enregistrées.                 |

### Scénario de livraison non effectuée

Le marchandiseur arrive et constate l’absence de livraison. Il signale l’incident ou appelle le Sales Executive. Ce dernier lui communique la conduite à tenir, éventuellement en amont via une notification. Dans MerchGo, le responsable peut modifier le parcours et notifier uniquement les personnes concernées. L’attente, la visite et les déplacements réellement effectués restent enregistrés ; aucune annulation ne supprime leurs traces.

### Critères de réussite

Un travailleur voit le dernier planning publié et ses collègues ; les équipes voient les événements IN/OUT autorisés sans géolocalisation permanente ; aucune perte de photo en cas de réseau faible ; toute réaffectation conserve son auteur et son heure.

## 7. Administration : temps, déplacements et dépenses

| **Module**          | **Règles confirmées et proposition**                                                                                                                                      |
|---------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Pointage journalier | C : Punch In au premier magasin et Punch Out en fin de journée. P : session horodatée, corrections tracées, aperçu de la feuille de temps.                                |
| Pauses              | C : commentaire au Punch Out. P : durée structurée et commentaire ; règles de déduction/rémunération configurées après validation Umanico.                                |
| Kilométrage GPS     | C : TripLog détecte automatiquement ; uniquement entre magasins, hors domicile. P : mesurer les trajets admissibles, les associer à OUT/IN, gérer détours et corrections. |
| Stationnement       | C : ticket envoyé par mail au responsable de la paie. P : photo/PDF, montant, date, magasin, justificatif, statut et vérification.                                        |
| OCR                 | P : préremplir date/montant/fournisseur du reçu ; correction par le travailleur ; validation humaine et détection des doublons.                                           |
| Préparation paie    | C : Umanico récupère directement temps et km dans TripLog. P : rapports journaliers/hebdomadaires, validation, CSV/Excel et intégration ultérieure au système existant.   |

### Illustration journalière (P)

| **Donnée**                       | **Exemple fictif**                    |
|----------------------------------|---------------------------------------|
| Punch In / Punch Out             | 08 h 00 / 16 h 30                     |
| Durée brute / pause déclarée     | 8 h 30 / 30 min                       |
| Temps net estimatif              | 8 h 00, si la pause est non rémunérée |
| Visites / kilomètres admissibles | 3 magasins / 17 km                    |
| Stationnement                    | 8,50 \$ CAD ; justificatif soumis     |

Le trajet du domicile au premier magasin et le retour après le dernier magasin sont exclus. L’arrêt GPS doit notamment être possible avant le trajet personnel. Aucun salaire net ni paiement automatique ne sera généré dans le MVP. Les taux, périodes de paie, heures supplémentaires et règles d’attente restent à convenir.

## 8. Disponibilités, formation et qualité

### Disponibilités et intégration

- C : les jours habituels sont proposés lors de l’entretien ; le travailleur avise le responsable une semaine avant une indisponibilité.

- P : enregistrer un horaire hebdomadaire récurrent et les exceptions datées ; avertir en cas de préavis court sans bloquer maladie ou urgence ; exposer seulement la disponibilité nécessaire aux responsables.

- C : le Sales Executive associe un nouveau marchandiseur à un collègue expérimenté pendant une durée précise.

- P : configuration formateur/apprenant et période ; proposer un parcours commun, synchroniser les changements après validation ; conserver pointage, frais et km individuels. La checklist de compétences et la confirmation de fin de formation sont facultatives.

### Contrôle qualité par exception

C : les responsables interviennent lorsqu’ils constatent des anomalies dans les photos ; aucune validation systématique de chaque intervention n’a été décrite.

P : commentaire lié à une photo, annotation facultative de la zone concernée, catégorie d’anomalie, instruction de correction et suivi des signalements. Un OUT peut terminer une visite même si une anomalie reste ouverte ; absence de signalement ne vaut pas certification de qualité.

### Intelligence artificielle progressive (P)

| **Capacité**               | **Approche et garde-fou**                                                                                                                                     |
|----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Vision des rayons/réserves | Détection de produits et espaces vides ; comparaison à un planogramme autorisé. Ne pas déduire le stock total ou la faute d’un travailleur d’une photo seule. |
| Charge de travail          | H : dépend notamment du volume livré. Confirmer les unités et règles ; collecter les heures-personnes et distinguer attente/présence/productivité.            |
| Optimisation et assistant  | OR-Tools pour contraintes, modèles de régression si données suffisantes, assistant de reporting et recherche avec droits d’accès ; décision finale humaine.   |

## 9. Architecture technique et modèle de données

Proposition : architecture modulaire, multi-tenant et collaborative. Le MVP privilégie un monolithe modulaire plutôt que des microservices prématurés. Les versions et fournisseurs restent à choisir après le cadrage des intégrations.

| **Couche**          | **Choix proposé**                                                                                             |
|---------------------|---------------------------------------------------------------------------------------------------------------|
| Mobile              | React Native / Expo : Android et iOS, mode hors connexion SQLite, caméra, notifications et GPS.               |
| Web                 | Next.js / TypeScript : portails Sales Executive, représentant, Umanico et administration technique.           |
| API et données      | FastAPI / Python ; PostgreSQL (Supabase), PostGIS si besoin ; Supabase Auth et Realtime.                      |
| Photos et documents | Stockage objets privé (Supabase Storage ou Google Cloud Storage), URL temporaires et compression.             |
| Intégrations        | Import XLSX Python (openpyxl), exports CSV/XLSX, API de paie si autorisée ; cartographie et OCR selon budget. |
| Exploitation        | Docker, Google Cloud Run, GitHub Actions, Pytest, tests de bout en bout ; journaux, métriques, sauvegardes.   |

### Flux technique cible

Application mobile / portails web → authentification et API → services métier → PostgreSQL et stockage privé. Notifications et événements temps réel alimentent le planning et les discussions ; les tâches asynchrones traitent imports, photos, rapports et OCR.

### Entités et relations principales

| **Domaine**    | **Entités logiques**                                                                                                                     |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------|
| Identité       | organizations, users, memberships, partnerships, teams, permissions                                                                      |
| Référentiel    | clients, routes, stores, route_stores, deliveries                                                                                        |
| Planification  | weekly_work_patterns, unavailability_requests, service_requests, daily_schedules, store_services, service_assignments, schedule_versions |
| Terrain        | store_visits, visit_photos, store_messages, operational_incidents, quality_issues                                                        |
| Administration | work_sessions, breaks, mileage_logs, expense_claims, expense_receipts, timesheets, payroll_exports, training_assignments, audit_logs     |

Une affectation relie service, travailleur, planning et ordre de passage ; visites, sessions, trajets et frais restent individuels. Clés étrangères et contraintes de portée à détailler.

## 10. Sécurité, confidentialité et fiabilité

### Exigences proposées

- Authentification sécurisée, moindre privilège, séparation des organisations, autorisations par relation commerciale, équipe, route et magasin. Contrôles côté serveur et tests d’isolation ; aucune confiance dans les identifiants fournis par le client.

- Chiffrement en transit et au repos, stockage privé, liens temporaires, politique de conservation et suppression, sauvegardes testées, audit des accès et modifications.

- GPS activé uniquement pour les déplacements professionnels nécessaires ; exclure déplacements personnels, domicile et congés. Prévoir arrêt du suivi, transparence, correction et diagnostic de mesure incomplète.

- Synchronisation hors connexion : identifiants d’événements uniques, reprises idempotentes, horodatage et résolution des conflits ; file locale protégée et téléversements réessayables.

- Validation des imports et fichiers, limites de taille, contrôles de type, journalisation sans données sensibles, gestion des incidents de sécurité et révocation des accès.

### Risques techniques particuliers

Le GPS en arrière-plan peut être interrompu par le système mobile, la batterie, les permissions ou la fermeture forcée. Tester sur appareils réels Android/iOS, vérifier les distances et prévoir une correction de trajet documentée ; ne pas présenter une mesure incomplète comme exacte.

### Cadre de confidentialité à valider

Avant un pilote, déterminer avec les parties les responsabilités, finalités, durée de conservation, hébergement, accès, transfert et traitement des renseignements personnels. Faire valider la conformité aux obligations applicables au Québec (dont la Loi 25), les clauses de confidentialité et de propriété intellectuelle, ainsi que les autorisations d’utilisation des photos, fichiers et données. Ce dossier n’est pas un avis juridique.

Développer avec données synthétiques et matériel personnel, hors temps de travail ; aucun accès aux systèmes de production, import de données internes ou entraînement IA sans autorisation explicite. Aucun classement disciplinaire automatique à partir des alertes ou photos.

## 11. Modèle économique et budget

Modèle proposé : abonnement B2B par travailleur actif, facturé à l’agence ou au client opérationnel selon le contrat. Umanico serait le premier prospect ; Coca-Cola pourrait bénéficier d’accès opérationnels autorisés ou devenir client distinct après accord. MerchGo ne facture pas les heures des marchandiseurs.

| **Forfait (H)** | **Prix / actif / mois** | **Périmètre indicatif**                              |
|-----------------|-------------------------|------------------------------------------------------|
| Essentiel       | 9 \$                    | Planning, communication, photos, IN/OUT              |
| Pro             | 15 \$                   | Essentiel + temps, GPS, dépenses et rapports         |
| Entreprise      | 25 \$                   | Pro + intégrations, assistance et fonctions avancées |

Tarifs hypothétiques en CAD, non validés ; définir utilisateur actif, minimum contractuel, SLA, stockage et politique d’intégration. Revenus complémentaires possibles : installation, formation, support premium, modules IA et intégrations.

| **Actifs à 15 \$/mois** | **MRR (CAD)** | **ARR (CAD)** |
|-------------------------|---------------|---------------|
| 50                      | 750 \$        | 9 000 \$      |
| 100                     | 1 500 \$      | 18 000 \$     |
| 250                     | 3 750 \$      | 45 000 \$     |
| 500                     | 7 500 \$      | 90 000 \$     |
| 1 000                   | 15 000 \$     | 180 000 \$    |

### Budget initial hypothétique (CAD)

| **Poste**                                 | **Montant** |
|-------------------------------------------|-------------|
| Formalités, juridique et conformité       | 4 000 \$    |
| Prototype, domaine et équipements de test | 1 700 \$    |
| Infrastructure et API                     | 2 200 \$    |
| Prospection et imprévus                   | 2 500 \$    |
| Total                                     | 10 400 \$   |

Hypothèse de développement par le fondateur, hors rémunération, embauches, taxes et intégrations complexes. Les revenus sont bruts avant coûts ; aucun effectif réel, devis ou contrat n’est supposé connu.

## 12. Feuille de route MVP et critères de recette

| **Phase (P)**      | **Durée indicative** | **Livrables**                                                                                                                                               |
|--------------------|----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 0 — Cadrage        | 2 semaines           | Entretiens, données autorisées, règles opérationnelles et administratives, périmètre pilote.                                                                |
| 1 — Conception     | 2 semaines           | Prototype, parcours, maquette des droits, modèle de données et backlog.                                                                                     |
| 2 — MVP opérations | 6 semaines           | Comptes, routes, magasins, import planning, Alpha List, OVER, disponibilités, affectations ordonnées, notifications, IN/OUT, photos, messages et incidents. |
| 3 — Administration | 4 à 6 semaines       | Punch In/Out, pauses, GPS, tickets, exports ; prototype OCR ; formation de terrain.                                                                         |
| 4 — Pilote         | 4 semaines           | Tests terrain, formation utilisateurs, comparaison avec outils existants, corrections.                                                                      |
| 5 — Évolution      | Après pilote         | Intégrations, analyses avancées, IA, optimisation, extension multi-clients.                                                                                 |

### Critères de recette prioritaires

- Import d’un planning fictif : ordre et types OVER/Delivery préservés ; doublons ou erreurs signalés avant publication.

- Planning : plusieurs travailleurs par magasin, vue des collègues, disponibilité et changements versionnés ; notification ciblée.

- Visite : IN/OUT individuels, photo rayon/réserve liée au magasin, incident et retour ultérieur conservés.

- Administration : pause et commentaire au Punch Out, km seulement entre magasins, ticket associé au travailleur ; export exact et corrections historisées.

- Sécurité : accès hors périmètre refusés et événements hors connexion synchronisés sans doublon.

Les durées supposent un périmètre maîtrisé et la disponibilité d’utilisateurs pilotes ; elles ne constituent ni engagement de livraison ni estimation contractuelle.

## 13. Partenariat pilote, indicateurs et risques

### Proposition de collaboration

MerchGo propose un pilote réversible avec Umanico et des responsables Coca-Cola autorisés : 5 à 10 marchandiseurs, un Sales Executive, un ou deux représentants et un responsable paie, pendant 30 jours. Commencer par un prototype synthétique, puis un environnement pilote après autorisations. Maintenir les outils existants en parallèle au départ.

| **Partie** | **Contribution envisagée (P)**                                                                                       |
|------------|----------------------------------------------------------------------------------------------------------------------|
| MerchGo    | Prototype, configuration, formation, support, sécurité, mesure des résultats et corrections.                         |
| Umanico    | Sponsor administratif, responsables paie, exigences de remboursement, équipe pilote et validation des exports.       |
| Coca-Cola  | Sponsor opérationnel, Sales Executive et représentants, validation du workflow et des accès aux données logistiques. |

### Indicateurs de réussite (objectifs à négocier)

| **Indicateur**                   | **Méthode / cible hypothétique**                                                                       |
|----------------------------------|--------------------------------------------------------------------------------------------------------|
| Adoption                         | Utilisateurs actifs sur participants ; \> 80 %                                                         |
| Centralisation des photos        | Proportion des visites pilotes avec photos accessibles ; viser 100 % des visites documentées           |
| Temps administratif              | Mesure avant/après sur une semaine ; viser −30 %                                                       |
| Temps de production des rapports | Mesure avant/après ; viser −50 %                                                                       |
| Fiabilité                        | Écarts heures/km entre systèmes, imports erronés, incidents non livrés ; objectif fixé après référence |

### Risques et mesures

Adoption : démonstration et pilote limité. GPS : tests et correction. Intégration : exports plutôt que dépendance API initiale. Confidentialité : accords et contrôle d’accès. Concurrence : comparer les besoins auprès des décideurs. Finances : limiter les coûts fixes avant contrat. Les objectifs ne sont pas des résultats obtenus.

## 14. Questions ouvertes, sources et prochaines étapes

### Points à confirmer avant le développement détaillé

- Alpha List : rôle exact dans le planning, unités et sens de Dlv.Cube / \#SKU, cause des écarts d’horaires, mécanisme de partage et possibilité d’intégration.

- Affectation : influence réelle des caisses/palettes, règles de capacité, périmètre route–travailleur et gestion des exceptions à l’ordre.

- Administration : taux kilométrique, règles de pauses et d’attente, procédure de correction, frais admissibles, logiciel de paie et formats d’export.

- Disponibilité/formation : destinataire du préavis, circuit de validation, durée et suivi du mentorat, règles en cas de véhicule partagé.

- Accès et qualité : personnes autorisées, politique de photos, durée de conservation, processus de correction et clôture des anomalies.

- Commercial : décideurs, budget, contrat, propriété intellectuelle, responsabilité des données, critères d’acceptation du pilote.

### Sources et niveau de preuve

Source primaire : échanges avec Mamadou Saliou Diallo sur les pratiques de son équipe, consolidés au 29 décembre 2026. Sources documentaires : extraits et statistiques des fichiers « Horaire 29 dec .xlsx » (deux feuilles) et « Copie de Montreal Alpha List Dec 29 BK.xlsx » (Sheet1), analysés plus tôt dans la conversation. Les données originales n’ont pas été reproduites ni réanalysées pour ce dossier.

Aucun entretien avec les décideurs, accès aux systèmes, audit de marché, test GPS, devis fournisseur ou accord contractuel n’a été réalisé. Les caractéristiques futures sont des propositions et les estimations commerciales des hypothèses.

### Prochaines décisions

1\. Valider ce dossier avec le porteur. 2. Préparer une maquette et une démonstration synthétique. 3. Rencontrer Umanico et obtenir l’autorisation de solliciter les interlocuteurs Coca-Cola. 4. Définir un cahier des charges détaillé, le pilote et les critères contractuels de réussite.

MerchGo Technologies — Centraliser. Automatiser. Optimiser.
