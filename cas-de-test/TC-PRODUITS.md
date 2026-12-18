# Cas de test — Gestion des produits (Products)

**Projet :** SauceDemo — Tests QA Manuels  
**Module :** Products  
**Type :** Tests fonctionnels manuels  
**Approche :** Black-box Testing  
**Référence :** ISTQB CTFL v4.0

---

## TC-PRODUCTS-001 — Affichage de la liste des produits

**Priorité :** Haute  
**Type :** Test positif

**Préconditions :**
- L'utilisateur est authentifié avec le compte `standard_user`.
- La page Inventory est accessible.

**Étapes :**
1. Accéder à la page de connexion.
2. Saisir `standard_user`.
3. Saisir `secret_sauce`.
4. Cliquer sur Login.
5. Observer la page Inventory.

**Résultat attendu :**
- La page Inventory s'affiche correctement.
- La liste des produits est visible.
- Six produits sont affichés.

**Statut initial :** Not Executed

---

## TC-PRODUCTS-002 — Vérification des informations des produits

**Priorité :** Haute  
**Type :** Test fonctionnel positif

**Préconditions :**
- L'utilisateur est authentifié.
- La page Inventory est affichée.

**Étapes :**
1. Observer les six produits.
2. Vérifier le nom de chaque produit.
3. Vérifier les images.
4. Vérifier les descriptions.
5. Vérifier les prix.
6. Vérifier la présence du bouton Add to cart.

**Résultat attendu :**
- Chaque produit possède un nom.
- Chaque produit possède une image.
- Chaque produit possède une description.
- Chaque produit possède un prix.
- Le bouton Add to cart est disponible.

**Statut initial :** Not Executed

---

## TC-PRODUCTS-003 — Tri des produits par nom croissant (A à Z)

**Priorité :** Moyenne  
**Type :** Test fonctionnel

**Préconditions :**
- L'utilisateur est authentifié.
- La page Inventory est affichée.

**Étapes :**
1. Localiser le menu de tri.
2. Sélectionner Name (A to Z).
3. Observer l'ordre des produits.

**Résultat attendu :**
Les produits sont affichés dans l'ordre alphabétique croissant :

1. Sauce Labs Backpack
2. Sauce Labs Bike Light
3. Sauce Labs Bolt T-Shirt
4. Sauce Labs Fleece Jacket
5. Sauce Labs Onesie
6. Test.allTheThings() T-Shirt (Red)

**Statut initial :** Not Executed

---

## TC-PRODUCTS-004 — Tri des produits par nom décroissant (Z à A)

**Priorité :** Moyenne  
**Type :** Test fonctionnel

**Préconditions :**
- L'utilisateur est authentifié.
- La page Inventory est affichée.

**Étapes :**
1. Localiser le menu de tri.
2. Sélectionner Name (Z to A).
3. Observer l'ordre des produits.

**Résultat attendu :**
Les produits sont affichés dans l'ordre alphabétique décroissant :

1. Test.allTheThings() T-Shirt (Red)
2. Sauce Labs Onesie
3. Sauce Labs Fleece Jacket
4. Sauce Labs Bolt T-Shirt
5. Sauce Labs Bike Light
6. Sauce Labs Backpack

**Statut initial :** Not Executed

---

## TC-PRODUCTS-005 — Tri des produits par prix croissant

**Priorité :** Moyenne  
**Type :** Test fonctionnel

**Préconditions :**
- L'utilisateur est authentifié.
- La page Inventory est affichée.

**Étapes :**
1. Localiser le menu de tri.
2. Sélectionner Price (low to high).
3. Observer les prix des produits.

**Résultat attendu :**
Les produits sont affichés par ordre de prix croissant :

1. Sauce Labs Onesie — $7.99
2. Sauce Labs Bike Light — $9.99
3. Sauce Labs Bolt T-Shirt — $15.99
4. Test.allTheThings() T-Shirt (Red) — $15.99
5. Sauce Labs Backpack — $29.99
6. Sauce Labs Fleece Jacket — $49.99

**Statut initial :** Not Executed

---

## TC-PRODUCTS-006 — Tri des produits par prix décroissant

**Priorité :** Moyenne  
**Type :** Test fonctionnel

**Préconditions :**
- L'utilisateur est authentifié.
- La page Inventory est affichée.

**Étapes :**
1. Localiser le menu de tri.
2. Sélectionner Price (high to low).
3. Observer les prix des produits.

**Résultat attendu :**
Les produits sont affichés par ordre de prix décroissant :

1. Sauce Labs Fleece Jacket — $49.99
2. Sauce Labs Backpack — $29.99
3. Sauce Labs Bolt T-Shirt — $15.99
4. Test.allTheThings() T-Shirt (Red) — $15.99
5. Sauce Labs Bike Light — $9.99
6. Sauce Labs Onesie — $7.99

**Statut initial :** Not Executed

---

## Résumé de la suite de tests

| Indicateur | Valeur |
|---|---:|
| Total des cas de test | 6 |
| Tests positifs | 2 |
| Tests fonctionnels de tri | 4 |
| Priorité haute | 2 |
| Priorité moyenne | 4 |
| Statut initial | Not Executed |

**Note :** Les résultats réels et les statuts seront renseignés uniquement après l'exécution effective des tests.