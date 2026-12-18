
# Cas de test — Gestion du panier (Cart)

Projet : SauceDemo — Tests QA Manuels  
Module : Cart  
Type : Tests fonctionnels manuels  
Approche : Black-box Testing  
Référence : ISTQB CTFL v4.0

---

## TC-CART-001 — Ajouter un produit au panier

Priorité : Haute  
Type : Test fonctionnel positif

### Préconditions
- L'utilisateur est authentifié avec le compte standard_user.
- La page Inventory est affichée.
- Le panier est vide.

### Étapes
1. Identifier un produit dans la liste Inventory.
2. Cliquer sur Add to cart.
3. Observer le bouton du produit.
4. Observer l'icône du panier.

### Résultat attendu
- Le produit est ajouté au panier.
- Le bouton devient Remove.
- Le badge du panier affiche 1.

Statut : Not Executed

---

## TC-CART-002 — Ajouter plusieurs produits au panier

Priorité : Haute  
Type : Test fonctionnel positif

### Préconditions
- L'utilisateur est authentifié.
- La page Inventory est affichée.
- Le panier est vide.

### Étapes
1. Cliquer sur Add to cart pour un premier produit.
2. Ajouter un deuxième produit.
3. Ajouter un troisième produit.
4. Observer le badge du panier.

### Résultat attendu
- Les trois produits sont ajoutés au panier.
- Le badge affiche 3.
- Chaque produit possède son propre bouton Remove.

Statut : Not Executed

---

## TC-CART-003 — Vérifier les informations des produits dans le panier

Priorité : Haute  
Type : Test fonctionnel positif

### Préconditions
- L'utilisateur est authentifié.
- Au moins un produit a été ajouté au panier.

### Étapes
1. Cliquer sur l'icône du panier.
2. Observer les produits affichés.
3. Vérifier le nom du produit.
4. Vérifier la description.
5. Vérifier le prix.
6. Vérifier la quantité.

### Résultat attendu
- Le produit ajouté est affiché dans le panier.
- Le nom correspond au produit sélectionné.
- La description correspond au produit sélectionné.
- Le prix correspond au prix affiché dans Inventory.
- La quantité affichée est correcte.

Statut : Not Executed

---

## TC-CART-004 — Supprimer un produit du panier

Priorité : Haute  
Type : Test fonctionnel positif

### Préconditions
- L'utilisateur est authentifié.
- Au moins un produit est présent dans le panier.

### Étapes
1. Accéder à la page Cart.
2. Identifier un produit.
3. Cliquer sur Remove.
4. Observer le contenu du panier.
5. Observer le badge du panier.

### Résultat attendu
- Le produit est supprimé du panier.
- Le produit n'apparaît plus dans la liste.
- Le badge du panier est mis à jour.
- Si le panier est vide, aucun produit n'est affiché.

Statut : Not Executed

---

## TC-CART-005 — Vérifier le nombre de produits dans le panier

Priorité : Moyenne  
Type : Test fonctionnel positif

### Préconditions
- L'utilisateur est authentifié.
- La page Inventory est affichée.

### Étapes
1. Ajouter un premier produit.
2. Vérifier le badge du panier.
3. Ajouter un deuxième produit.
4. Vérifier le badge du panier.
5. Ajouter un troisième produit.
6. Accéder au panier.
7. Comparer le nombre de produits affichés avec le badge.

### Résultat attendu
- Le badge affiche 1 après le premier ajout.
- Le badge affiche 2 après le deuxième ajout.
- Le badge affiche 3 après le troisième ajout.
- Le panier contient les trois produits.

Statut : Not Executed

---

## TC-CART-006 — Continuer les achats depuis le panier

Priorité : Moyenne  
Type : Test fonctionnel positif

### Préconditions
- L'utilisateur est authentifié.
- Au moins un produit est présent dans le panier.
- La page Cart est affichée.

### Étapes
1. Cliquer sur Continue Shopping.
2. Observer la page affichée.
3. Vérifier que la page Inventory est accessible.
4. Observer le badge du panier.

### Résultat attendu
- L'utilisateur est redirigé vers Inventory.
- Les produits précédemment ajoutés sont conservés.
- Le badge du panier affiche le nombre correct de produits.

Statut : Not Executed

---

## Résumé de la suite de tests

| Indicateur | Valeur |
|---|---:|
| Total des cas de test | 6 |
| Tests positifs | 6 |
| Priorité haute | 4 |
| Priorité moyenne | 2 |
| Statut initial | Not Executed |

Note : Les résultats réels et les statuts seront renseignés uniquement après l'exécution effective des tests.
