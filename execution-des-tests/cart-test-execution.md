
# Rapport d'exécution des tests — SauceDemo

**Projet :** SauceDemo — Tests QA Manuels  
**Module :** Gestion du panier (Cart)  
**Type de tests :** Tests fonctionnels manuels  
**Approche :** Black-box Testing  
**Référence :** ISTQB CTFL v4.0

---

## TC-CART-001 — Ajouter un produit au panier

- **Cas de test :** TC-CART-001
- **Scénario :** Ajouter un produit au panier depuis la page Inventory.
- **Résultat attendu :** Le produit est ajouté au panier. Le bouton Add to cart devient Remove et le badge du panier affiche 1.
- **Résultat réel :** Le produit est ajouté correctement au panier. Le bouton devient Remove et le badge affiche le nombre attendu.
- **Statut :** PASS
- **Anomalie :** Aucune anomalie observée.

## TC-CART-002 — Ajouter plusieurs produits au panier

- **Cas de test :** TC-CART-002
- **Scénario :** Ajouter plusieurs produits au panier.
- **Résultat attendu :** Les trois produits sont ajoutés correctement. Le badge du panier affiche 3.
- **Résultat réel :** Les trois produits sont ajoutés correctement au panier. Le badge affiche 3 et les boutons Remove sont disponibles.
- **Statut :** PASS
- **Anomalie :** Aucune anomalie observée.

## TC-CART-003 — Vérifier les informations des produits dans le panier

- **Cas de test :** TC-CART-003
- **Scénario :** Vérifier les informations des produits ajoutés au panier.
- **Résultat attendu :** Le panier affiche correctement le nom, la description, le prix et la quantité de chaque produit.
- **Résultat réel :** Les informations des produits sont affichées correctement. Les noms, descriptions, prix et quantités correspondent aux produits sélectionnés.
- **Statut :** PASS
- **Anomalie :** Aucune anomalie observée.

## TC-CART-004 — Supprimer un produit du panier

- **Cas de test :** TC-CART-004
- **Scénario :** Supprimer un produit déjà ajouté au panier.
- **Résultat attendu :** Le produit est supprimé du panier et le badge est mis à jour.
- **Résultat réel :** Le produit est supprimé correctement. Il disparaît de la liste et le badge du panier est mis à jour.
- **Statut :** PASS
- **Anomalie :** Aucune anomalie observée.

## TC-CART-005 — Vérifier le nombre de produits dans le panier

- **Cas de test :** TC-CART-005
- **Scénario :** Vérifier la mise à jour du nombre de produits après chaque ajout.
- **Résultat attendu :** Le badge affiche correctement 1, 2 puis 3 après chaque ajout. Le nombre de produits affichés dans le panier correspond au badge.
- **Résultat réel :** Le badge est mis à jour correctement après chaque ajout. Le nombre de produits affichés correspond au nombre attendu.
- **Statut :** PASS
- **Anomalie :** Aucune anomalie observée.

## TC-CART-006 — Continuer les achats depuis le panier

- **Cas de test :** TC-CART-006
- **Scénario :** Retourner à la page Inventory depuis le panier pour continuer les achats.
- **Résultat attendu :** L'utilisateur est redirigé vers la page Inventory et les produits précédemment ajoutés sont conservés dans le panier.
- **Résultat réel :** La redirection vers Inventory fonctionne correctement. Les produits précédemment ajoutés sont conservés dans le panier et le badge affiche le nombre attendu.
- **Statut :** PASS
- **Anomalie :** Aucune anomalie observée.

---

## Résumé de l'exécution — Cart Test Suite

| Indicateur | Résultat |
|---|---:|
| Total des cas de test | 6 |
| Tests exécutés | 6 |
| Tests réussis (PASS) | 6 |
| Tests échoués (FAIL) | 0 |
| Tests non exécutés | 0 |
| Taux de réussite | 100 % |

## Conclusion

Les six cas de test du module de gestion du panier ont été exécutés avec succès.

Tous les résultats réels correspondent aux résultats attendus. Les fonctionnalités d'ajout, de suppression, de vérification des informations et de navigation du panier se comportent conformément aux résultats attendus.

Aucune anomalie n'a été identifiée durant cette suite de tests.

**Statut final : PASS — Suite de tests Cart validée.**
