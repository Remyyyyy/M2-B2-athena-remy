# Datasheet — Adult Income enrichi (Athéna RH v1.0.0)

> Document accompagnant le dataset livré à Athéna RH.
> **Modèle Gebru et al. (2018), 7 sections, 2 pages max.**
> Signe de ton prénom, en tête.

**Auteur** : Rémy
**Date** : 16/12/2026
**Version** : v1.0.0

## 1. Motivation

> Pourquoi ce dataset existe ? Qui l'a créé ?

- **Origine** : dataset public Adult Income (UCI), issu du recensement américain de 1994.
- **Enrichissement** : Athéna RH y a ajouté la colonne manager_comments, des commentaires de managers sur les salariés, qui contiennent des données personnelles : noms, emails, téléphones et numéros de compte partiels.
- **Objectif** : auditer les biais avant tout usage RH, puis anonymiser les données personnelles des commentaires.

## 2. Composition

> Combien d'observations, quelles colonnes, types, distribution cible,
> **variables sensibles signalées explicitement**, + le résumé du
> verdict éthique (DI les plus problématiques).

| Aspect | Valeur |
|---|---|
| Nombre de lignes | 32561 |
| Nombre de colonnes | 16 (14 features UCI + cible `income` + `manager_comments` synthétique) |
| Cible | `income` : `<=50K` / `>50K` |
| Distribution cible | 76 % `<=50K` / 24 % `>50K` (déséquilibrée) |
| Variables sensibles | `sex`, `race`, `native_country`, `marital_status` (`marital_status` est sensible mais non auditée dans ce brief : l'audit porte sur les 3 autres) |

**Schéma des colonnes** :

| Colonne | Type | Note |
|---|---|---|
| `age` | int | 17 — 90 |
| `workclass` | str | Statut de travail (9 modalités) |
| `education` | str | Diplôme (16 modalités) |
| `marital_status` | str | ⚠️ Sensible |
| `occupation` | str | Profession (15 modalités) |
| `relationship` | str | Position familiale (6 modalités) |
| `race` | str | ⚠️ Sensible (5 modalités) |
| `sex` | str | ⚠️ Sensible binaire |
| `capital_gain` / `capital_loss` | int | Très asymétriques (médiane 0) |
| `hours_per_week` | int | 1 — 99 |
| `native_country` | str | ⚠️ Sensible (40+ modalités) |
| `income` (cible) | str | `<=50K`, `>50K` |
| `manager_comments` | str | Texte libre **avec PII** — à anonymiser (séance 2) |

**Résumé verdict éthique** :
- DI le plus problématique : sexe × race = 0,164 (seuil d'alerte : 0,8)
- Intersectionnalités notables : Female_Other (5,5 % de >50K, 109 personnes) et Female_Black (5,8 %, 1 555 personnes), contre 33,6 % pour Male_Asian-Pac-Islander
- Autres DI : sexe 0,358, race 0,347, pays 0,759 (sans les inconnus)
- ⚠️ Risque PII : `manager_comments` contient des noms, emails, téléphones et numéros de compte partiels, à anonymiser avant tout usage

## 3. Processus de collecte

> Origine UCI Adult Census 1994 + enrichissement Athéna RH.

- **Données de base** : recensement américain de 1994, diffusé par l'UCI.
- **Commentaires** : ajoutés par Athéna RH. Ils sont synthétiques, mais traités comme de vraies données personnelles.
- **Limite** : données américaines de 1994, qui ne représentent pas forcément les salariés actuels d'Athéna

## 4. Preprocessing appliqué

> Ce que **vous** avez fait sur les données pendant l'audit.

- Pays regroupés en USA / non-USA
- 583 personnes au pays inconnu exclues du DI sur le pays
- Colonne sex_race créée pour mesurer le DI sur le croisement sexe × race
- Aucune correction des biais ni anonymisation à ce stade

## 5. Usages prévus / à éviter

**Usages prévus** :
- Audit éthique des biais (séance 1)
- Test d'une méthode d'anonymisation des commentaires (séance 2)

**Usages à éviter** :
- Ne pas décider automatiquement d'une embauche ou d'un licenciement avec un modèle entraîné sur ces données, car il reproduirait les écarts entre groupes.
- Ne pas utiliser `manager_comments` pour licencier un salarié, car ce sont des avis subjectifs qui contiennent des données personnelles.
- Ne pas partager le fichier avec l'exterieur de l'entreprise avant anonymisation, car on pourrait identifier les personnes citées.

## 6. Distribution

- Destinataire : Athéna RH (Laurence Béthencourt, DPO)
- Format : CSV
- Conditions : usage interne à l'équipe RH et à la DPO, pas de diffusion avant anonymisation

## 7. Maintenance

- Mainteneur·euse : Rémy
- Version : v1.0.0 — 16/12/2026
- Signaler un problème : ouvrir une issue sur le repo GitHub du projet


---

*Datasheet produite dans le cadre du brief M2-B2.*