# NexaLead AI

Prototype bilingue de suivi des prospects pour consultants et petites agences.

## Démo GitHub Pages

[Ouvrir le site](https://princeaholou90-star.github.io/nexalead-ai/) puis choisir « Ouvrir NexaLead ». La démo conserve les données dans le navigateur et utilise des modèles de texte locaux.

## Serveur local et IA

Téléchargez et décompressez [NexaLead-serveur-local.zip](./NexaLead-serveur-local.zip). Dans le dossier extrait, lancez `node server.cjs` avec Node.js 18 ou plus récent, puis ouvrez http://127.0.0.1:8787. Le serveur enregistre les prospects sur disque. Un modèle Ollama local installé permet de générer des brouillons avec l’IA. Le guide inclus décrit le démarrage et les tests.

## Fonctionnalités

Suivi des prospects, statuts, valeurs, dates de relance, recherche, tri, brouillons FR/EN, export CSV et sauvegarde JSON.

## Limites

Le serveur est individuel et local. Il ne fournit pas de comptes utilisateurs ni de synchronisation en ligne. GitHub Pages héberge uniquement la démo statique. Utilisez des données fictives pour les essais et sauvegardez régulièrement vos données.

## English

The GitHub Pages demo runs in the browser. The downloadable local server adds disk persistence and optional Ollama-based drafting. It does not provide hosted accounts or cloud synchronization.
