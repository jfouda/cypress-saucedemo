# Tests E2E de Sauce Demo avec Cypress

Suite de tests automatisés de bout en bout (E2E) sur [Sauce Demo](https://www.saucedemo.com), un site e-commerce fictif conçu pour l'entraînement aux tests.

Projet réalisé dans le cadre de mon apprentissage de l'automatisation des tests. Il conserve volontairement deux versions de certains fichiers pour montrer l'évolution du code avant et après refactorisation.

## Fichiers de test

| Fichier | Contenu | Version |
|---|---|---|
| `connexion.cy.js` | 3 cas de test de connexion | Première version, connexion écrite dans chaque test |
| `connexionsimplifie.cy.js` | Les mêmes 3 cas de test | Refactorisée avec la commande `cy.login` |
| `panier.cy.js` | 4 cas de test du panier | Première version, connexion écrite dans le `beforeEach` |
| `paniersimplifie.cy.js` | Les mêmes 4 cas de test | Refactorisée avec la commande `cy.login` |
| `commande.cy.js` | 2 cas de test de commande | Écrite directement avec `cy.login` |

Les 5 fichiers, soit 16 tests exécutés, passent avec succès.

## Cas de test couverts

| Fonctionnalité | Cas de test | Type |
|---|---|---|
| Connexion | Connexion d'un utilisateur valide | Passant |
| | Refus d'un mauvais mot de passe | Non passant |
| | Refus d'un utilisateur bloqué | Non passant |
| Panier | Ajout d'un produit au panier | Passant |
| | Ajout de deux produits au panier | Passant |
| | Retrait d'un produit du panier | Passant |
| | Affichage du produit ajouté dans le panier | Passant |
| Commande | Commande complète jusqu'à la confirmation | Passant |
| | Refus de continuer sans prénom | Non passant |

## La refactorisation

Dans les premières versions, les mêmes lignes de connexion se répètent dans chaque fichier :

```javascript
cy.visit('https://www.saucedemo.com')
cy.get('[data-test="username"]').type('standard_user')
cy.get('[data-test="password"]').type('secret_sauce')
cy.get('[data-test="login-button"]').click()
```

Elles ont été regroupées dans une commande personnalisée, déclarée une seule fois dans `cypress/support/commands.js` :

```javascript
Cypress.Commands.add('login', (username, password) => {
  cy.visit('https://www.saucedemo.com')
  cy.get('[data-test="username"]').type(username)
  cy.get('[data-test="password"]').type(password)
  cy.get('[data-test="login-button"]').click()
})
```

Dans les versions simplifiées, la connexion tient en une ligne, valide ou non : `cy.login('standard_user', 'secret_sauce')`. Si la page de connexion change, une seule correction suffit. Les versions simplifiées passant avec les mêmes résultats que les premières, la refactorisation est validée par les tests eux-mêmes.

## Bonnes pratiques appliquées

- **Sélecteurs `data-test`** : les éléments sont ciblés par des attributs dédiés aux tests, plus stables que les classes CSS ou les textes
- **Commande personnalisée** : le code commun est écrit une seule fois et réutilisé
- **Tests indépendants** : chaque test repart d'un état propre grâce à `beforeEach`, et peut s'exécuter seul ou dans n'importe quel ordre
- **Vérifications à chaque étape** : contenu affiché, URL, messages d'erreur et effets de bord (panier vidé après commande)
- **Tests non passants** : on vérifie que l'accès est refusé, avec un message clair, et que l'utilisateur reste bloqué

## Prérequis

- [Node.js](https://nodejs.org) (version LTS)

## Installation

```bash
git clone https://github.com/jfouda/cypress-saucedemo.git
cd cypress-saucedemo
npm install
```

## Lancer les tests

| Commande | Effet |
|---|---|
| `npm test` | Exécute les 5 fichiers en mode headless, résultats dans le terminal |
| `npm run cy:open` | Ouvre l'interface Cypress pour lancer et observer les tests |

En cas d'échec, une capture d'écran est enregistrée dans `cypress/screenshots`.

## Structure du projet

```
cypress/
  e2e/saucedemo/      Les 5 fichiers de test
  support/
    commands.js       La commande personnalisée cy.login
    e2e.js            Chargement des commandes
cypress.config.js     Configuration de Cypress
package.json          Dépendances et scripts npm
```

## Pistes d'amélioration

- Exécution automatique via GitHub Actions à chaque modification
- Données de test externalisées dans `cypress/fixtures`
- Tests des autres comptes de démonstration (`problem_user`, `performance_glitch_user`)
- Tri des produits par prix et par nom
