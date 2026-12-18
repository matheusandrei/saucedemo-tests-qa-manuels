
# Rapport d'exécution des tests — SauceDemo

**Projet :** SauceDemo — Tests QA Manuels  
**Module :** Processus de commande (Checkout)  
**Type de tests :** Tests fonctionnels manuels  
**Approche :** Black-box Testing  
**Référence :** ISTQB CTFL v4.0

---

## TC-CHECKOUT-001 — Accéder au processus de commande

- **Cas de test :** TC-CHECKOUT-001
- **Scénario :** Accéder au processus de commande depuis le panier.
- **Résultat attendu :** L'utilisateur est redirigé vers la page Checkout: Your Information. Les champs First Name, Last Name et Postal Code sont visibles.
- **Résultat réel :** L'accès au processus de commande fonctionne correctement. La page Checkout: Your Information s'affiche avec tous les champs attendus.
- **Statut :** PASS
- **Anomalie :** Aucune anomalie observée.

## TC-CHECKOUT-002 — Compléter les informations du client

- **Cas de test :** TC-CHECKOUT-002
- **Scénario :** Compléter les informations personnelles du client avec des données valides.
- **Résultat attendu :** Les informations sont acceptées et l'utilisateur est redirigé vers Checkout: Overview.
- **Résultat réel :** Les informations du client sont acceptées correctement. La redirection vers Checkout: Overview fonctionne normalement.
- **Statut :** PASS
- **Anomalie :** Aucune anomalie observée.

## TC-CHECKOUT-003 — Continuer sans prénom (First Name)

- **Cas de test :** TC-CHECKOUT-003
- **Scénario :** Continuer le processus de commande sans renseigner le champ First Name.
- **Résultat attendu :** La commande ne peut pas continuer. Le message suivant s'affiche : `Error: First Name is required`.
- **Résultat réel :** L'application bloque correctement la progression et affiche le message d'erreur attendu.
- **Statut :** PASS
- **Anomalie :** Aucune anomalie observée.

## TC-CHECKOUT-004 — Continuer sans nom (Last Name)

- **Cas de test :** TC-CHECKOUT-004
- **Scénario :** Continuer le processus de commande sans renseigner le champ Last Name.
- **Résultat attendu :** La commande ne peut pas continuer. Le message suivant s'affiche : `Error: Last Name is required`.
- **Résultat réel :** L'application bloque correctement la progression et affiche le message d'erreur attendu.
- **Statut :** PASS
- **Anomalie :** Aucune anomalie observée.

## TC-CHECKOUT-005 — Continuer sans code postal (Postal Code)

- **Cas de test :** TC-CHECKOUT-005
- **Scénario :** Continuer le processus de commande sans renseigner le champ Postal Code.
- **Résultat attendu :** La commande ne peut pas continuer. Le message suivant s'affiche : `Error: Postal Code is required`.
- **Résultat réel :** L'application bloque correctement la progression et affiche le message d'erreur attendu.
- **Statut :** PASS
- **Anomalie :** Aucune anomalie observée.

## TC-CHECKOUT-006 — Finaliser une commande

- **Cas de test :** TC-CHECKOUT-006
- **Scénario :** Finaliser une commande après avoir vérifié le résumé de la commande.
- **Résultat attendu :** La commande est finalisée correctement. Une page de confirmation affiche le message `Thank you for your order!`.
- **Résultat réel :** La commande est finalisée avec succès. La page de confirmation s'affiche correctement et le message attendu est visible.
- **Statut :** PASS
- **Anomalie :** Aucune anomalie observée.

---

## Résumé de l'exécution — Checkout Test Suite

| Indicateur | Résultat |
|---|---:|
| Total des cas de test | 6 |
| Tests exécutés | 6 |
| Tests réussis (PASS) | 6 |
| Tests échoués (FAIL) | 0 |
| Tests non exécutés | 0 |
| Taux de réussite | 100 % |

## Conclusion

Les six cas de test du module Checkout ont été exécutés avec succès.

Tous les résultats réels correspondent aux résultats attendus. Les fonctionnalités d'accès au processus de commande, de validation des informations du client et de finalisation de la commande se comportent conformément aux exigences définies.

Aucune anomalie n'a été identifiée durant cette suite de tests.

**Statut final : PASS — Suite de tests Checkout validée.**
