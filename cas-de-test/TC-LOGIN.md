# Cas de test — Authentification (Login)

**Projet :** SauceDemo — Tests QA Manuels  
**Module :** Authentification  
**Type :** Tests fonctionnels manuels  
**Approche :** Black-box Testing  
**Référence :** ISTQB CTFL v4.0

---

## TC-LOGIN-001 — Connexion avec identifiants valides

- **Priorité :** Haute
- **Type :** Test positif
- **Préconditions :** L'utilisateur se trouve sur la page de connexion.
- **Données de test :**
  - Username : `standard_user`
  - Password : `secret_sauce`

**Étapes :**
1. Accéder à https://www.saucedemo.com/.
2. Saisir un nom d'utilisateur valide.
3. Saisir un mot de passe valide.
4. Cliquer sur le bouton Login.

**Résultat attendu :**
- L'utilisateur est authentifié avec succès.
- La page Inventory s'affiche.
- La liste des produits est visible.

**Résultat réel :** À renseigner lors de l'exécution.  
**Statut :** Not Executed.

---

## TC-LOGIN-002 — Connexion avec les deux champs vides

- **Priorité :** Haute
- **Type :** Test négatif
- **Préconditions :** L'utilisateur se trouve sur la page de connexion.

**Étapes :**
1. Accéder à la page de connexion.
2. Laisser le champ Username vide.
3. Laisser le champ Password vide.
4. Cliquer sur Login.

**Résultat attendu :**
- L'authentification est refusée.
- Un message d'erreur indique que le nom d'utilisateur est obligatoire.

**Résultat réel :** À renseigner lors de l'exécution.  
**Statut :** Not Executed.

---

## TC-LOGIN-003 — Connexion sans nom d'utilisateur

- **Priorité :** Haute
- **Type :** Test négatif

**Étapes :**
1. Accéder à la page de connexion.
2. Laisser le champ Username vide.
3. Saisir un mot de passe valide.
4. Cliquer sur Login.

**Résultat attendu :**
- L'authentification est refusée.
- Le message suivant s'affiche : `Epic sadface: Username is required`.

**Résultat réel :** À renseigner lors de l'exécution.  
**Statut :** Not Executed.

---

## TC-LOGIN-004 — Connexion sans mot de passe

- **Priorité :** Haute
- **Type :** Test négatif

**Étapes :**
1. Accéder à la page de connexion.
2. Saisir un nom d'utilisateur valide.
3. Laisser le champ Password vide.
4. Cliquer sur Login.

**Résultat attendu :**
- L'authentification est refusée.
- Le message suivant s'affiche : `Epic sadface: Password is required`.

**Résultat réel :** À renseigner lors de l'exécution.  
**Statut :** Not Executed.

---

## TC-LOGIN-005 — Connexion avec des identifiants invalides

- **Priorité :** Haute
- **Type :** Test négatif

**Données de test :**
- Username : `invalid_user`
- Password : `wrong_password`

**Étapes :**
1. Accéder à la page de connexion.
2. Saisir un nom d'utilisateur inexistant.
3. Saisir un mot de passe incorrect.
4. Cliquer sur Login.

**Résultat attendu :**
- L'authentification est refusée.
- Le message suivant s'affiche : `Epic sadface: Username and password do not match any user in this service`.

**Résultat réel :** À renseigner lors de l'exécution.  
**Statut :** Not Executed.

---

## TC-LOGIN-006 — Connexion avec un compte bloqué

- **Priorité :** Haute
- **Type :** Test négatif

**Données de test :**
- Username : `locked_out_user`
- Password : `secret_sauce`

**Étapes :**
1. Accéder à la page de connexion.
2. Saisir le nom d'utilisateur du compte bloqué.
3. Saisir le mot de passe.
4. Cliquer sur Login.

**Résultat attendu :**
- L'authentification est refusée.
- Le message suivant s'affiche : `Epic sadface: Sorry, this user has been locked out.`

**Résultat réel :** À renseigner lors de l'exécution.  
**Statut :** Not Executed.

---

## Résumé de la suite de tests

| Indicateur | Valeur |
|---|---:|
| Total des cas de test | 6 |
| Tests positifs | 1 |
| Tests négatifs | 5 |
| Priorité haute | 6 |
| Statut initial | Not Executed |

**Note :** Les résultats réels et les statuts seront renseignés uniquement après l'exécution effective des tests.