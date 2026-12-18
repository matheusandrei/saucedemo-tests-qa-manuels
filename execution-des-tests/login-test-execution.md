# Rapport d'exécution des tests — SauceDemo

**Projet :** SauceDemo — Tests QA Manuels  
**Module :** Authentification (Login)  
**Type de tests :** Tests fonctionnels manuels  
**Approche :** Black-box Testing  
**Référence :** ISTQB CTFL v4.0

---

## TC-LOGIN-001 — Connexion avec identifiants valides

- **Cas de test :** TC-LOGIN-001
- **Scénario :** Connexion avec identifiants valides.
- **Résultat attendu :** Authentification réussie et redirection vers la page Inventory.
- **Résultat réel :** L'authentification fonctionne normalement. L'utilisateur est redirigé vers la page Inventory et la liste des produits s'affiche.
- **Statut :** PASS
- **Anomalie :** Aucune anomalie observée.

## TC-LOGIN-002 — Connexion avec les deux champs vides

- **Cas de test :** TC-LOGIN-002
- **Scénario :** Connexion sans renseigner le nom d'utilisateur ni le mot de passe.
- **Résultat attendu :** L'authentification est refusée. Le message suivant s'affiche : `Epic sadface: Username is required`.
- **Résultat réel :** L'application refuse l'authentification et affiche correctement le message attendu.
- **Statut :** PASS
- **Anomalie :** Aucune anomalie observée.

## TC-LOGIN-003 — Connexion sans nom d'utilisateur

- **Cas de test :** TC-LOGIN-003
- **Scénario :** Connexion avec un mot de passe valide, mais sans nom d'utilisateur.
- **Résultat attendu :** L'authentification est refusée. Le message suivant s'affiche : `Epic sadface: Username is required`.
- **Résultat réel :** L'application refuse l'authentification et affiche correctement le message attendu.
- **Statut :** PASS
- **Anomalie :** Aucune anomalie observée.

## TC-LOGIN-004 — Connexion sans mot de passe

- **Cas de test :** TC-LOGIN-004
- **Scénario :** Connexion avec un nom d'utilisateur valide, mais sans mot de passe.
- **Résultat attendu :** L'authentification est refusée. Le message suivant s'affiche : `Epic sadface: Password is required`.
- **Résultat réel :** L'application refuse l'authentification et affiche correctement le message attendu.
- **Statut :** PASS
- **Anomalie :** Aucune anomalie observée.

## TC-LOGIN-005 — Connexion avec des identifiants invalides

- **Cas de test :** TC-LOGIN-005
- **Scénario :** Connexion avec des identifiants invalides.
- **Données de test :**
  - Username : `invalid_user`
  - Password : `wrong_password`
- **Résultat attendu :** L'authentification est refusée. Le message suivant s'affiche : `Epic sadface: Username and password do not match any user in this service`.
- **Résultat réel :** L'application refuse l'authentification et affiche correctement le message attendu.
- **Statut :** PASS
- **Anomalie :** Aucune anomalie observée.

## TC-LOGIN-006 — Connexion avec un compte bloqué

- **Cas de test :** TC-LOGIN-006
- **Scénario :** Tentative de connexion avec un compte utilisateur bloqué.
- **Données de test :**
  - Username : `locked_out_user`
  - Password : `secret_sauce`
- **Résultat attendu :** L'authentification est refusée. Le message suivant s'affiche : `Epic sadface: Sorry, this user has been locked out`.
- **Résultat réel :** L'application refuse l'authentification et affiche correctement le message attendu.
- **Statut :** PASS
- **Anomalie :** Aucune anomalie observée.

---

## Résumé de l'exécution — Login Test Suite

| Indicateur | Résultat |
|---|---:|
| Total des cas de test | 6 |
| Tests exécutés | 6 |
| Tests réussis (PASS) | 6 |
| Tests échoués (FAIL) | 0 |
| Tests non exécutés | 0 |
| Taux de réussite | 100 % |

## Conclusion

Les six cas de test du module d'authentification ont été exécutés avec succès.

Tous les résultats réels correspondent aux résultats attendus. Les validations positives et négatives se comportent conformément aux exigences définies.

Aucune anomalie n'a été identifiée durant cette suite de tests.

**Statut final : PASS — Suite de tests Login validée.**