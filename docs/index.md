# Conception logique — Jardin intelligent

---

## 1. Contexte et objectifs

But : fournir au backend (API NestJS) un **schéma logique** de données conforme à la méthode MERISE : MCD → MLD → MPD. Ce document est destiné à être partagé avec l'équipe pour validation avant implémentation.

Contrainte majeure : les données capteurs (time-series) ne seront pas stockées directement dans la base relationnelle transactionnelle ; on utilisera une base spécialisée (TimeSeries / NoSQL). Cependant, les métadonnées capteurs, références et liaisons restent relationnelles.

---

## 2. Résumé métier (rappel)

- Un **Utilisateur** peut posséder plusieurs **Jardins**.
- Un **Jardin** est découpé en **ZonesCulture**.
- Une **ZoneCulture** contient plusieurs pieds (physiques) mais est gérée comme **un groupe homogène** : une espèce par zone.
- Une **EspècePlante** (PlantSpecies) définit les **besoins de référence**.
- Les **Capteurs** sont attachés à une zone (par zone, pas par pied individuel dans l'approche standard).
- Les **DonnéesCapteur** sont temporelles et stockées dans une base spécialisée.
- L'**Arrosage** se planifie et s'historise au niveau de la zone (vannes/zones d'irrigation).
- L'**EtatZone** est calculé en comparant données réelles aux besoins de l'espèce.

---

## 3. MCD (Modèle Conceptuel de Données) — Entités et associations

Entités principales :

- UTILISATEUR
- JARDIN
- ZONE_CULTURE
- ESPECE_PLANTE
- BESOINS_ESPECE
- CAPTEUR
- DONNEE_CAPTEUR (stockage logique)
- ARROSAGE
- ETAT_ZONE

### Description succincte (MCD)

UTILISATEUR (1,N) ─── possède ───< JARDIN (1,N)
JARDIN (1,N)   ─── contient ───< ZONE_CULTURE (1,N)
ZONE_CULTURE (N,1) ── dédié à ──> ESPECE_PLANTE (1,1)
ESPECE_PLANTE (1,1) ── a ──> BESOINS_ESPECE (1,1)
ZONE_CULTURE (1,N) ── possède ──> CAPTEUR (1,N)
CAPTEUR (1,N) ── envoie ──> DONNEE_CAPTEUR (1,N)
ZONE_CULTURE (1,N) ── historique ──> ARROSAGE (1,N)
ZONE_CULTURE (1,N) ── historique_etat ──> ETAT_ZONE (1,N)

Remarques : 1,1 entre zone et espèce signifie qu'une zone est consacrée à une seule espèce (modèle choisi). On peut étendre plus tard pour zones mixtes.

---

## 4. MLD (Modèle Logique des Données) — Tables relationnelles

### UTILISATEUR
- id_user PK (UUID)
- nom
- email (unique)
- password_hash
- role
- created_at
- updated_at

### JARDIN
- id_jardin PK (UUID)
- id_user FK -> UTILISATEUR(id_user)
- nom
- localisation
- description
- created_at
- updated_at

### ESPECE_PLANTE
- id_espece PK (UUID)
- nom_commun
- nom_scientifique
- description
- created_at
- updated_at

### BESOINS_ESPECE
- id_besoins PK (UUID)
- id_espece FK -> ESPECE_PLANTE(id_espece)
- humidite_min_pct
- humidite_max_pct
- temp_min_c
- temp_max_c
- luminosite_min_lux
- frequence_arrosage_jours_recommande
- quantite_eau_ml_par_arrosage
- commentaires
- created_at
- updated_at

### ZONE_CULTURE
- id_zone PK (UUID)
- id_jardin FK -> JARDIN(id_jardin)
- id_espece FK -> ESPECE_PLANTE(id_espece)
- nom_zone
- superficie_m2
- emplacement_description
- etat_actuel_label
- etat_actuel_date
- created_at
- updated_at

### CAPTEUR
- id_capteur PK (UUID)
- id_zone FK -> ZONE_CULTURE(id_zone)
- type_capteur (enum: HUMIDITE_SOL, TEMP, LUMI, HUMIDITE_AIR, CONDUCTIVITE...)
- reference_hardware
- localisation_relative
- date_installation
- active (bool)
- created_at
- updated_at

> NB: Les mesures temporelles (DONNEE_CAPTEUR) sont stockées dans une base TS/NoSQL — ci-dessous on garde la table logique de référence.

### DONNEE_CAPTEUR (logique / métadonnée)
- id_mesure PK (UUID)
- id_capteur FK -> CAPTEUR(id_capteur)
- timestamp
- valeur (float)
- unite
- stored_in (enum: INFLUXDB, TIMESCALEDB, MONGODB) // optionnel

### ARROSAGE
- id_arrosage PK (UUID)
- id_zone FK -> ZONE_CULTURE(id_zone)
- date_debut (timestamp)
- duree_seconds
- volume_estime_ml
- type_declenchement (MANUEL, PLANIFIE, AUTOMATIQUE)
- statut (PROGRAMME, EXECUTE, ANNULE)
- created_by_user_id FK -> UTILISATEUR(id_user) nullable
- created_at

### ETAT_ZONE
- id_etat PK (UUID)
- id_zone FK -> ZONE_CULTURE(id_zone)
- date_etat timestamp
- label (Bonne sante, Manque d'eau, Surarrosage, Stress thermique...)
- score_sante float (0-100) // optionnel, calculé
- commentaire

---

## 5. Règles métiers (RG) — formalisation

- RG1 : Un utilisateur peut avoir 0..N jardins.
- RG2 : Un jardin doit avoir au moins 1 zone pour être utile (contrainte opérationnelle).
- RG3 : Une zone est dédiée à une seule espèce (contrainte fonctionnelle du modèle). On peut modéliser zones mixtes via une table ZoneEspece si nécessaire.
- RG4 : Les besoins d'une espèce sont la référence; l'utilisateur peut créer une "surcharge" locale au niveau de la zone (colonnes dans ZONE_CULTURE ou ZoneSettings).
- RG5 : Les capteurs sont liés à une zone. Chaque mesure contient un timestamp. Les mesures brutes sont stockées dans la base TS/NoSQL.
- RG6 : L'état d'une zone est recalculé à la réception de nouvelles mesures selon un algorithme (ex: fenêtre temporelle, moyennes, seuils). L'état est historisé dans ETAT_ZONE.
- RG7 : L'arrosage se déclenche au niveau d'une zone. Une vanne/électrovalve correspond à une zone.
- RG8 : Toute action automatique (arrosage automatique) doit être journalisée (ARROSAGE) et garder référence vers la règle/algorithme qui l'a déclenchée (optionnel).
- RG9 : Les données sensibles (identifiants) doivent être hashées/cryptées selon la politique sécurité.

---

## 6. MPD (Physique) — exemples de DDL SQL (PostgreSQL)

```sql
-- UUID extension
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

CREATE TABLE users (
  id_user uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  nom varchar(200) NOT NULL,
  email varchar(320) UNIQUE NOT NULL,
  password_hash varchar(512) NOT NULL,
  role varchar(50) DEFAULT 'user',
  created_at timestamptz DEFAULT now(),
  updated_at timestamptz DEFAULT now()
);

CREATE TABLE jardin (
  id_jardin uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  id_user uuid NOT NULL REFERENCES users(id_user) ON DELETE CASCADE,
  nom varchar(200) NOT NULL,
  localisation varchar(300),
  description text,
  created_at timestamptz DEFAULT now(),
  updated_at timestamptz DEFAULT now()
);

CREATE TABLE espece_plante (
  id_espece uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  nom_commun varchar(200) NOT NULL,
  nom_scientifique varchar(200),
  description text,
  created_at timestamptz DEFAULT now(),
  updated_at timestamptz DEFAULT now()
);

CREATE TABLE besoins_espece (
  id_besoins uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  id_espece uuid NOT NULL REFERENCES espece_plante(id_espece) ON DELETE CASCADE,
  humidite_min_pct smallint,
  humidite_max_pct smallint,
  temp_min_c numeric(5,2),
  temp_max_c numeric(5,2),
  luminosite_min_lux integer,
  frequence_arrosage_jours smallint,
  quantite_eau_ml integer,
  commentaires text,
  created_at timestamptz DEFAULT now(),
  updated_at timestamptz DEFAULT now()
);

CREATE TABLE zone_culture (
  id_zone uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  id_jardin uuid NOT NULL REFERENCES jardin(id_jardin) ON DELETE CASCADE,
  id_espece uuid NOT NULL REFERENCES espece_plante(id_espece),
  nom_zone varchar(200) NOT NULL,
  superficie_m2 numeric(8,2),
  emplacement_description text,
  etat_actuel_label varchar(100),
  etat_actuel_date timestamptz,
  created_at timestamptz DEFAULT now(),
  updated_at timestamptz DEFAULT now()
);

CREATE TABLE capteur (
  id_capteur uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  id_zone uuid NOT NULL REFERENCES zone_culture(id_zone) ON DELETE CASCADE,
  type_capteur varchar(50) NOT NULL,
  reference_hardware varchar(200),
  localisation_relative varchar(200),
  date_installation date,
  active boolean DEFAULT true,
  created_at timestamptz DEFAULT now(),
  updated_at timestamptz DEFAULT now()
);

-- Donnees capteur sont stockées dans InfluxDB / TimescaleDB. Optionnellement garder table d'index
CREATE TABLE donnee_capteur_ref (
  id_mesure uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  id_capteur uuid NOT NULL REFERENCES capteur(id_capteur),
  timestamp timestamptz NOT NULL,
  valeur double precision,
  unite varchar(50),
  stored_in varchar(50)
);

CREATE TABLE arrosage (
  id_arrosage uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  id_zone uuid NOT NULL REFERENCES zone_culture(id_zone),
  date_debut timestamptz NOT NULL,
  duree_seconds integer,
  volume_estime_ml integer,
  type_declenchement varchar(50),
  statut varchar(50) DEFAULT 'PROGRAMME',
  created_by_user_id uuid REFERENCES users(id_user),
  created_at timestamptz DEFAULT now()
);

CREATE TABLE etat_zone (
  id_etat uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  id_zone uuid NOT NULL REFERENCES zone_culture(id_zone),
  date_etat timestamptz NOT NULL DEFAULT now(),
  label varchar(100),
  score_sante numeric(5,2),
  commentaire text
);

```
## 7. Architecture de stockage (schéma conseillé)
	•	PostgreSQL : données métiers (users, jardins, zones, espèces, besoins, arrosages, états, métadonnées capteurs).
	•	InfluxDB / TimescaleDB / MongoDB : mesures temporelles brutes (valeurs capteurs). Use-case dépendant : InfluxDB si métriques haute fréquence ; TimescaleDB si intégration SQL est souhaitée.
	•	Broker MQTT (optionnel) : ingestion depuis capteurs -> IoT Gateway -> persistance dans TS DB.
	•	Microservice IoT / Gateway : endpoint dédié (HTTP/MQTT) pour recevoir mesures, prétraiter (validation, smoothing) et écrire dans TS DB puis appeler l’API backend pour mise à jour d’état si nécessaire.

⸻

## 8. Algorithme de calcul d’état (proposition simple)
	1.	Agréger mesures récentes (fenêtre T = 1h ou 24h selon fréquence). Moyenne mobile.
	2.	Comparer la valeur moyenne aux intervalles [humidite_min, humidite_max] définis dans BESOINS_ESPECE.
	3.	Calculer un score_sante pondéré (ex: 100 - distance_normalisee).
	4.	Déterminer label :
	•	score >= 80 => “Bonne santé”
	•	50 <= score < 80 => “Attention”
	•	score < 50 => “Manque d’eau” ou “Stress”
	5.	Persister un enregistrement ETAT_ZONE + éventuellement déclencher ARROSAGE si règle automatique activée.

⸻

## 9. Livrables pour l’équipe
	•	Ce document (MCD → MLD → MPD)
	•	Mermaid diagram (ci-dessous) pour intégration dans la doc technique
	•	SQL DDL exemple (fourni ci-dessus)
	•	Exemple d’API endpoints (à générer si vous le souhaitez)

Diagramme Mermaid 

```mermaid

erDiagram
    USERS ||--o{ JARDIN : owns
    JARDIN ||--o{ ZONE_CULTURE : contains
    ZONE_CULTURE }o--|| ESPECE_PLANTE : dedicated_to
    ESPECE_PLANTE ||--o{ BESOINS_ESPECE : has
    ZONE_CULTURE ||--o{ CAPTEUR : has
    CAPTEUR ||--o{ DONNEE_CAPTEUR : sends
    ZONE_CULTURE ||--o{ ARROSAGE : schedules
    ZONE_CULTURE ||--o{ ETAT_ZONE : records
```


## 10. Prochaines étapes proposées
	1.	Valider ce document avec l’équipe (contrainte: zone dédiée à une espèce).
	2.	Décider stockage TS (InfluxDB vs TimescaleDB). Pour PoC, InfluxDB est rapide à installer.
	3.	Générer le MLP/MPD final et les migrations (TypeORM / Prisma) selon votre stack.
	4.	Implémenter le microservice IoT et définir le contrat d’API (payloads, auth, QoS).
