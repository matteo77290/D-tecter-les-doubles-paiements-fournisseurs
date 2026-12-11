[readme_du_projet_tr_sopilot.md](https://github.com/user-attachments/files/36213409/readme_du_projet_tr_sopilot.md)
# TrésoPilot — Détection des doubles paiements fournisseurs

🔗 **Accéder à l'application en ligne :** [https://matteo77290.github.io/D-tecter-les-doubles-paiements-fournisseurs/](https://matteo77290.github.io/D-tecter-les-doubles-paiements-fournisseurs/)

---

## Contexte du projet
Projet réalisé dans le cadre du **Master Audit et Contrôle de Gestion** (Équipe 7 — Cours *IA & Automatisation*).

* **Problématique :** Une détection semi-automatisée peut-elle mieux repérer les doubles paiements et réduire le temps de contrôle par rapport aux contrôles ERP et manuels sur Excel ?
* **Objectif :** Sécuriser le cycle achats-fournisseurs et limiter les sorties de trésorerie indues (ex. : deux références saisies différemment comme `FAC-001` et `FAC001` pour une même facture).
* **Confidentialité :** L'application fonctionne 100 % en local dans le navigateur. Aucune donnée financière n'est envoyée sur un serveur externe.

---

## Fonctionnalités principales de TrésoPilot
L'outil accompagne l'auditeur, le comptable ou le trésorier à travers 5 modules intégrés :

1. **Données de trésorerie :** Importation de fichiers Excel (`.xlsx`) ou CSV (`.csv`), correspondance automatique des colonnes et définition du solde initial.
2. **Nettoyage et structuration :** Normalisation des dates, montants et références de factures (suppression des tirets/espaces pour le rapprochement), repérage des valeurs manquantes sans suppression de lignes et calcul du solde chronologique.
3. **Prévisions de trésorerie :** Projection des encaissements, décaissements et soldes à J+30, J+60 et J+90 avec test rétrospectif (MAE, WAPE).
4. **Détection des anomalies :** Identification et hiérarchisation par niveau de risque (*Élevé*, *Modéré*, *Faible*) de quatre familles d'alertes :
   * Doubles paiements potentiels (même tiers, référence normalisée et montant, ou même date/montant).
   * Montants inhabituels par rapport à l'historique du tiers.
   * Dépenses mensuelles anormales par catégorie.
   * Écarts significatifs entre prévisions et réel.
5. **Revue de trésorerie et validation humaine :** Tableau de bord global, suivi des décisions motivées du trésorier (confirmation ou rejet de l'alerte), journal d'audit de session et exports CSV.

---

## Résultats des tests techniques (Jeu simulé)
Sur un jeu de test de **1 000 transactions** intégrant **50 doubles paiements** :
* **Taux de détection (rappel) :** 90 % (45/50 doublons repérés, contre 50 % avec une recherche exacte sans normalisation).
* **Précision :** 90 %.

---

## Comment tester l'application ?
1. Ouvrez le lien [TrésoPilot](https://matteo77290.github.io/D-tecter-les-doubles-paiements-fournisseurs/).
2. Dans le premier onglet **Données**, cliquez sur **Télécharger un exemple CSV** (ou importez votre propre fichier).
3. Suivez les étapes dans le menu de gauche (**Nettoyage** → **Prévisions** → **Anomalies** → **Revue**).
