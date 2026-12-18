
# Cas de test — Processus de commande (Checkout)

**Projet :** SauceDemo — Tests QA Manuels  
**Module :** Checkout  
**Type de tests :** Tests fonctionnels manuels  
**Approche :** Black-box Testing  
**Référence :** ISTQB CTFL v4.0

---

## TC-CHECKOUT-001 — Accéder au processus de commande

**Priorité :** Haute  
**Type :** Test fonctionnel positif

### Préconditions
- L'utilisateur est authentifié avec le compte standard_user.
- Au moins un produit est présent dans le panier.
- La page Cart est affichée.

### Étapes
1. Cliquer sur Checkout.
2. Observer la page affichée.

### Résultat attendu
- L'utilisateur est redirigé vers la page Checkout: Your Information.
- Les champs First Name, Last Name et Postal Code sont visibles.
- Les boutons Cancel et Continue sont disponibles.

**Statut :** Not Executed

---

## TC-CHECKOUT-002 — Compléter les informations du client

**Priorité :** Haute  
**Type :** Test fonctionnel positif

### Préconditions
- L'utilisateur est authentifié.
- Au moins un produit est présent dans le panier.
- La page Checkout: Your Information est affichée.

### Données de test
- First Name : Matheus
- Last Name : Lopes
- Postal Code : H1A 1A1

### Étapes
1. Saisir le prénom dans First Name.
2. Saisir le nom dans Last Name.
3. Saisir le code postal dans Postal Code.
4. Cliquer sur Continue.
5. Observer la page affichée.

### Résultat attendu
- Les informations sont acceptées.
- L'utilisateur est redirigé vers Checkout: Overview.
- Le résumé de la commande est affiché.

**Statut :** Not Executed

---

## TC-CHECKOUT-003 — Continuer sans prénom (First Name)

**Priorité :** Haute  
**Type :** Test fonctionnel négatif

### Préconditions
- L'utilisateur est authentifié.
- La page Checkout: Your Information est affichée.

### Données de test
- First Name : Vide
- Last Name : Lopes
- Postal Code : H1A 1A1

### Étapes
1. Laisser le champ First Name vide.
2. Saisir Lopes dans Last Name.
3. Saisir H1A 1A1 dans Postal Code.
4. Cliquer sur Continue.
5. Observer le message d'erreur.

### Résultat attendu
- La commande ne peut pas continuer.
- Le message suivant s'affiche : `Error: First Name is required`.

**Statut :** Not Executed

---

## TC-CHECKOUT-004 — Continuer sans nom (Last Name)

**Priorité :** Haute  
**Type :** Test fonctionnel négatif

### Préconditions
- L'utilisateur est authentifié.
- La page Checkout: Your Information est affichée.

### Données de test
- First Name : Matheus
- Last Name : Vide
- Postal Code : H1A 1A1

### Étapes
1. Saisir Matheus dans First Name.
2. Laisser le champ Last Name vide.
3. Saisir H1A 1A1 dans Postal Code.
4. Cliquer sur Continue.
5. Observer le message d'erreur.

### Résultat attendu
- La commande ne peut pas continuer.
- Le message suivant s'affiche : `Error: Last Name is required`.

**Statut :** Not Executed

---

## TC-CHECKOUT-005 — Continuer sans code postal (Postal Code)

**Priorité :** Haute  
**Type :** Test fonctionnel négatif

### Préconditions
- L'utilisateur est authentifié.
- La page Checkout: Your Information est affichée.

### Données de test
- First Name : Matheus
- Last Name : Lopes
- Postal Code : Vide

### Étapes
1. Saisir Matheus dans First Name.
2. Saisir Lopes dans Last Name.
3. Laisser le champ Postal Code vide.
4. Cliquer sur Continue.
5. Observer le message d'erreur.

### Résultat attendu
- La commande ne peut pas continuer.
- Le message suivant s'affiche : `Error: Postal Code is required`.

**Statut :** Not Executed

---

## TC-CHECKOUT-006 — Finaliser une commande

**Priorité :** Haute  
**Type :** Test fonctionnel positif

### Préconditions
- L'utilisateur est authentifié.
- Au moins un produit est présent dans le panier.
- Les informations du client ont été renseignées correctement.
- La page Checkout: Overview est affichée.

### Étapes
1. Vérifier les produits dans le résumé de la commande.
2. Vérifier les prix des produits.
3. Vérifier les informations de paiement.
4. Vérifier les informations de livraison.
5. Vérifier le montant total.
6. Cliquer sur Finish.
7. Observer la confirmation de commande.

### Résultat attendu
- La commande est finalisée correctement.
- Une page de confirmation s'affiche.
- Le message suivant est visible : `Thank you for your order!`
- Le message de confirmation de livraison est affiché.

**Statut :** Not Executed

---

## Résumé de la suite de tests

| Indicateur | Valeur |
|---|---:|
| Total des cas de test | 6 |
| Tests positifs | 3 |
| Tests négatifs | 3 |
| Priorité haute | 6 |
| Statut initial | Not Executed |

Note : Les résultats réels et les statuts seront renseignés uniquement après l'exécution effective des tests.
