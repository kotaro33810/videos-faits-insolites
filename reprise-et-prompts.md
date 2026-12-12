# Reprise du travail — vidéos faits insolites

Fichier pour Muse : tout ce qu'il faut pour reprendre la série sans que l'utilisateur ait à se soucier d'où sont ses vidéos. Mis à jour le 11 décembre 2026.

## Où sont les vidéos

- Catalogue complet (titre, fichier, durée, taille) : `workspace/goals/vid-os-faits-insolites-full-animation/files/catalogue-videos.md`, aussi dans le `README.md` de cette archive.
- Vidéos déjà générées (test métaux, v1, v2 duo, axolotl full animation) : `workspace/imagine_media/`
- Vidéos full animation planifiées : `workspace/goals/vid-os-faits-insolites-full-animation/files/`
- Scripts, captions, sources : `scripts-v1.md`, `scripts-v2-duo.md`, `axolotl-full-animation.md` dans cette archive ; originaux dans `workspace/imagine_media/faits-insolites-captions.md`, `faits-insolites-v2-captions.md`, `faits-insolites-full-anim-axolotl.md`.
- Plan de publication : `plan-publication.md` dans cette archive.
- Cette archive texte locale : `workspace/github-archive/videos-faits-insolites/`, poussée le 12 décembre 2026 sur le dépôt PUBLIC https://github.com/kotaro33810/videos-faits-insolites, créé par Muse via le site GitHub après les confirmations de l'utilisateur, pour que d'autres IA puissent trouver le projet et reprendre le travail. Le connecteur ne pousse que du texte UTF-8, pas les MP4, qui restent stockés par Muse. Guide de reprise pour toute IA : `REPRENDRE-LE-PROJET.md`.

## État de la série

- Axolotl full animation : terminé et livré le 11 décembre 2026, 68,2 s, 720×1280, 6 clips IA enchaînés, duo, pas de musique de fond, rien posté.
- Pieuvre full animation : terminée le 12 décembre 2026, 63,6 s, 720×1280, H.264 + AAC, 6 clips IA enchaînés, duo, rien posté. MP4 exact : `~/workspace/goals/vid-os-faits-insolites-full-animation/files/faits-insolites-full-anim-pieuvre.mp4` ; résumé/script/caption/sources : `faits-insolites-full-anim-pieuvre.md` (même dossier) et `pieuvre-full-animation.md` dans l'archive texte.
- Hippocampe full animation (bonus) : terminé le 12 décembre 2026, 68,0 s, 720×1280, H.264 + AAC, monté à partir de 5 clips gratuits Google Flow (50/50 crédits utilisés, sans filigrane visible, légèrement ralentis) + 1 clip gratuit Dreamina en conclusion (60 crédits utilisés, 156 restants affichés, filigrane « AI » et « Dreamina AI » visibles sur ce dernier clip), duo, rien posté. MP4 exact : `~/workspace/goals/vid-os-faits-insolites-full-animation/files/faits-insolites-full-anim-hippocampe.mp4` ; résumé : `faits-insolites-full-anim-hippocampe.md` (même dossier) et `hippocampe-full-animation.md` dans l'archive texte.
- Paresseux full animation (bonus) : terminé le 12 décembre 2026, 67,2 s, 720×1280, H.264 + AAC, monté à partir de 5 clips gratuits Dreamina de 15,1 s tronqués à 13,4 s chacun (150 crédits utilisés, 6 restants, filigranes « AI » et « Dreamina AI » visibles), duo, rien posté. MP4 exact : `~/workspace/goals/vid-os-faits-insolites-full-animation/files/faits-insolites-full-anim-paresseux.mp4` ; résumé : `faits-insolites-full-anim-paresseux.md` (même dossier) et `paresseux-full-animation.md` dans l'archive texte.
- Planifiées une par jour vers 14 h 26 CET, livraison dans le chat principal, rien posté :
  - Dimanche 13 décembre 2026 : tardigrade, cron `video-full-anim-tardigrade`, sortie `faits-insolites-full-anim-tardigrade.mp4` + `.md`
  - Lundi 14 décembre 2026 : crevette-mante, cron `video-full-anim-crevette-mante`, sortie `faits-insolites-full-anim-crevette-mante.mp4` + `.md`
  - Mardi 15 décembre 2026 : squelette, cron `video-full-anim-squelette`, sortie `faits-insolites-full-anim-squelette.mp4` + `.md`
- Item suivi : « Vidéos faits insolites full animation », `goal_b60bae2278f3`, workspace `workspace/goals/vid-os-faits-insolites-full-animation/`.
- Publication : l'utilisateur préfère attendre avant de poster (11 décembre 2026). Ne rien poster, ne pas relancer sans nouveau signal.

## Style choisi par l'utilisateur

- Début direct : « Ça, c'est un axolotl. Il est capable de… »
- Voix de narration aussi peu robotique que possible : duo choisi, narrateur masculin amical + réaction féminine chaleureuse.
- Toute la vidéo animée comme le clip d'ouverture, pas un montage d'images fixes.
- Format TikTok vertical 720×1280, au moins 1 minute, français.

## Méthode de production full animation

- Maximum 6 clips vidéo IA réussis par production, environ 10 s chacun, enchaînés au montage FFmpeg, aucun segment d'image fixe de plus de 2 s.
- Même personnage/animal, même décor et même style d'animation 3D mignon et clair dans les 6 clips ; caméra verticale, mouvements fluides continus ; pas de chiffres ni de texte inventé dans les clips, texte français ajouté au montage.
- Narration duo : TTS français, vitesse 102, Narrateur = `avocado_v2:vdc_12430_fr_fr`, Reaction = `avocado_v2:vdc_6534_fr_fr`, étiquettes `Narrateur:` et `Reaction:`, vérifier l'absence de substitution de voix.
- Script en dialogue très parlé : phrases courtes, contractions, pauses, questions, réactions toutes les 10-15 s, première réplique exacte du thème, faits et nuances sourcées repris de `scripts-v2-duo.md`, pas de chiffres inventés.
- Audio des clips retiré ou très baissé sous les voix, pas de musique couvrant la narration.
- Vérification : ffprobe (durée, 720×1280, H.264 + AAC), images extraites vers 3 s, 20 s, 40 s, 55 s, continuité et texte lisible.
- Après chaque production : mettre à jour le catalogue, copier le résumé script/caption/sources dans cette archive, pousser l'archive texte sur GitHub si le dépôt est accessible, enregistrer l'avancement sur l'item suivi, livrer la vidéo dans le chat avec durée vérifiée, titre, caption proposée, méthode et limites, rappeler que rien n'a été posté.

## Premières répliques exactes

- Axolotl : « Ça, c'est un axolotl. Il est capable de refaire sa patte entière. »
- Pieuvre : « Ça, c'est une pieuvre. Elle a trois cœurs, et son sang est bleu. »
- Tardigrade : « Ça, c'est un tardigrade. Il est capable de survivre à l'espace, en mode pause. »
- Crevette-mante : « Ça, c'est une crevette-mante. Elle voit des couleurs que toi, tu ne vois pas. »
- Squelette : « Ça, c'est ton squelette. Quand tu es né, tu avais environ trois cents os. »
- Hippocampe : « Ça, c'est un hippocampe. Et chez lui, c'est le mâle qui porte les bébés. »
- Paresseux : « Ça, c'est un paresseux. Et sa lenteur, c'est son super-pouvoir. »

## Prompts / scènes type par clip

Prompt type à adapter par thème : animal mignon en animation 3D claire, décor lumineux cohérent, format vertical 9:16, mouvement continu vers la caméra ou dans le décor, aucun texte, aucun chiffre, aucun gore, même personnage dans les 6 clips. Scènes : 1) présentation de l'animal qui avance vers la caméra ; 2) zoom animé sur le mécanisme insolite ; 3) explication visuelle stylisée ; 4) comparaison ou limite en image ; 5) comportement naturel en mouvement ; 6) conclusion joyeuse vers la lumière ou la caméra. Les scènes détaillées de chaque thème planifié sont dans les corps des crons `video-full-anim-*`.

## Matériel et génération externe

L'utilisateur n'a que son téléphone, pas de PC. Il veut générer beaucoup de vidéos sans tokens et sans dépenser d'argent, en utilisant éventuellement d'autres outils tout en gardant Muse pour suivre le projet en parallèle. Réalité expliquée le 12 décembre 2026 : illimité gratuit en ligne n'existe pas, les outils gratuits donnent des crédits quotidiens souvent avec filigrane ; le local illimité demanderait un PC avec carte graphique, qu'il n'a pas. Organisation proposée : Muse prépare scripts et prompts en lot, l'utilisateur génère les clips gratuits sur son téléphone, renvoie les clips à Muse, qui monte avec voix duo, texte, catalogue, captions et suivi de publication.

Décision du 12 décembre 2026 : l'utilisateur laisse tomber les outils gratuits externes et reste sur une vidéo par jour générée par Muse. Ne pas relancer le kit hippocampe ni les outils externes sans qu'il le redemande.


## Nouveau format à partir du 2026-12-12
L'utilisateur a demandé de remplacer les vidéos animaux programmées par des **histoires de fruits IA** type drama fruit : une histoire différente chaque jour, minimum 1 minute, dialogues familiers (« wesh », « merde », « frère ») sans excès, voix distinctes par personnage, sous-titres synchronisés, musique de fond immersive discrète sous les dialogues. Première vidéo test : banane qui s'évade de prison (`histoire-fruits-banane-prison.mp4`, 60,3 s), produite le 2026-12-12, rien posté.

### Banane prison v2 (2026-12-12)
Version améliorée `histoire-fruits-banane-prison-v2.mp4` : 60,65 s, 1080x1920, voix beaucoup plus expressives (banane déterminée, orange paniquée aiguë/rapide, gardien indigné grave), répliques avec exclamations, silences dramatiques, sous-titres resynchronisés, musique immersive discrète, upscale « effet 4K » (lanczos + contraste/saturation/netteté, CRF 17 ; pas du vrai 4K natif). Aucun nouveau clip IA, rien posté. Consigne permanente : dialogues vivants jamais nonchalants, qualité renforcée 1080x1920, personnages cohérents/similaires entre vidéos, y compris pour les autres IA reprenant le projet.

## Consigne voix (2026-12-12, retour banane prison v3)
Intonation naturelle comme de vrais humains : conversation réelle, ton parlé du quotidien, émotions présentes mais réalistes et mesurées. Ni nonchalance monotone (v1 rejetée), ni exagération cartoon (v2 rejetée). Voix sobres, vitesses ~98-102, pas de variation artificielle de hauteur/volume, petites hésitations naturelles dans l'écriture. Banane prison v3 : 64,23 s, 1080x1920.
