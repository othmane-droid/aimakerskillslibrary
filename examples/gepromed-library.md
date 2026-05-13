# Exemple : Bibliothèque dédiée GEPROMED

> Comment on construit une bibliothèque de skills personnalisée à partir des besoins d'un client.

## Le contexte

**GEPROMED** est une structure basée à Strasbourg, opérant dans un environnement fortement contraint :

- **Certifications qualité** : ISO 9001, ISO 13485
- **Financements publics** : FEDER
- **Triple casquette** d'une seule personne (responsable administrative et financière) : Comptabilité + RH + Qualité

## Le besoin exprimé

Suite à une formation IA collective, **Nathalie Couvreur** (RAF) a partagé un cahier des charges complet de 13 tâches à automatiser, dont 1 projet flagship (Agent IA Comptabilité).

## La bibliothèque dédiée (13 skills)

| # | Skill | Catégorie | Type | Gain |
|---|---|---|---|---|
| ⭐ 01 | Agent IA Comptabilité | Compta | Projet | ~2 jours/sem |
| 02 | Note de frais auto-fill | Compta | Quick win | ~2h/sem |
| 03 | Justificatifs auto-classeur | Compta | Quick win | ~1h/sem |
| 04 | Reçu fiscal auto | Compta | Standard | ~30 min/don |
| 05 | Veille juridique droit travail | RH | Standard | ~3h/sem |
| 06 | Assistant juridique RH | RH | Standard | ~4h/sem |
| 07 | Générateur règlement intérieur | RH | Projet | ~30h one-shot |
| 08 | Document tracker RH | RH | Standard | ~2h/sem |
| 09 | Gap analysis ISO | Qualité | Standard | ~1j/révision |
| 10 | Veille réglementaire | Qualité | Standard | ~2h/sem |
| 11 | Document obsolescence radar | Qualité | Quick win | ~4h/revue |
| 12 | Revue de direction builder | Qualité | Standard | ~1j/revue |
| 13 | CR revue de direction auto | Qualité | Quick win | ~3h/revue |

**Total gain estimé** : 2 à 3 jours / semaine

## Le focus : Agent IA Comptabilité (#01)

Le skill flagship, conçu spécifiquement pour résoudre la **double saisie Suite Expert ↔ Excel** dans un environnement ISO 9001/13485 + FEDER.

### Architecture du POC

```
01 Réception facture
   (mail / dossier)
        ↓
02 OCR + extraction
   données clés
        ↓
03 IA préqualifie
   (imputation, projet, écriture)
        ↓
04 Validation humaine
   (Nathalie)
        ↓
05 Export Suite Expert
   + sync Excel
```

### Exigences fortes
- Traçabilité complète (logs)
- Transparence des décisions IA
- Sécurité RGPD
- Auditabilité ISO

### Périmètre du POC
- Factures fournisseurs uniquement
- 1 projet pilote (FEDER)
- Validation humaine systématique avant export

## Pourquoi cet exemple est intéressant

Cet exemple montre comment AI Makers transforme un **mail de besoins éparpillé** en :

1. **Bibliothèque structurée** de 13 skills
2. **Priorisation claire** (4 quick wins immédiats / 7 standards / 2 projets)
3. **POC cadré** pour le skill flagship
4. **Planning de séance** (1 journée de coaching présentiel)

## La séance de coaching dédiée

Le **mardi 19 mai 2026**, journée présentielle à Strasbourg, avec planning détaillé :

- **09h-10h** : cadrage et priorisation
- **10h-12h30** : build live des skills compta quick wins (#02, #03)
- **13h30-15h30** : build live des skills qualité quick wins (#11, #13)
- **15h30-16h30** : cadrage Agent IA Comptabilité
- **16h30-17h30** : formation usage + bilan

## Ce que GEPROMED reçoit

À la fin de la journée :
- ✅ **4 skills déployés** et en usage
- ✅ **POC cadré** pour l'Agent IA Comptabilité
- ✅ **Plan de suite** pour les 9 skills restants

---

**Cet exemple est anonymisé avec accord du client.**

Pour discuter d'une bibliothèque dédiée pour ta structure : [othmane@aimakers.fr](mailto:othmane@aimakers.fr)
