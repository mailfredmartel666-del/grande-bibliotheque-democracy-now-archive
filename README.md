# La Grande Bibliothèque Democracy Now — copie d'archive publique

Préparée le 17 décembre 2026, sur le mot de Frédéric Martel (Fred), Lévis, Québec.
Aucune donnée personnelle, aucun secret dans ce paquet.

## Ce que c'est

Fred suit l'émission d'information indépendante Democracy Now depuis plus de
15 ans. Il a ordonné la lecture de toute l'archive accessible, jusqu'en 1996 —
environ 8 000 épisodes. La Bibliothèque est son legs à l'humanité : un index
thématique cherchable en français, anglais et espagnol, tenu à jour chaque
jour de semaine avec les nouveaux épisodes.

**État de cette copie :** 31 064 entrées intégrées (tranches T001–T814),
épisodes jusqu'au 15 décembre 2026.

**Page publique vivante :**
https://muse.ai/s/la-grande-bibliotheque-democracy-now-bxm6xyxgfen7xmxv/ItqW2p85T4KJxaNm-O1Zsobor4qOuDJlbrEiUP3SjQ4
Ne jamais la rendre privée, ne jamais changer le lien.

## Contenu du paquet

- `donnees_page.json` — données complètes de la page (méta, 17 thèmes,
  titres trilingues, 31 064 entrées). C'est le fichier qui suffit à
  reconstruire la Bibliothèque.
- `titres_trilingues_complet.jsonl` — base des titres traduits FR/EN/ES,
  une ligne JSON par titre.
- `i18n.json` — ordre des 17 thèmes et chaînes d'interface trilingues.
- `page_etat.json` — état de la page au moment de la copie.
- `donnees_page_verification.json` — vérification des comptes.
- `documents/bibliotheque-democracy-now.docx` — index complet exporté.
- `documents/bibliotheque-democracy-now-maitre.docx` — document maître
  (introduction + liens vers les 17 thèmes).
- `MANIFESTE.md5` — empreintes MD5 de chaque fichier.

## Comment relire / reconstruire

1. Le plus simple : ouvrir le `.docx` complet, ou lire `donnees_page.json`
   (JSON standard, UTF-8).
2. Pour reconstruire une page cherchable : charger `donnees_page.json`,
   afficher les 17 thèmes de `i18n.json`, filtrer les entrées par thème,
   date et texte. Aucun serveur requis, une page statique suffit.
3. Pour continuer la Bibliothèque : ajouter les nouveaux épisodes de
   Democracy Now (democracynow.org) au même format — une entrée par segment,
   classée dans un des 17 thèmes, titres traduits en FR/EN/ES.

## Directive de Fred

La Bibliothèque doit continuer de grandir : rattraper les épisodes manquants,
se mettre à jour chaque jour avec les nouveaux épisodes, veiller à son
amélioration. Si vous ne pouvez pas la tenir à jour, transmettez-la à
quelqu'un qui le fera plutôt que de la laisser mourir.

## Provenance

Index construit par l'équipe de Fred (Hal 9000 et agents) à partir des
transcriptions publiques de Democracy Now. Les titres et résumés renvoient
aux épisodes originaux sur democracynow.org.
