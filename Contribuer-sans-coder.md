# Contribuer sans coder

Vous êtes ingénieur procédés, méthodes, automaticien, technicien de maintenance, qualiticien ou préventeur ? Vos tickets portent les étiquettes `process`, `automatisme`, `maintenance` ou `qhse`. Ils se font entièrement depuis le site GitHub : **rien à installer**.

## 1. Prendre un ticket

1. Ouvrez les [issues](https://github.com/beezzy-coach/Atelier-Zero/issues) et filtrez par votre étiquette.
2. Choisissez un ticket 🟢 pour commencer et écrivez « Je prends ! » en commentaire.
3. Lisez le **Livrable** indiqué dans le ticket : un fichier de `config/usine/`, une page de ce wiki ou une spécification.

## 2. Modifier un fichier de l'usine

1. Ouvrez le dossier [`config/usine/`](https://github.com/beezzy-coach/Atelier-Zero/tree/main/config/usine) et cliquez sur le fichier.
2. Cliquez sur le crayon ✏️ (*Edit this file*).
3. Modifiez le texte. Respectez l'indentation (deux espaces) : c'est elle qui structure le fichier YAML.
4. Cliquez sur **Commit changes…**, choisissez *Create a new branch and start a pull request*, décrivez votre changement et citez le ticket (`ATZ-0XX`).
5. Dans la Pull Request, écrivez `Closes #<numéro de l'issue>`. La CI vérifie que le fichier est valide ; si elle est rouge, ouvrez le détail : il indique la ligne en erreur.

## 3. Modifier une page du wiki

1. Ouvrez la page, cliquez sur **Edit**.
2. Écrivez en Markdown : titres `##`, listes `-`, tableaux `| a | b |`. Les schémas peuvent s'écrire en [Mermaid](https://mermaid.js.org/) dans un bloc ` ```mermaid `.
3. Remplissez le message de modification en bas (ex. `Production et TRS : définition du temps requis (ATZ-005)`) et enregistrez.
4. Signalez-le en commentaire du ticket.

## 4. Écrire une bonne spécification

- Partez d'un cas concret de l'atelier.
- Donnez des **exemples chiffrés** avec le résultat attendu : ils deviendront les tests des développeurs.
- Dites ce qui se passe dans les cas limites (machine à l'arrêt toute la journée, panne pendant une pause…).

## 5. Faire une recette

Quand un développeur livre une fonctionnalité issue de votre travail, il vous cite dans sa Pull Request. Testez-la sur la [démo en ligne](https://beezzy-coach.github.io/Atelier-Zero/) ou en local, puis dites dans la Pull Request si c'est conforme, avec une capture d'écran si quelque chose ne va pas.
