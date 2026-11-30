# brouillon

Un brouillon ultra simple, comme `data:text/html, <html contenteditable>`, mais qui survit à un rechargement.

- Page blanche éditable, mise en forme et images collées conservées.
- Sauvegarde automatique dans le navigateur (IndexedDB), propre à chaque appareil, rien n'est envoyé nulle part.
- Fonctionne hors ligne (service worker).
- Pour tout effacer : Ctrl/Cmd + A puis Suppr.
- Collage : la mise en forme utile est gardée (gras, liens, listes, titres, tableaux, images), mais pas les couleurs, fonds et polices.
- Raccourci Chrome : `chrome://settings/searchEngines` → Recherche sur site → URL `https://bigbangx6.github.io/brouillon/?q=%s`.
  Le texte tapé après le raccourci est ajouté à la fin du brouillon, sauf s'il fait 2 caractères ou moins (juste pour ouvrir).
