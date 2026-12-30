# MerchGo Technologies — Cahier des charges fonctionnel

> **Version :** 1.0 — 29 décembre 2026  
> **Porteur :** Mohameth Ba, Mamadou Saliou Diallo  
> **Statut :** proposition à valider avec les parties prenantes  
> **Marché initial :** Québec, Canada  
> **Partenaires envisagés :** Umanico et Coca-Cola (aucun accord confirmé)  
> **Document associé :** dossier de projet MerchGo Technologies, version 1.0.

## Sommaire

1. Objet et périmètre
2. Acteurs et permissions
3. Référentiel des règles métiers
4. Parcours métier cible
5. Spécification des modules fonctionnels (M01 à M19)
6. États et transitions métiers
7. Dictionnaire des objets fonctionnels
8. Écrans attendus par profil
9. Exigences transversales et non fonctionnelles
10. Scénarios de recette de bout en bout
11. Priorités et planification des livraisons
12. Décisions à valider
13. Sources, limites et suite du projet

## 1. Objet et périmètre

MerchGo Technologies est une plateforme SaaS B2B collaborative de gestion du merchandising. Elle centralise les tâches aujourd'hui réparties entre Excel (planning et données de livraison), WhatsApp (routes, groupes magasins, messages IN/OUT et photos), TripLog (heures et kilomètres) et courriel (tickets de stationnement). Elle ne recrute pas les travailleurs et ne remplace pas le logiciel de paie dans sa première version.

Le cahier des charges spécifie ce que le produit doit permettre aux acteurs de faire, les règles à respecter et la manière de vérifier les résultats. Il sert de référence à la conception UX, au cahier des charges technique, au backlog et aux tests.

### 1.1 Convention de lecture

- **C — Confirmé :** pratique décrite par le porteur dans son équipe ou observée auparavant dans les extraits Excel. Ce n'est pas une validation institutionnelle.
- **P — Proposé :** comportement cible recommandé pour MerchGo, à valider avant développement.
- **H — Hypothèse :** information non confirmée ; aucune automatisation ne doit en dépendre sans clarification.
- **P0 — MVP opérationnel :** indispensable au premier produit utilisable.
- **P1 — Extension administrative :** indispensable avant remplacement de TripLog et des courriels de dépenses ; le pilote complet doit couvrir ces fonctionnalités.
- **P2 — Évolution :** fonctionnalités avancées, après validation du socle.

Toutes les exigences fonctionnelles numérotées **EF-…** ci-dessous sont des propositions (P), même lorsqu'elles traduisent une règle métier confirmée. Les priorités et statuts sont des choix de conception, non des engagements des partenaires.

### 1.2 Objectifs

1. Donner au Sales Executive une vue unique des travailleurs, magasins, livraisons, demandes OVER et interventions.
2. Donner aux marchandiseurs un parcours quotidien ordonné, la liste des collègues et leurs affectations autorisées.
3. Conserver la logique route commerciale → magasin → espace de communication tout en structurant les événements et photos.
4. Transmettre à Umanico les données de temps, kilomètres et dépenses utilisables pour la préparation de la paie.
5. Permettre des corrections et changements traçables, sans perdre les événements de terrain.
6. Créer un socle réutilisable pour plusieurs agences et leurs entreprises clientes, avec isolation et partage explicite.

### 1.3 Hors périmètre initial

Marketplace à la demande, recrutement automatisé, traitement intégral de la paie et virements, facturation du travail de merchandising, remplacement du système logistique Coca-Cola, surveillance GPS continue, évaluation disciplinaire automatisée, reconnaissance exhaustive du stock à partir des photos, génération autonome du planning.

## 2. Acteurs et permissions

### 2.1 Rôles

| Rôle | Organisation | Mission principale |
|---|---|---|
| Administrateur d'agence (AA) | Umanico | Gérer les comptes employés et les périmètres autorisés |
| Responsable administratif/paie (RP) | Umanico | Vérifier les heures, kilomètres et justificatifs ; exporter |
| Sales Executive (SE) | Coca-Cola | Planifier, affecter, ordonner, réorienter et superviser les équipes |
| Représentant (REP) | Coca-Cola | Suivre ses magasins, demander des OVER et commenter les anomalies |
| Marchandiseur (MAR) | Umanico | Consulter son parcours, réaliser les visites et déclarer ses données |
| Formateur (MAR-F) | Umanico | Marchandiseur avec relation de mentorat temporaire |
| Administrateur MerchGo (AM) | MerchGo | Configurer le service et assister les clients, sans accès métier permanent |

### 2.2 Matrice d'accès proposée

L = lecture ; G = gestion ; S = soumission de ses propres données ; — = aucun accès par défaut. L'accès est toujours limité à l'organisation, à la relation commerciale et au périmètre autorisé. Les rôles ne suffisent jamais à eux seuls.

| Ressource / action | AA | RP | SE | REP | MAR | AM |
|---|---|---|---|---|---|---|
| Comptes agence / rattachements | G | L limité | L équipe | — | L propre | Support contrôlé |
| Routes et magasins | L autorisé | — | G | L route | L autorisé | Support contrôlé |
| Livraisons | L autorisé | — | G | L route | L affectations | — |
| Demandes OVER | — | — | G | S/G propres demandes | L affectations | — |
| Disponibilités | G autorisé | — | L équipe | — | S propre | — |
| Motifs privés d'absence | G restreint | — | — par défaut | — | L propre | — |
| Planning / ordre de passage | L autorisé | L utile | G | L route | L équipe autorisée | — |
| Visites / événements IN/OUT | L autorisé | L utile | L équipe | L route | S propres / L groupe | — |
| Messages et photos | L si accord | — | G équipe | G route | S/L groupes autorisés | — |
| Signalements qualité | L si accord | — | G | G route | S/L concernés | — |
| Incidents et réaffectations | L si accord | — | G | L route | S incident propre / L instructions | — |
| Formation | L/G RH autorisé | — | G | L si nécessaire | L propre / formateur assigné | — |
| Pointage et pauses | L autorisé | G | L seulement si accord | — | S propres | — |
| GPS détaillé / frais et tickets | — sauf mandat | G | — | — | S/L propres | — |
| Exports de paie | — sauf mandat | G | — | — | L propres récapitulatifs | — |
| Journaux d'accès et support | L propres droits | L propres actions | L propres actions | — | L propres corrections | G technique limité |

Une même personne peut cumuler des rôles autorisés. Un représentant ou un collègue ne peut pas consulter les salaires, justificatifs, données GPS détaillées ni motifs privés d'absence d'un travailleur. L'accès opérationnel de Coca-Cola aux données de l'agence doit être explicitement convenu. Le périmètre de visibilité des collègues vise le besoin professionnel, pas l'ensemble des effectifs de l'agence.

## 3. Référentiel des règles métiers

| ID | Statut | Règle |
|---|---|---|
| RM-01 | C | Umanico emploie les marchandiseurs ; le Sales Executive Coca-Cola dirige la planification opérationnelle. |
| RM-02 | C | Une communauté WhatsApp correspond à une route d'un représentant ; chaque groupe représente un magasin. |
| RM-03 | C | Le Sales Executive crée le planning quotidien et décide des affectations. |
| RM-04 | C | Les magasins sont parcourus dans l'ordre du fichier Excel ; toute modification relève du Sales Executive. |
| RM-05 | C | Un travailleur visite généralement 2 à 3 magasins par jour ; ce nombre n'est pas une limite absolue. |
| RM-06 | C | Plusieurs travailleurs peuvent être affectés au même magasin et chacun doit connaître les collègues et leurs magasins. |
| RM-07 | C | Delivery correspond aux produits nouvellement livrés ; OVER au réapprovisionnement depuis un stock antérieur, sans nouvelle livraison nécessaire. |
| RM-08 | C | Le représentant transmet le besoin OVER au Sales Executive. |
| RM-09 | C | L'heure de livraison est une information logistique, pas un créneau d'intervention à imposer. |
| RM-10 | C | À chaque magasin, le travailleur indique IN à l'arrivée et OUT au départ. |
| RM-11 | C | Les photos des rayons après remplissage et de la réserve sont envoyées au groupe magasin. |
| RM-12 | C | Le responsable commente les anomalies visibles ; pas de validation systématique décrite pour chaque intervention. |
| RM-13 | C | En cas de livraison absente ou retardée, le travailleur appelle le Sales Executive ou reçoit sa consigne par WhatsApp ; le SE peut changer le magasin. |
| RM-14 | C | Punch In journalier au premier magasin ; Punch Out à la fin du service journalier. |
| RM-15 | C | Les pauses sont indiquées sous forme de commentaire lors du Punch Out. |
| RM-16 | C | Le GPS détecte automatiquement les déplacements ; seuls les kilomètres entre magasins sont comptabilisés, hors domicile. |
| RM-17 | C | Umanico récupère les heures et kilomètres dans TripLog pour la paie. |
| RM-18 | C | Les tickets de stationnement sont adressés par mail au responsable de la paie Umanico. |
| RM-19 | C | Les jours habituels sont convenus lors de l'entretien ; indisponibilité signalée une semaine avant, dans le fonctionnement décrit. |
| RM-20 | C | Le Sales Executive associe temporairement le nouveau travailleur à un marchandiseur expérimenté pour sa formation. |
| RM-21 | H | Le nombre de marchandiseurs pourrait dépendre du volume livré (caisses/palettes). À confirmer. |
| RM-22 | H | L'Alpha List sert potentiellement à préparer le planning ; signification de Dlv.Cube et #SKU et écarts d'horaires à vérifier. |
| RM-23 | P | Evénements de visites, pointages, trajets et dépenses individuels ; galerie et communication collectives. |
| RM-24 | P | Les versions du planning et les faits historiques sont conservés même lors d'une annulation ou d'une réaffectation. |
| RM-25 | P | La disponibilité et le nombre de magasins déclenchent des avertissements, non des refus automatiques de travail ou de paiement. |
| RM-26 | P | Les informations de paie sont validées par Umanico ; aucun paiement automatique ni déduction non autorisée. |
| RM-27 | P | Pas de GPS en dehors des déplacements professionnels nécessaires ; pas de géolocalisation des collègues en temps réel par défaut. |
| RM-28 | P | L'absence de signalement ne prouve pas la conformité ; un contrôle qualité est distinct du statut opérationnel. |
| RM-29 | P | Routes commerciales, tournées de livraison (Tour ID) et parcours de visite individuel sont des objets distincts. |
| RM-30 | P | Une modification, correction ou import rejoué ne doit pas dupliquer ni effacer silencieusement des faits enregistrés. |

## 4. Parcours métier cible

### 4.1 Préparation du planning quotidien

1. Le SE importe le planning Excel existant ou le crée directement. Il peut importer séparément l'Alpha List.
2. Il consulte les demandes OVER, les disponibilités et les formations en cours.
3. Il sélectionne les services à réaliser et les travailleurs, puis définit l'ordre de visite de chacun.
4. MerchGo signale les conflits, les données manquantes et les magasins sans affectation.
5. Le SE vérifie et publie ; chaque travailleur reçoit un avis et consulte la version publiée.

### 4.2 Exécution d'un service journalier

1. Arrivée au premier magasin : le travailleur effectue Punch In et IN ; la plateforme peut proposer une action combinée confirmée.
2. Le travailleur effectue le service Delivery ou OVER, avec ses collègues.
3. Il transmet ses photos (rayons et réserve) à l'espace magasin puis effectue OUT.
4. Le suivi kilométrique démarre pour un déplacement professionnel vers un autre magasin ; il s'arrête à l'arrivée et associe le trajet aux deux visites.
5. Le travailleur répète les étapes dans l'ordre publié. Si un incident survient, il signale ou appelle et attend les consignes du SE.
6. Au dernier magasin, il effectue OUT puis Punch Out, indique sa pause ou son absence de pause et ajoute son commentaire. Il peut soumettre des justificatifs de stationnement associés à une visite ou à une date.
7. Le responsable paie consulte les feuilles de temps, distances et dépenses, traite les corrections, puis exporte ses données.

### 4.3 Contrôle qualité et nouvelle demande OVER

Le représentant ou le SE consulte les photos après intervention. S'il constate une anomalie, il répond à la photo concernée et, si nécessaire, demande une correction. Le représentant peut également décider de demander un futur OVER à partir de ses observations ; le SE décide de sa planification. Aucune validation systématique ni commande automatique d'OVER.

## 5. Spécification des modules fonctionnels

Pour chaque exigence : **ID** stable, priorité, comportement attendu, critère d'acceptation observable. Les critères ci-dessous doivent être implémentés sous forme de tests positifs et négatifs ; les paramètres non validés restent configurables.

### M01 — Organisations, authentification et utilisateurs

**Acteurs :** AA, AM, tous les utilisateurs. **Règles :** RM-01, RM-27.

| ID | Priorité | Exigence | Critère d'acceptation |
|---|---|---|---|
| EF-ORG-01 | P0 | Créer une organisation agence ou client, avec statut et contacts administratifs. | Deux organisations peuvent être créées sans partage implicite de données. |
| EF-ORG-02 | P0 | Établir une relation de collaboration agence-client avec périmètres, équipes et période de validité. | Un SE accède à une équipe partenaire autorisée, pas à une autre agence. |
| EF-ORG-03 | P0 | Inviter un utilisateur, activer/révoquer son compte et attribuer les rôles autorisés. | Un compte révoqué ne peut plus accéder aux nouvelles données ; l'historique est conservé. |
| EF-ORG-04 | P0 | Connexion, déconnexion, récupération de compte et protection des comptes privilégiés. | Un compte non authentifié ne peut consulter ni planning ni fichiers. |
| EF-ORG-05 | P0 | Profil employé : ID stable, nom, contacts professionnels, ville facultative, équipe, état actif/inactif et rôles. | Changer un nom ne modifie pas les liens aux événements passés. |
| EF-ORG-06 | P0 | Filtrer chaque lecture/écriture/export par le rôle et le périmètre effectif ; journaliser opérations sensibles. | Une tentative d'accès par ID direct à une ressource hors périmètre est refusée. |

### M02 — Routes commerciales et magasins

**Acteurs :** SE, REP, MAR. **Règles :** RM-02, RM-29.

| ID | Priorité | Exigence | Critère d'acceptation |
|---|---|---|---|
| EF-ROU-01 | P0 | Créer, modifier et archiver une route ; lui associer le représentant et le SE autorisés. | Les utilisateurs de la route A ne voient pas B sans habilitation. |
| EF-ROU-02 | P0 | Référencer un magasin : ID client/magasin, nom, chaîne, adresse, ville, coordonnées si autorisées, statut et consignes. | Deux magasins de même chaîne sont distingués par un identifiant stable. |
| EF-ROU-03 | P0 | Associer des magasins aux routes avec date d'effet ; gérer changement de représentant. | Le changement ne réattribue pas les photos historiques au nouveau périmètre sans règle d'accès. |
| EF-ROU-04 | P0 | Créer un espace route (annonces) et un espace magasin (discussion/galerie/instructions/historique). | L'ouverture d'un magasin donne accès uniquement à son espace autorisé. |
| EF-ROU-05 | P0 | Rechercher et filtrer par route, nom, ville ou numéro ; archiver sans effacer les interventions. | Un magasin archivé n'est plus proposé pour les nouvelles visites, mais son historique subsiste. |

### M03 — Importation Excel et gestion des livraisons

**Acteurs :** SE. **Règles :** RM-04, RM-07, RM-09, RM-22, RM-29, RM-30.

| ID | Priorité | Exigence | Critère d'acceptation |
|---|---|---|---|
| EF-IMP-01 | P0 | Importer un fichier XLSX de planning quotidien ; demander date et périmètre avant traitement. | Les blocs de travailleurs et leur ordre vertical de magasins sont reconnus sur le modèle synthétique. |
| EF-IMP-02 | P0 | Extraire travailleurs, magasins, adresses, villes, heure de livraison ou OVER, congés et lignes vides. | Une ligne OVER n'est pas interprétée comme une heure ; un congé ne crée pas de visite. |
| EF-IMP-03 | P0 | Importer séparément l'Alpha List et conserver ses identifiants et valeurs d'origine. | Les zéros initiaux et les heures restent intacts ; les valeurs Dlv.Cube/#SKU ne sont pas converties en caisses. |
| EF-IMP-04 | P0 | Prévisualiser nouvelles lignes, doublons, magasins ou travailleurs non reconnus, erreurs et correspondances. | Une correspondance ambiguë ne crée pas une affectation automatique ; le SE la résout. |
| EF-IMP-05 | P0 | Confirmer l'import avant écriture dans un brouillon ; offrir annulation avant validation. | Un import annulé n'altère aucun planning publié. |
| EF-IMP-06 | P0 | Historiser fichier, date de référence, version, auteur, résultat et erreurs ; réimporter sans doublons. | Deux imports identiques ne doublent ni livraisons ni affectations ; une différence est présentée. |
| EF-IMP-07 | P0 | Afficher les livraisons par magasin : heure prévue, statut déclaré si connu, indicateurs source ; gérer plusieurs livraisons. | L'heure du fichier planning et celle de l'Alpha List restent distinctes si elles diffèrent. |
| EF-IMP-08 | P1 | Importer le référentiel de disponibilités existant via une correspondance des codes validée. | Un code X ambigu est signalé, pas converti d'office en disponible. |

**Dictionnaire fonctionnel de l'Alpha List :** Shipping Order, Sales Organization, Shipping Point/Receiving Pt, Plan Number, Tour ID, Shipment Number, Seqno. in Tour, Route Item, Helper required, Customer, Name 1, Street, City, Arrival time, Dlv.Cube, #SKU. Les identifiants sont traités comme chaînes ; la date de livraison doit être fournie ou vérifiée. Le fichier ne détermine pas seul les magasins à servir.

### M04 — Services de merchandising et demandes OVER

**Acteurs :** REP, SE, MAR. **Règles :** RM-07, RM-08, RM-09.

| ID | Priorité | Exigence | Critère d'acceptation |
|---|---|---|---|
| EF-SRV-01 | P0 | Créer un service daté pour un magasin : type DELIVERY ou OVER, consignes et état. | Un OVER est créé sans identifiant de livraison ni heure obligatoire. |
| EF-SRV-02 | P0 | Relier un DELIVERY aux livraisons connues ou indiquer référence/heure inconnue à vérifier. | Une livraison manquante est visible ; le système n'invente pas une heure. |
| EF-SRV-03 | P0 | Soumettre une demande OVER : magasin de sa route, date souhaitée, commentaire, priorité facultative. | Le représentant peut demander un OVER uniquement dans son périmètre. |
| EF-SRV-04 | P0 | Consulter, retenir, reporter ou refuser les demandes ; ajouter une demande retenue au planning. | Retenir n'affecte aucun travailleur tant que le SE n'a pas publié. |
| EF-SRV-05 | P0 | Suivre les demandes et services ; notifier le représentant lors d'une décision. | Une demande reportée ne disparaît pas et garde son historique. |

### M05 — Disponibilités

**Acteurs :** AA, SE, MAR. **Règle :** RM-19, RM-25.

| ID | Priorité | Exigence | Critère d'acceptation |
|---|---|---|---|
| EF-DIS-01 | P0 | Enregistrer les jours de travail hebdomadaires habituels avec date d'effet. | L'horaire récurrent calcule les jours disponibles sans saisie hebdomadaire. |
| EF-DIS-02 | P0 | Déclarer une indisponibilité ponctuelle sur une période, journée ou partie de journée si nécessaire. | Un avis à moins de 7 jours reste transmissible et est identifié comme tardif. |
| EF-DIS-03 | P0 | Transmettre l'avis à l'interlocuteur autorisé et permettre son traitement avec historique. | Le SE voit la disponibilité pertinente, pas un motif privé sans autorisation. |
| EF-DIS-04 | P0 | Afficher la liste des disponibles pour une date et signaler les conflits lors des affectations. | Une exception sur un jour prévu est visible dans le planning. |
| EF-DIS-05 | P0 | Permettre une modification autorisée du rythme habituel ou une exception justifiée. | Une modification future ne change pas rétroactivement une affectation passée. |

### M06 — Planification quotidienne collaborative

**Acteurs :** SE, MAR, REP. **Règles :** RM-03 à RM-06, RM-09, RM-24, RM-25.

| ID | Priorité | Exigence | Critère d'acceptation |
|---|---|---|---|
| EF-PLN-01 | P0 | Créer un planning par date et équipe, avec statut brouillon/ publié et version. | Seule la version publiée apparaît aux marchandiseurs. |
| EF-PLN-02 | P0 | Affecter plusieurs travailleurs à un service et plusieurs services à un travailleur. | Un magasin avec trois personnes apparaît chez chacune, sans dupliquer le service. |
| EF-PLN-03 | P0 | Définir l'ordre individuel de visite, déplacer/insérer/retirer un service dans le brouillon. | Deux personnes peuvent avoir le même magasin à des rangs différents ; chaque rang est unique dans son parcours. |
| EF-PLN-04 | P0 | Afficher l'effectif par magasin, le nombre de magasins par travailleur et les conflits. | Quatre magasins déclenchent un avertissement configurable sans plafond automatique. |
| EF-PLN-05 | P0 | Afficher type de service, heure de livraison si pertinente, adresse et collègues affectés, sans créneaux de merchandising. | Un OVER affiche « sans livraison » ; le planning ne présente pas d'heure de début/fin d'intervention imposée. |
| EF-PLN-06 | P0 | Publier après validation par le SE ; notifier les travailleurs concernés. | Un travailleur non habilité ne peut publier ; une publication valide crée une version et un avis. |
| EF-PLN-07 | P0 | Vues « Mon planning », « Magasins », « Équipe » avec ordre et recherche. | MAR A peut voir que MAR B travaille au magasin X et ses autres magasins autorisés. |
| EF-PLN-08 | P0 | Réviser un planning publié sans écraser les visites passées ; conserver motif, auteur, date et différence. | Après redirection, l'ancien ordre reste consultable et le nouveau est identifiable. |
| EF-PLN-09 | P0 | Avertir si une visite est ouverte ou une affectation a changé depuis l'affichage du planning. | Une modification concurrente obsolète exige relecture ; aucune visite existante n'est supprimée. |

### M07 — Application mobile et visites IN/OUT

**Acteurs :** MAR, SE, REP. **Règles :** RM-04, RM-10, RM-23, RM-24.

| ID | Priorité | Exigence | Critère d'acceptation |
|---|---|---|---|
| EF-VIS-01 | P0 | Accueil mobile avec planning du jour, collègues, service, ordre, statut et prochaine destination. | La liste correspond exactement à la dernière version publiée connue. |
| EF-VIS-02 | P0 | Enregistrer IN individuel : magasin/service, travailleur, heure et état de synchronisation. | Deux collègues effectuent leur IN séparément ; un événement par personne apparaît dans le groupe. |
| EF-VIS-03 | P0 | Enregistrer OUT individuel et calculer la durée de présence. | IN 08:00, OUT 10:00 produit 2 h de présence, sans conclure automatiquement à 2 h rémunérées. |
| EF-VIS-04 | P0 | Prévenir double IN/OUT, visite active concurrente, passage hors ordre ; prévoir exception SE. | Un OUT dupliqué n'ajoute pas une seconde durée ; le passage hors ordre est signalé. |
| EF-VIS-05 | P0 | Enregistrer une visite interrompue et permettre un retour ultérieur au même magasin. | Deux visites distinctes subsistent pour un même service après retard de livraison. |
| EF-VIS-06 | P0 | Afficher statut collectif dérivé des visites/affectations, sans imposer de validation qualité. | Un collègue encore sur place empêche de présenter tous les travailleurs comme partis. |
| EF-VIS-07 | P0 | Permettre correction d'erreur IN/OUT avec motif et validation selon le circuit convenu. | La valeur originale, la correction et l'auteur restent consultables. |

La distinction entre état de présence et travail effectué est essentielle : OUT ne signifie pas nécessairement que le service est réalisé (incident, report). Le travailleur termine sa visite avec un résultat déclaré ou une exception.

### M08 — Communication, annonces et notifications

**Acteurs :** SE, REP, MAR. **Règles :** RM-02, RM-10, RM-13.

| ID | Priorité | Exigence | Critère d'acceptation |
|---|---|---|---|
| EF-COM-01 | P0 | Discussions par magasin ; annonces de route et messages/consignes d'équipe. | Un message apparaît dans le groupe désigné, pas dans un autre. |
| EF-COM-02 | P0 | Envoyer et consulter messages, photos, documents et planogrammes autorisés ; réponse à un message/photo. | Une réponse conserve un lien vers la photo originale. |
| EF-COM-03 | P0 | Publier automatiquement les événements IN/OUT et changements pertinents ; journaliser. | Un OUT synchronisé après réseau perdu n'apparaît qu'une fois. |
| EF-COM-04 | P0 | Notifications de publication, modifications, incident, anomalie et demande OVER ; boîte de réception. | Un avis de réaffectation arrive uniquement aux personnes concernées et mène au bon planning. |
| EF-COM-05 | P0 | Accusé de prise de connaissance des consignes importantes ; états envoyé/non lu/lu si connus. | Une notification non livrée n'est pas marquée lue ; le SE peut relancer/appeler. |
| EF-COM-06 | P1 | Recherche par magasin, date, auteur et mots-clés, dans le périmètre autorisé. | Une recherche ne révèle aucun résultat provenant d'un magasin inaccessible. |

### M09 — Gestion photographique

**Acteurs :** MAR, SE, REP. **Règles :** RM-11, RM-12, RM-23.

| ID | Priorité | Exigence | Critère d'acceptation |
|---|---|---|---|
| EF-PHO-01 | P0 | Capturer ou importer plusieurs photos, catégorisées rayon après remplissage ou réserve ; catégorie autre facultative. | Une photo est associée au magasin, au service, à la visite, à l'auteur et à la date. |
| EF-PHO-02 | P0 | Galerie collective par magasin et intervention, filtres catégorie et date, aperçu avant envoi. | Les photos de deux collègues sont visibles dans la même galerie autorisée. |
| EF-PHO-03 | P0 | Montrer les photos en attente et envoyées ; possibilité de réessayer après échec. | Une perte réseau conserve la photo localement jusqu'à synchronisation, sans double fichier ni faux succès. |
| EF-PHO-04 | P0 | Prévenir si les catégories attendues manquent ; autoriser OUT avec motif d'exception plutôt que bloquer le pointage. | Un magasin non accessible peut être quitté sans photo ; le motif reste visible. |
| EF-PHO-05 | P1 | Filtrer et exporter un lot de photos avec métadonnées dans le périmètre autorisé. | L'export ne contient pas de photos hors route ni de données GPS privées. |

### M10 — Incidents et modification en temps réel

**Acteurs :** MAR, SE, REP. **Règle :** RM-13, RM-24.

| ID | Priorité | Exigence | Critère d'acceptation |
|---|---|---|---|
| EF-INC-01 | P0 | Signaler livraison absente/retardée, accès impossible ou autre incident, avec commentaire et magasin ; appels restent possibles. | Le SE reçoit un incident rattaché à la visite et au travailleur. |
| EF-INC-02 | P0 | Le SE peut répondre : attendre, effectuer OVER si approprié, rediriger, reporter, annuler ou préciser une consigne. | Une demande MAR ne modifie pas automatiquement le planning ; seul le SE confirme. |
| EF-INC-03 | P0 | Modifier ordre, service et affectations des personnes concernées, avant ou pendant la journée. | Le passage au magasin suivant apparaît dans une nouvelle version, sans effacer le premier IN/OUT. |
| EF-INC-04 | P0 | Informer les collègues concernés et conserver la décision et son accusé de lecture. | Le SE distingue la consigne publiée de la confirmation par le travailleur. |
| EF-INC-05 | P0 | Suivre ouvert, instruction transmise, résolu, clos ; conserver les temps d'attente et trajets réels. | Annuler un service ne supprime aucun pointage ni kilomètre enregistré. |

### M11 — Contrôle qualité et anomalies photographiques

**Acteurs :** REP, SE, MAR. **Règles :** RM-12, RM-28.

| ID | Priorité | Exigence | Critère d'acceptation |
|---|---|---|---|
| EF-QUA-01 | P0 | Commenter une photo et citer l'anomalie ; notifier les personnes concernées. | Le commentaire est lié à la photo, au magasin et à l'auteur ; il reste retrouvable. |
| EF-QUA-02 | P0 | Marquer anomalie ouverte, correction demandée, résolue ou close ; conserver les échanges. | Une visite terminée peut avoir une anomalie ouverte ; pas de validation forcée de toutes les visites. |
| EF-QUA-03 | P1 | Annotation visuelle facultative (cercle/rectangle) et catégorie d'anomalie. | L'annotation ne modifie pas le fichier photo original. |
| EF-QUA-04 | P1 | Associer une réponse ou photo corrective, et permettre clôture par responsable habilité. | La photo originale et la correction restent distinctes et historisées. |
| EF-QUA-05 | P1 | Tableau des anomalies par date, type, route et magasin. | Un magasin sans signalement est affiché comme tel, non « certifié conforme ». |

### M12 — Pointage journalier et pauses

**Acteurs :** MAR, RP. **Règles :** RM-14, RM-15, RM-17, RM-23, RM-26.

| ID | Priorité | Exigence | Critère d'acceptation |
|---|---|---|---|
| EF-TIM-01 | P1 | Punch In à l'arrivée au premier magasin ; proposer action combinée avec IN après confirmation. | Le premier IN et le Punch In sont deux événements liés, pas deux sessions payées. |
| EF-TIM-02 | P1 | Maintenir une session journalière distincte des visites ; afficher durée brute. | Trois IN/OUT ne créent pas trois Punch In. |
| EF-TIM-03 | P1 | Punch Out en fin de service journalier, déclarer pause (0 ou durée réelle) et commentaire libre. | Une pause de 30 min est enregistrée sans imposer de déduction arbitraire. |
| EF-TIM-04 | P1 | Calculer durée brute et net estimé selon politique validée ; indiquer les éléments non résolus. | 08:00–16:30, pause non rémunérée validée 30 min = 8 h ; sinon afficher la règle manquante. |
| EF-TIM-05 | P1 | Détecter oubli Punch Out, durée impossible, visite encore ouverte ; proposer clôture/correction sans bloquer déclaration légitime. | Une journée incomplète est signalée à RP et n'est pas exportée comme validée. |
| EF-TIM-06 | P1 | Demande de correction datée, motif, ancien/nouveau montant de temps, décision et révision de feuille. | Une correction après export déclenche un ajustement distinct, sans écraser l'export passé. |

### M13 — Kilométrage GPS

**Acteurs :** MAR, RP. **Règles :** RM-16, RM-23, RM-27.

| ID | Priorité | Exigence | Critère d'acceptation |
|---|---|---|---|
| EF-KM-01 | P1 | Activer la collecte uniquement pour un trajet professionnel entre magasins, dans la session de travail, après OUT et lorsque la destination professionnelle est confirmée. | Domicile→premier magasin et dernier magasin→domicile ne déclenchent pas de collecte professionnelle. |
| EF-KM-02 | P1 | Détecter automatiquement le déplacement GPS, calculer la distance mesurée, associer départ/destination, heures et qualité de mesure ; fin à IN. | Deux trajets mesurés 12 et 5 km produisent 17 km admissibles sous réserve de validation. |
| EF-KM-03 | P1 | Indiquer le statut du GPS, permissions et interruption ; arrêter au dernier OUT si aucun prochain déplacement, au Punch Out ou sur arrêt explicite. | Un trajet personnel après la journée ne crée aucun remboursement. |
| EF-KM-04 | P1 | Gérer détour personnel, GPS indisponible, déplacement partagé et correction motivée. | Une mesure incomplète reste à vérifier, jamais considérée comme zéro définitif sans décision. |
| EF-KM-05 | P1 | Consulter récapitulatif jour/semaine/mois et calculer indemnité estimée selon taux daté approuvé. | À 17 km × 0,60 $ (hypothèse de test), estimation 10,20 $ ; aucun taux fictif par défaut en production. |
| EF-KM-06 | P1 | RP peut vérifier et approuver kilomètres ; conserver méthode mesurée/corrigée et historique. | Les collègues ne voient pas les traces GPS ; les corrections ne créent pas de doublons. |

**Limite :** la détection automatique en arrière-plan doit être testée sur Android/iOS ; une absence de permission, un arrêt du système ou une mesure imprécise requiert une procédure alternative. Le statut entre magasins n'autorise pas la surveillance continue ni l'enregistrement de déplacements personnels.

### M14 — Dépenses professionnelles et justificatifs

**Acteurs :** MAR, RP. **Règle :** RM-18, RM-26.

| ID | Priorité | Exigence | Critère d'acceptation |
|---|---|---|---|
| EF-DEP-01 | P1 | Créer déclaration stationnement : date, montant CAD, magasin/visite si applicable, justificatif photo/PDF, commentaire. | Un ticket de 8,50 $ reste associé au bon travailleur. |
| EF-DEP-02 | P1 | Prévisualiser le justificatif, vérifier les champs, soumettre et consulter l'état. | Un justificatif non téléversé reste en attente ; aucune soumission faussement confirmée. |
| EF-DEP-03 | P1 | Signaler justificatif illisible, doublon potentiel ou incohérence ; permettre correction. | Deux tickets identiques sont signalés sans rejet automatique. |
| EF-DEP-04 | P1 | RP traite soumis, à compléter, approuvé, refusé ou remboursé avec motif et date. | Le travailleur voit le statut ; le REP ne voit pas le ticket. |
| EF-DEP-05 | P2 | OCR facultatif : préremplir montant, date et fournisseur, afficher champs incertains. | L'utilisateur confirme/corrige ; le résultat OCR ne déclenche aucun remboursement seul. |

### M15 — Feuilles de temps, rapports de paie et remboursements

**Acteurs :** RP, AA autorisé, MAR. **Règles :** RM-17, RM-18, RM-26.

| ID | Priorité | Exigence | Critère d'acceptation |
|---|---|---|---|
| EF-PAY-01 | P1 | Générer feuille journalière : Punch In/Out, pauses, durées, commentaires, km, visites et anomalies. | Les totaux sont reproductibles à partir des événements validés. |
| EF-PAY-02 | P1 | Consolider par travailleur et période de paie configurable, inclure tickets approuvés et corrections. | Le total kilométrique est la somme des trajets admissibles de la période, sans doublon. |
| EF-PAY-03 | P1 | RP vérifie, demande correction, valide et verrouille une version de feuille. | Un travailleur ne peut valider sa propre paie ; tout changement ultérieur est une révision. |
| EF-PAY-04 | P1 | Export XLSX/CSV : identifiant employé, période, heures, kilomètres, frais, statut, références et version. | Seules les données validées sont exportées par défaut ; un rapport d'erreurs liste les exceptions. |
| EF-PAY-05 | P1 | Historiser exports, date, auteur, version et lignes incluses ; export de régularisation. | Réexport même version ne génère pas un nouveau remboursement automatique. |
| EF-PAY-06 | P2 | Intégration au système de paie si API ou format validé ; rapprochement des statuts de traitement. | Échec d'intégration visible et réessayable ; aucun paiement direct par MerchGo. |

### M16 — Intégration et formation de terrain

**Acteurs :** SE, MAR-F, MAR, AA. **Règle :** RM-20.

| ID | Priorité | Exigence | Critère d'acceptation |
|---|---|---|---|
| EF-FOR-01 | P1 | Définir une relation mentor/apprenant, durée ou dates et responsable. | Le SE choisit deux travailleurs actifs distincts ; la période est enregistrée. |
| EF-FOR-02 | P1 | Proposer les mêmes magasins et ordre au nouveau travailleur, avec validation du SE. | Un changement du mentor déclenche une proposition de mise à jour, pas une publication automatique. |
| EF-FOR-03 | P1 | Afficher période et progression en journées de formation ; permettre prolongation/fin par responsable. | Une absence du mentor est signalée ; le SE choisit la suite. |
| EF-FOR-04 | P1 | Conserver pointage, dépenses, visites et kilométrage individuels. | Un véhicule partagé ne crée pas automatiquement deux remboursements. |
| EF-FOR-05 | P2 | Checklist facultative de compétences pratiques et commentaires du formateur. | La checklist n'impose pas une sanction ou une note automatique. |

### M17 — Tableaux de bord et rapports

**Acteurs :** SE, REP, RP, AA, MAR. **Règles :** RM-23, RM-28.

| ID | Priorité | Exigence | Critère d'acceptation |
|---|---|---|---|
| EF-RAP-01 | P0 | SE : planning, effectifs, services par statut, visites ouvertes, incidents, photos reçues. | Les compteurs correspondent aux services distincts et aux visites individuelles ; ils ne les confondent pas. |
| EF-RAP-02 | P0 | REP : magasins de sa route, demandes OVER, galerie, anomalies. | Les filtres n'affichent que la route autorisée. |
| EF-RAP-03 | P1 | RP : feuilles à vérifier, heures validées, trajets admissibles, frais soumis/approuvés et exports. | Les totaux distinguent données provisoires et validées. |
| EF-RAP-04 | P1 | MAR : historique de ses visites, heures, km, frais et demandes. | Un employé voit ses propres données administratives, pas celles de ses collègues. |
| EF-RAP-05 | P1 | Rapports PDF/CSV/XLSX selon le besoin : date, route, magasin, type et état ; export contrôlé. | Les totaux exportés correspondent aux filtres et droits affichés. |

### M18 — Intelligence artificielle et aide à la décision (évolutions)

**Acteurs :** SE, REP, RP. **Règles :** RM-21, RM-22, RM-26, RM-28.

| ID | Priorité | Exigence | Critère d'acceptation |
|---|---|---|---|
| EF-IA-01 | P2 | Estimer une charge en heures-personnes à partir de données dont les unités sont confirmées. | Sortie avec incertitude, données manquantes et distinction présence/attente ; pas de conversion arbitraire Dlv.Cube/#SKU. |
| EF-IA-02 | P2 | Suggérer nombre de travailleurs et ordre de visites selon disponibilités, distances, livraisons et mentorat. | Aucune proposition n'est publiée sans validation du SE ; pas de créneaux d'intervention imposés. |
| EF-IA-03 | P2 | Assister le contrôle visuel : flou, espaces vides, produits visibles, comparaison planogramme autorisé. | Les résultats sont signalés comme estimations, validables/rejetables par un humain. |
| EF-IA-04 | P2 | Aider à analyser le stock visible en réserve et à préparer une demande OVER. | Le REP doit confirmer ; aucune estimation de stock caché présentée comme exacte. |
| EF-IA-05 | P2 | Assistant de reporting et recherche en langage naturel sur données autorisées. | Une réponse cite les enregistrements utilisés et refuse une demande hors périmètre. |
| EF-IA-06 | P2 | Signaler anomalies administratives potentielles avec explication et revue humaine. | Aucun score ne déclenche une sanction ou un refus de paiement automatique. |

### M19 — Configuration SaaS et support

**Acteurs :** AM, AA. **Périmètre :** gestion du logiciel, pas placement de travailleurs.

| ID | Priorité | Exigence | Critère d'acceptation |
|---|---|---|---|
| EF-SAS-01 | P0 | Configurer les modules activés par organisation et relation commerciale. | Une fonction non activée n'est pas accessible par contournement du menu. |
| EF-SAS-02 | P1 | Configurer tarifs, unités facturables, période et relevés d'usage sans exposer les données métier. | Un compteur d'utilisateurs actifs suit la définition contractuelle ; aucune double facturation entre partenaires. |
| EF-SAS-03 | P1 | Support : demande, autorisation temporaire, justification et audit des accès. | AM n'accède pas aux photos ou justificatifs par défaut ; un accès temporaire expire. |
| EF-SAS-04 | P2 | Gestion de souscription et intégration de facturation SaaS. | Une facture SaaS est distincte des heures travaillées et de la paie. |

## 6. États et transitions métiers

Les états ci-dessous sont proposés. Un état est modifié uniquement par une action autorisée et horodatée ; les transitions invalides sont refusées de manière explicite. Les états de différents objets ne doivent pas être amalgamés.

| Objet | États possibles | Transitions et acteurs |
|---|---|---|
| Planning | Brouillon, publié, remplacé, archivé | SE publie le brouillon ; une révision crée une nouvelle version publiée et remplace la précédente. |
| Demande OVER | Soumise, retenue, reportée, refusée, planifiée, clôturée | REP soumet ; SE décide ; planifiée après affectation publiée ; clôturée après traitement effectif, avec report/annulation conservés. |
| Service magasin | À planifier, planifié, en cours, terminé, interrompu, reporté, annulé | SE planifie, reporte ou annule ; transitions de présence dérivées des déclarations ; terminé selon résultat opérationnel déclaré et couverture des affectations, non selon qualité. |
| Affectation individuelle | Affectée, en cours, terminée, interrompue, retirée | MAR commence/termine une visite ; interruption permet une nouvelle visite ; SE retire une affectation sans effacer son historique. |
| Visite individuelle | Ouverte, terminée, interrompue, à vérifier | IN ouvre ; OUT ferme ; motif/résultat distingue service fait ou non ; correction contrôlée. |
| Incident | Ouvert, instruction transmise, résolu, clos | MAR signale ; SE fournit consigne et décide de clôture. |
| Anomalie qualité | Ouverte, correction demandée, résolue, close | REP/SE signale et clôture ; MAR répond ou fournit preuve ; indépendante de OUT. |
| Session de travail | Non commencée, ouverte, clôturée, à corriger | MAR Punch In/Out ; RP traite les corrections autorisées. |
| Trajet | En cours, mesuré, incomplet, à vérifier, approuvé, exclu | Détection/fin automatique lorsque possible ; MAR corrige ; RP valide ou exclut avec motif. |
| Dépense | Brouillon, soumise, à compléter, approuvée, refusée, remboursée | MAR remplit/soumet/corrige ; RP traite ; remboursement déclaré par source administrative. |
| Feuille de temps | Brouillon, soumise, à vérifier, validée, exportée, révisée | MAR soumet/régularise ; RP valide/exporte ; correction ultérieure produit une révision. |
| Formation | Prévue, active, suspendue, terminée | SE configure et valide la période ; absence peut entraîner suspension/remplacement. |

**Arbitrages :** le service collectif peut demeurer « à vérifier » si les membres ont des résultats contradictoires. Une photo manquante déclenche un signalement mais ne transforme pas automatiquement les heures réellement enregistrées en heures non rémunérées. Le responsable opérationnel résout l'état du service, et Umanico résout les questions administratives.

## 7. Dictionnaire des objets fonctionnels

Le modèle suivant décrit les informations métier indispensables, sans figer la structure SQL. Les identifiants internes doivent être uniques et stables.

| Objet | Données essentielles | Relations |
|---|---|---|
| Organisation | ID, type agence/client, nom, statut | Utilisateurs, collaborations |
| Collaboration | Agence, client, dates, périmètre, état | Équipes, habilitations |
| Utilisateur / employé | ID, nom, compte, rôles, employeur, équipe, état | Disponibilités, affectations |
| Route commerciale | ID, code, représentant, Sales Executive, statut | Magasins associés avec dates |
| Magasin | ID interne, références externes, nom, chaîne, adresse, ville, consignes | Routes, livraisons, services |
| Livraison | ID source, date, magasin, identifiants logistiques, heure, données brutes, statut connu | Import, service Delivery |
| Demande OVER | ID, magasin, demandeur, date souhaitée, commentaire, décision | Service éventuel |
| Disponibilité | Jours habituels, dates d'effet, exceptions, état | Employé |
| Planning | Date métier, équipe, auteur, statut, version | Services/affectations |
| Service magasin | Date, magasin, type, livraison(s) éventuelle(s), consignes, statut | Affectations, demande(s), photos |
| Affectation | Travailleur, service, rang individuel, version, état | Visites individuelles |
| Visite | Travailleur, service, IN/OUT, résultat, motif, synchronisation | Photos, incidents, trajets |
| Message | Auteur, espace, texte/fichier, heure, réponse à | Route/magasin |
| Photo | ID, fichier, catégorie, auteur, horodatage, synchronisation | Magasin, service, visite |
| Anomalie | Photo, auteur, description, statut, correction | Service |
| Incident | Magasin, visite éventuelle, motif, décision, horodatages | Version de planning |
| Session de travail | Employé, date, Punch In/Out, pauses, commentaire, corrections | Feuille de temps |
| Déplacement | Employé, visites départ/destination, date, distance, mesure, admissibilité, statut | Session |
| Dépense | Employé, date, catégorie, magasin, montant CAD, justificatif, état | Période, remboursement |
| Formation | Mentor, apprenant, dates, état, progression | Planning et disponibilité |
| Feuille de temps | Employé, période, totaux, anomalies, état, version | Sessions, trajets, dépenses |
| Export | Période, auteur, version des données, fichier, date | Feuilles validées |
| Journal / notification | Auteur ou système, type, cible, date, état, motif | Objet métier |

**Cardinalités essentielles :**

- Une route possède plusieurs magasins ; un magasin peut être rattaché à différentes routes au fil du temps.
- Un service peut avoir plusieurs travailleurs ; un travailleur plusieurs services. Le rang appartient à l'affectation, non au magasin.
- Une affectation peut avoir plusieurs visites réelles (notamment après une interruption).
- Une session de travail peut contenir plusieurs visites et trajets ; leur durée ne doit pas être ajoutée une seconde fois au temps journalier.
- Les photos de plusieurs travailleurs sont dans une galerie commune, mais restent attribuées à leur auteur.
- Une demande OVER peut mener à un service ; un service OVER ne dépend pas d'une livraison du jour.

## 8. Écrans attendus par profil

Les écrans sont des spécifications de navigation, pas des maquettes graphiques définitives.

| Interface | Écran | Actions principales |
|---|---|---|
| Mobile MAR | Accueil / aujourd'hui | Voir parcours ordonné, collègues, prochain magasin, notifications |
| Mobile MAR | Planning équipe | Rechercher collègue, consulter ses magasins autorisés, vue magasin |
| Mobile MAR | Espace magasin | Consignes, IN/OUT, photos, discussion, incident, historique autorisé |
| Mobile MAR | Journée de travail | Punch In/Out, pause, commentaire, récapitulatif et corrections |
| Mobile MAR | Kilométrage | Suivi actif/inactif, trajets, état mesure, corrections |
| Mobile MAR | Dépenses | Photographier/importer ticket, saisir, soumettre, suivre |
| Mobile MAR | Disponibilités et formation | Avis d'indisponibilité, formateur, période et parcours |
| Mobile MAR | Profil / historique | Données propres, feuilles de temps, aide, préférences |
| Web SE | Tableau opérationnel | Couverture, visites, anomalies, incidents, notifications |
| Web SE | Planning / affectations | Import, vues travailleurs/magasins, édition du rang, publication |
| Web SE | Référentiel | Routes, représentants, magasins, consignes |
| Web SE | Livraisons / OVER | Import, filtres, traitement des demandes |
| Web SE | Équipe | Disponibilités, relations de formation |
| Web SE | Incidents / qualité | Consignes, modifications, photos, anomalies |
| Web REP | Ma route | Magasins, planning autorisé, galerie, communication |
| Web REP | Demandes OVER | Créer, consulter, suivre décisions |
| Web RP | Administration | Feuilles temps/km, reçus, vérification, corrections, exports |
| Web AA | Organisation | Invitations, employés, rôles, périmètres |
| Web AM | Administration SaaS | Organisations, modules, support et audit technique |

## 9. Exigences transversales et non fonctionnelles

| ID | Priorité | Exigence / critère de vérification |
|---|---|---|
| ENF-01 | P0 | Isolation des organisations et partage contractuel explicite : tous les accès, fichiers et exports hors périmètre sont refusés. |
| ENF-02 | P0 | Application mobile lisible sur téléphone, grandes zones d'action IN/OUT, libellés français et termes métier anglais connus ; web adaptatif. |
| ENF-03 | P0 | Consultation de la dernière version connue du planning et saisie des événements essentiels hors connexion ; afficher état de synchronisation et version connue. |
| ENF-04 | P0 | Synchronisation idempotente : un événement rejoué ne produit aucun doublon ; mise à jour conflictuelle demande résolution explicite. |
| ENF-05 | P0 | Heure de référence America/Toronto au lancement ; stocker heures avec fuseau et instant ; gérer changement d'heure et date métier. Une horloge incohérente est signalée. |
| ENF-06 | P0 | Photos et documents privés, accès temporaire, validation format/taille, compression adaptée, téléversement réessayable. |
| ENF-07 | P0 | Audit : auteur, action, ressource, horodatage, ancienne/nouvelle valeur si nécessaire, motif de correction et version ; protéger le journal d'altération. |
| ENF-08 | P1 | GPS limité aux déplacements admissibles, état visible, arrêt possible, correction et qualité de mesure ; tester batterie et restrictions mobiles. |
| ENF-09 | P0 | Notification importante observable ; afficher cas non livrés et permettre relance. Le push ne remplace pas la boîte de réception ni le téléphone en urgence. |
| ENF-10 | P0 | Sauvegarde et restauration testées avant pilote ; objectif de disponibilité et délais de reprise à négocier selon capacité et besoin. |
| ENF-11 | P0 | Gestion de la confidentialité : accès, rectification, conservation, suppression autorisée, consentements ou fondement applicable à valider ; pas de données de production dans les tests. |
| ENF-12 | P0 | Tests d'accessibilité et d'utilisabilité avec des utilisateurs réels : navigation claire, contraste, retour d'erreur et actions réversibles lorsqu'applicable. |
| ENF-13 | P0 | Performance proposée en pilote : afficher le planning en moins de 3 s sur connexion stable pour la taille d'équipe cible, hors téléversements ; mesurer sur appareils réels et ajuster avec partenaires. |
| ENF-14 | P1 | Préparation à la paie : précision des unités (minutes, km, cents CAD), règles d'arrondi validées, résultats reproductibles et versions exportées non modifiées. |

La conformité aux exigences applicables en matière de confidentialité, notamment au Québec, doit faire l'objet d'une validation appropriée avant l'utilisation de données réelles. Ce cahier ne constitue pas un avis juridique ni une certification.

## 10. Scénarios de recette de bout en bout

Les jeux de données et noms de magasins ci-dessous sont synthétiques. Les tests ne nécessitent aucun accès aux systèmes internes des entreprises.

| ID | Scénario et étapes | Résultat attendu | Références |
|---|---|---|---|
| REC-01 | Créer agence A, client C, agence B ; habiliter SE sur A–C uniquement. Essayer d'accéder à un travailleur B. | Accès refusé, aucun nom/objet hors périmètre divulgué. | EF-ORG-02, 06 |
| REC-02 | Import planning synthétique avec blocs de 3 travailleurs, OVER, horaires, congé et doublon ; répéter import. | Aperçu des erreurs, ordre conservé, aucun doublon, congé sans visite. | EF-IMP-01 à 06 |
| REC-03 | Import Alpha List avec deux livraisons même magasin et heure différente du planning. | Les deux livraisons et les deux sources horaires sont visibles ; pas de fusion arbitraire. | EF-IMP-03, 07 |
| REC-04 | REP soumet un OVER sans livraison ; SE retient, affecte puis publie. | Demande devenue planifiée ; notification reçue ; aucun horaire intervention imposé. | EF-SRV-01 à 05, EF-PLN-06 |
| REC-05 | A affecté à X,Y,Z ; B à Z,X. Publier. | Les ordres respectifs sont conservés ; X et Z affichent les deux collègues ; Y affiche A seul. | EF-PLN-02, 03, 07 |
| REC-06 | Déclarer indisponibilité à J-3 ; préparer planning avec travailleur concerné. | Avis accepté, délai signalé, conflit visible ; motif privé non exposé. | EF-DIS-02 à 04 |
| REC-07 | A arrive à X : IN ; B arrive 5 min après ; chacun envoie photos et OUT. | Deux visites, métadonnées exactes, galerie commune, durée individuelle ; pas de validation qualité systématique. | EF-VIS-02, 03, 06 ; EF-PHO-01 |
| REC-08 | A arrive à Y ; livraison absente ; signale ; SE redirige vers Z ; A quitte Y puis revient plus tard. | Nouvelle version du planning ; première visite conservée, retour distinct ; trajet réel conservé. | EF-INC-01 à 05 ; EF-VIS-05 |
| REC-09 | SE change destination avant départ, MAR n'a pas de réseau. | Version devenue obsolète signalée lors de synchronisation ; aucune notification indiquée lue avant confirmation. | EF-PLN-08, 09 ; ENF-03, 09 |
| REC-10 | Prendre photos hors connexion, envoyer IN/OUT hors connexion, relancer après réseau retrouvé. | Evénements et photos synchronisés une fois ; heures et auteur conservés ; échec observable. | EF-PHO-03, EF-COM-03 ; ENF-03, 04 |
| REC-11 | REP commente photo de réserve après OUT ; MAR répond avec photo corrective. | Intervention toujours terminée ; anomalie ouverte puis résolue distinctement. | EF-QUA-01, 02, 04 |
| REC-12 | Session 08:00–16:30 ; déclarer pause non rémunérée de 30 min selon politique test ; trois visites et déplacements. | Durée brute 8 h 30, net estimatif 8 h ; visites/km non ajoutés une seconde fois. | EF-TIM-01 à 04 |
| REC-13 | Domicile→X (8 km), X→Y (12 km), Y→Z (5 km), Z→domicile (10 km). | Seulement 17 km de trajets admissibles ; à 0,60 $/km test, 10,20 $ estimés. Aucun GPS domicile. | EF-KM-01 à 05 |
| REC-14 | Interrompre GPS entre X et Y ; soumettre correction ; RP vérifie. | Statut incomplet puis correction traçable ; aucune distance estimée présentée comme mesurée. | EF-KM-04, 06 |
| REC-15 | Ticket de 8,50 $ soumis deux fois ; RP traite un seul justificatif. | Doublon signalé ; dépense approuvée unique ; MAR voit le statut, REP ne voit pas le ticket. | EF-DEP-01 à 04 |
| REC-16 | Valider une feuille, exporter, demander correction du Punch Out ; export de régularisation. | Première version intacte, correction historisée, nouvelle révision ; pas de double paiement. | EF-TIM-06 ; EF-PAY-03 à 05 |
| REC-17 | SE configure A mentor de B ; change parcours de A à cause livraison ; vérifie disponibilités. | Proposition de parcours commun à valider ; données administratives individuelles. | EF-FOR-01 à 04 |
| REC-18 | Clôture oubliée ; erreur d'heure ; demande de correction. | Anomalie visible ; données non exportées comme validées ; motif et audit conservés. | EF-TIM-05, 06 |
| REC-19 | Test d'accès direct à URL d'une photo, ticket, export d'un autre utilisateur. | Refus sans fuite des métadonnées et sans accès au fichier. | EF-ORG-06 ; ENF-01, 06 |
| REC-20 | Simulation de demande IA d'ordre optimal avec données de volume non validées. | Pas de recommandation trompeuse ; incertitude affichée ; aucun changement publié automatiquement. | EF-IA-01, 02 (P2) |

### 10.1 Exemple de données synthétiques de recette

| Travailleur | Ordre 1 | Ordre 2 | Ordre 3 |
|---|---|---|---|
| MAR-A | Magasin X — OVER | Magasin Y — Delivery 11 h 15 | Magasin Z — Delivery 13 h |
| MAR-B | Magasin Z — Delivery 13 h | Magasin X — OVER | — |
| MAR-C | Magasin Y — Delivery 11 h 15 | Magasin Z — Delivery 13 h | — |

Cette matrice teste la cardinalité et l'ordre, pas la faisabilité logistique d'un horaire réel. Le SE décide de la publication et doit être averti des contraintes connues ; les services ne portent aucun créneau d'intervention obligatoire.

### 10.2 Critères de sortie du pilote

- Tous les scénarios P0 applicables réussis ; P1 réussi avant tout remplacement des outils administratifs.
- Aucune fuite interentreprises ni perte silencieuse de données ; aucune erreur critique non résolue affectant heures, km, dépenses ou planning.
- Comparaison des feuilles de temps et distances avec le dispositif actuel ; tolérances convenues avec Umanico, pas inventées.
- Photos et messages essentiels accessibles aux utilisateurs habilités, y compris après une interruption de connexion.
- Sales Executive et responsable paie acceptent les parcours correspondant à leur rôle ; utilisateurs pilotes formés et procédure de retour aux outils existants disponible.
- Les objectifs commerciaux (adoption, temps administratif, rapport) sont comparés à une situation de référence convenue.

## 11. Priorités et planification des livraisons

| Lot | Contenu | Dépendances / condition de sortie |
|---|---|---|
| L0 — Cadrage | Validation des règles, accès partenaires, modèles synthétiques, périmètre et politique confidentialité | Accord sur les décisions bloquantes |
| L1 — Socle | M01, M02, M19 P0, habilitations, journal, navigation | REC-01 et REC-19 ; référentiel stable |
| L2 — Planning | M03 à M06 P0, notifications liées au planning | REC-02 à 06 ; publication ordonnée |
| L3 — Terrain | M07 à M11 P0, M17 P0 ; fonctionnement hors connexion essentiel | REC-07 à 11 ; pilote opérationnel possible en parallèle |
| L4 — Administration | M12 à M15 P1, M16 P1, M17 P1, M19 P1 | REC-12 à 18, test GPS réel et rapprochement paie ; pilote complet |
| L5 — Optimisation | M18, OCR avancé, annotations, intégrations, SaaS avancé | Qualité des données, besoin validé et autorisation |

La formation de terrain est P1 dans ce document : un Sales Executive peut effectuer une affectation commune manuellement avec le MVP P0. L'OCR est P2, contrairement à l'idée initiale de le prototyper en P1 ; la capture manuelle des tickets suffit pour centraliser les dépenses. Ces choix réduisent les dépendances et ne suppriment pas les fonctions visées à terme.

## 12. Décisions à valider

| ID | Question ouverte | Interlocuteur proposé | Impact |
|---|---|---|---|
| Q-01 | Qui attribue les droits et approuve le partage des données entre Umanico et Coca-Cola ? | Les deux organisations | Bloque pilote réel |
| Q-02 | Qui reçoit puis traite les indisponibilités ; comment interpréter X, pm, soir et congé dans Excel ? | SE / Umanico | Disponibilités/import |
| Q-03 | Dlv.Cube et #SKU : unités et sens exact ; Alpha List utilisée comment, et pourquoi les heures diffèrent-elles ? | SE / logistique | Import et IA |
| Q-04 | Référence stable du magasin, gestion des magasins multiroutes et cas de plusieurs services le même jour ? | SE / REP | Référentiel et planification |
| Q-05 | Comment sont déterminés le nombre de travailleurs et les exceptions à l'ordre ? | SE | Planification / IA |
| Q-06 | Règles de présence, d'attente, de pauses rémunérées ou non, arrondis et heures supplémentaires ? | RP / Umanico | Bloque calcul final paie |
| Q-07 | Taux kilométrique, traitement détour personnel, trajet incomplet, covoiturage et premier/dernier magasin modifiés ? | RP | Bloque remboursement final |
| Q-08 | Période de paie, format d'export, identifiant employé, processus d'approbation et régularisation ? | RP | Bloque remplacement TripLog |
| Q-09 | Politique stationnement, justificatifs admissibles, validation, motif de refus et date de remboursement ? | RP | Dépenses |
| Q-10 | Qui peut consulter les affectations d'équipe, messages, photos historiques et données administratives ? | SE / REP / Umanico | Habilitations |
| Q-11 | Une photo rayon/réserve par service suffit-elle ou existe-t-il une politique par magasin ? Qui clôture une anomalie ? | SE / REP | Photos et qualité |
| Q-12 | Règles de formation (jours travaillés, durée, fin, changement de mentor, accès au suivi) ? | SE / Umanico | Formation |
| Q-13 | Durée de conservation, hébergement, gouvernance des données, propriété intellectuelle, accès au GPS ? | Responsables désignés | Bloque pilote réel |
| Q-14 | Qui finance le SaaS, compte comme actif, et quelles fonctionnalités doivent être livrées au pilote ? | Décideurs | Contrat et périmètre |
| Q-15 | Importer des données historiques ou démarrer avec référentiel et planning courant ? | Les deux organisations | Migration et confidentialité |

### Validation formelle

| Partie | Éléments à valider | Décision / date |
|---|---|---|
| Porteur MerchGo | Périmètre, exigences, priorités et choix UX | À compléter |
| Sales Executive | Planning, ordre, livraisons, OVER, incidents et formation | À compléter |
| Représentant | Demandes OVER, routes, communication et qualité | À compléter |
| Responsable Umanico | Pointage, km, pauses, dépenses, exports et permissions | À compléter |
| Responsables confidentialité / sécurité désignés | Accès, traitement, conservation, pilote | À compléter |

## 13. Sources, limites et suite du projet

- Dossier de projet MerchGo Technologies v1.0, 29 décembre 2026, et réponses du porteur durant les échanges de cadrage.
- Deux fichiers Excel analysés précédemment : « Horaire 29 dec .xlsx » (planning et disponibilité) et « Copie de Montreal Alpha List Dec 29 BK.xlsx » (livraisons). Le présent cahier s'appuie sur les observations déjà consignées, sans nouvelle inspection ni reproduction de données internes.
- Les pratiques confirmées proviennent du témoignage du porteur ; aucune validation par les responsables Umanico ou Coca-Cola n'a encore eu lieu.
- Les permissions, états, critères d'acceptation et fonctionnalités sont des spécifications proposées. Le cahier des charges technique précisera architecture, entités physiques, API, algorithmes, sécurité et stratégie de tests ; le backlog et les maquettes traduiront ces exigences en tâches et interfaces.

**Étape suivante :** faire relire et valider ce cahier des charges, puis rédiger le cahier technique en reliant chaque composant et test aux identifiants EF/RM/ENF/REC. Conserver les versions de ce document dans le dépôt Git, par exemple sous `docs/`.

**MerchGo Technologies — Centraliser. Automatiser. Optimiser.**
