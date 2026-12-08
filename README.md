# Andantino en jeu

Carnet de défis pour travailler l'étude n°3 en la majeur (Andantino), op. 60 de Matteo Carcassi, à la guitare classique.

## Contenu

- **Pré-étude** : six échauffements tirés de l'étude (gamme, triolets à vide, chant sur l'arpège, enchaînement la, ré, mi7, basses tenues, passage difficile de B). Chacun rapporte des points et déverrouille les phrases qui l'utilisent.
- **Quiz** sur les armures et sur les accords de l'étude.
- **Manche interactif** pour rejouer la gamme de la majeur sur deux octaves.
- **Métronome** avec triolets et paliers à débloquer (♩ = 40 à 72), règle des trois exécutions sans faute.
- **Sections** notées en étoiles, **séance du jour**, rangs et badges.

## Synchronisation

La progression est gardée dans le navigateur, et synchronisée sur Supabase (projet « Music Noel », table `andantino_progress`) grâce à un code de synchronisation saisi sur chaque appareil. La table n'est pas lisible directement : l'accès passe uniquement par les fonctions `andantino_get(p_code)` et `andantino_save(p_code, p_state)`. La clé publiable incluse dans la page est prévue pour un usage côté navigateur.

## Publication

Fichier unique `index.html`, servi par GitHub Pages depuis la racine de la branche par défaut.
