# Suivi QHSE par client — logiciel de suivi des dossiers

Ce dépôt contient **`qhse.html`** : un petit logiciel autonome (aucune installation, aucun serveur)
pour suivre vos dossiers QHSE/RSE **client par client**.

## ▶️ Comment l'utiliser

1. **Télécharger** `qhse.html` (bouton vert « Code » → « Download ZIP », ou le fichier directement).
2. **Le placer dans votre dossier partagé interne** (accès réservé aux consultants —
   données clients et salariés). Le fichier partagé `donnees_qhse.json` est créé au premier
   « 💾 Enregistrer dans le dossier partagé ».
3. **Double-cliquer sur `qhse.html`** → s'ouvre dans Safari ou Chrome.
4. **Première page : cliquez sur la carte du client** (ou « 🏢 Mon cabinet » pour vos propres
   habilitations et matériel) → s'ouvre **le dossier du client** avec tous ses éléments.

## 🗂️ Le dossier client contient

| Section | Contenu |
|---|---|
| 📊 Analyses | DUERP / HACCP / Environnement, avec date et statut (Brouillon/En cours/Validé) |
| ⚠️ Risques | Risques de l'analyse : score = gravité × fréquence (auto), niveau coloré (Faible/Moyen/Élevé/Critique) |
| ✅ Plan d'actions | Actions avec responsable, priorité, échéance → **rouge = EN RETARD**, orange = à venir, verte = terminée |
| 🎓 Compétences | Habilitations (vos consultants via « Mon cabinet », ou personnel du client) → **rouge = expirée**, orange = à renouveler sous 30 j |
| 🔧 Matériel | VGP, extincteurs, étalonnages... → prochaine vérification calculée, **rouge = en retard** |
| 📋 Journal des contrôles | Historique des contrôles réalisés |
| 📁 Missions | Missions du client |
| 🚨 Alertes | Page globale : compteurs + liste des alertes du jour (tous clients) |

## ⚡ Plan d'actions automatique

- Sur une **analyse** : bouton « ⚡ Plan d'actions » → crée automatiquement **une action par risque
  Élevé ou Critique** de l'analyse.
- Sur un **risque** : bouton « ➕ Action » → crée une action liée à ce risque (le risque passe en « ✔ »).

## 💾 Sauvegarde automatique

- À **chaque modification** (et à chaque changement de page), le logiciel enregistre tout seul dans
  le navigateur, et **reprend automatiquement votre session à la réouverture** : vous ne repartez
  jamais de zéro. La barre en haut indique l'heure de la dernière sauvegarde auto.
- Pour **partager entre collègues** : « 💾 Enregistrer dans le dossier partagé » télécharge
  `donnees_qhse.json` → le remettre à la place de l'ancien dans le dossier partagé ; au démarrage
  « 📂 Charger » le reprend (ou le fichier est lu automatiquement si le dossier est servi en HTTP).
  **Une seule personne à la fois** travaille sur le fichier partagé ; le logiciel prévient en cas de conflit.
- Bouton « ↩️ Reprendre ma dernière session (auto) » pour recharger la sauvegarde automatique.

## 📊 Excel dans les deux sens

Chaque tableau a deux boutons :
- **📄 Excel → CSV** : exporte le tableau (dans un dossier client : uniquement ce client).
- **📥 CSV → logiciel** : réimporte un CSV modifié dans Excel (remplace les lignes de ce tableau
  pour ce client). Les colonnes reconnues sont celles de l'export (les colonnes « auto » sont recalculées).

## 🎨 Les couleurs

🔴 rouge = en retard / expiré / critique · 🟠 orange = à faire bientôt · 🟡 jaune = risque moyen · 🟢 vert = OK / terminé / faible.

## 🖨️ Impression

« 🖨️ Imprimer » imprime les pages (utile pour la liste des alertes du jour).

## 🔮 Évolution prévue

Si l'équipe grandit (comptes individuels, alertes par e-mail, hébergement en ligne...), les données
pourront être migrées vers un outil en ligne (type Grist ou Notion) grâce aux exports JSON/CSV,
sans perdre l'historique.
