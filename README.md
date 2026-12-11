# Suivi QHSE — logiciel de suivi des dossiers

Ce dépôt contient **`qhse.html`** : un petit logiciel autonome (aucune installation, aucun serveur)
pour suivre vos dossiers QHSE/RSE : clients & missions, analyses de risques, plan d'actions,
compétences/habilitations, matériel soumis à contrôles.

## ▶️ Comment l'utiliser (3 étapes)

1. **Télécharger** `qhse.html` (bouton vert « Code » → « Download ZIP », ou le fichier directement).
2. **Placer le fichier dans votre dossier partagé interne** (accès réservé aux consultants —
   il contiendra des données clients et salariés). Au premier « Enregistrer », le logiciel crée
   à côté un fichier `donnees_qhse.json` : c'est lui qui contient toutes les données.
3. **Double-cliquer sur `qhse.html`** → ça s'ouvre dans Safari ou Chrome.

## 🔁 au quotidien

- **Charger** : bouton « 📂 Charger le fichier de données » → choisir `donnees_qhse.json` dans le dossier partagé.
- **Enregistrer** : bouton « 💾 Enregistrer » → le navigateur télécharge `donnees_qhse.json` → **le remettre à la place de l'ancien** dans le dossier partagé.
- **Une seule personne à la fois** modifie les données (sinon la dernière sauvegarde écrase l'autre). Le logiciel prévient si le fichier a été modifié par quelqu'un d'autre.
- De temps en temps, garder une copie de `donnees_qhse.json` avec la date du jour dans le nom.

## 🗂️ Les onglets

| Onglet | Contenu |
|---|---|
| 🏠 Accueil & alertes | Compteurs + liste « Alertes du jour » (retards, expirations, contrôles en retard) calculée automatiquement |
| 🏢 Clients & missions | Fiche client + missions rattachées (DUER, audit...) |
| ⚠️ Risques | Analyse de risques par mission : score = gravité × fréquence, niveau coloré (Faible/Moyen/Élevé/Critique) |
| ✅ Actions | Plan d'actions : responsable, priorité, échéance → **rouge = EN RETARD**, orange = à venir, verte = terminée |
| 🎓 Compétences | Habilitations de vos consultants **et** du personnel de vos clients → prochaine échéance calculée, **rouge = expirée**, orange = à renouveler sous 30 j |
| 🔧 Matériel | Votre matériel **et** celui des clients (VGP, extincteurs, étalonnages...) → prochaine vérification calculée |
| 📋 Journal des contrôles | Historique de chaque contrôle réalisé |
| ❓ Mode d'emploi | La même aide, dans la page |

## 🎨 Les couleurs

🔴 rouge = en retard / expiré / critique (prioritaire) · 🟠 orange = à faire bientôt · 🟡 jaune = risque moyen · 🟢 vert = OK / terminé.

## 📤 Exports

Chaque onglet a un bouton **« CSV »** pour ouvrir les données dans Excel, et un bouton **🖨️ Imprimer** pour la liste des alertes.

## 🔮 Pour faire évoluer le logiciel plus tard

Si l'équipe grandit (comptes individuels, alertes par e-mail...), les données pourront être migrées
vers un outil en ligne (type Grist ou Notion) grâce aux exports JSON/CSV, sans perdre l'historique.
