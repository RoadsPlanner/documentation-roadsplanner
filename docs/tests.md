# Tests

L'application est testée avec [Vitest](https://vitest.dev/). Les tests se trouvent dans le dossier `test/` du dépôt [roadsplanner](https://github.com/RoadsPlanner/roadsplanner), et à côté des écrans et des composants qu'ils vérifient, dans `src/`.

## Trois types de tests

| Type | Dossier | Ce qui est testé | Base de données | Nombre |
| --- | --- | --- | --- | --- |
| Unitaires | `test/unit/` | les fonctions du code, une par une | non | 256 |
| Intégration | `test/integration/` | l'API complète, avec de vraies requêtes HTTP | oui (PostgreSQL) | 100 |
| Interface | `src/**/*.test.tsx` | les écrans et les composants, dans un navigateur simulé | non | 169 |

Au total, **525 tests** (relevé du 4 décembre 2026, après la release R2).

## Tests unitaires

Ils vérifient le code partagé entre le navigateur et le serveur (`src/lib`), le code du serveur (`src/server`) et la recherche de lieux faite par le navigateur.

| Dossier | Ce qui est vérifié |
| --- | --- |
| `test/unit/lib/` | dates et durées des étapes, règle « rien avant la date du jour », affichage en français, rôles, statut et statistiques d'un roadtrip, budget, activités, notifications, visuels et types de fichiers, numéros de téléphone, fiche d'un hébergement OpenStreetMap, itinéraire GPS en plusieurs étapes |
| `test/unit/server/` | contrôle des données reçues par l'API, hachage des mots de passe et cookie de session, en-têtes de sécurité (politique de sécurité du contenu, services externes autorisés) |
| `test/unit/client/` | recherche d'un hébergement par son nom : filtres, tri par distance, remplissage de l'adresse et du téléphone |

## Tests d'intégration

Ils envoient de vraies requêtes à l'API, branchée sur une base PostgreSQL de test.

| Fichier | Ce qui est vérifié |
| --- | --- |
| `api.test.ts` | inscription, connexion, déconnexion, e-mail déjà utilisé, étapes qui se chevauchent, droits d'un lecteur et d'une personne extérieure |
| `date-du-jour-planification.test.ts` | impossible de planifier un roadtrip ou une activité avant aujourd'hui ; un roadtrip déjà commencé reste modifiable |
| `hebergement-dates-visuel.test.ts` | dates, coût et visuel de l'hébergement (10 Mo au maximum) |
| `securite-hebergement.test.ts` | requêtes trop volumineuses refusées, visuel servi sans risque |
| `budget.test.ts` | budget prévu, répartition et dépenses |
| `activities.test.ts` | activités d'une étape et photo de couverture |
| `notifications.test.ts` | notifications et klaxons |
| `demarrage.test.ts` | accueil au premier lancement et autorisation de la localisation |
| `bugs-r2.test.ts` | bugs trouvés pendant la recette de la R2, reproduits pour qu'ils ne reviennent pas |

## Tests de l'interface

Les fichiers `*.test.tsx` rangés à côté des écrans (`src/screens/`) et des composants (`src/components/`) affichent l'écran dans un navigateur simulé (jsdom) et l'utilisent comme une personne le ferait, avec Testing Library : remplir le formulaire d'hébergement, choisir des dates, ouvrir l'itinéraire dans le GPS, se déplacer au clavier.

## Lancer les tests

Créer une fois la base de test, puis recopier dans le fichier `.env` la ligne `TEST_DATABASE_URL` du fichier `.env.example` :

```bash
docker compose exec db createdb -U roadsplanner roadsplanner_test
```

Lancer tous les tests :

```bash
npm test
```

!!! warning "Base de test"
    La base indiquée dans `TEST_DATABASE_URL` est vidée à chaque lancement. Il ne faut jamais utiliser la base de développement.

Sans `TEST_DATABASE_URL`, les 100 tests d'intégration sont ignorés sur un poste de développement. Dans l'intégration continue, ils sont obligatoires : la CI échoue si un seul test est ignoré.

Pour relancer les tests automatiquement à chaque modification :

```bash
npm run test:watch
```
