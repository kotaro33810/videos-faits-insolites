# Reprendre le projet — histoires de fruits IA (drama fruit)

## NOUVELLE MÉTHODE 2026-12-14 — bouche animée, histoires en parties (FAIT FOI, remplace l'ancienne méthode TTS)
Décidée par l'utilisateur le 2026-12-14 après validation du test `test-bouche-animee.mp4`, pour concurrencer des comptes type @craiftia (32,6k abonnés, histoires en parties, gros plans émotionnels, couvertures titrées). En cas de contradiction avec tout ce qui suit, cette section prévaut.

- **Dialogues natifs obligatoires** : les personnages prononcent eux-mêmes leurs répliques dans les clips générés, bouche animée synchronisée avec les mots (on doit presque lire sur les lèvres), audio natif du clip conservé. **INTERDIT** : voix TTS / narration posées par-dessus l'image, audio des clips retiré pour doublage.
- **1 réplique courte par clip** (~10 s), personnage parlant au premier plan, bouche bien visible, face ou trois-quarts, gros plans émotionnels fréquents (larme, colère, joie dès les premières secondes).
- **DA fruit mignon stylisé** : contraindre le prompt (« cute stylized fruit face, not human face »), pas de visage humain réaliste. Aucun texte, logo, marque ni numéro dans les clips (no text, no logo, no watermark, no readable signs, no numbers).
- **Histoires en PARTIES avec cliffhanger** (Partie 1, Partie 2…) pour donner envie de s'abonner, plutôt qu'histoires complètes isolées. Les histoires programmées deviennent des Parties 1 avec suite annoncée, sauf suite déjà existante (ex. citron braqueur, la suite = Partie 2).
- **Couverture titrée lisible** pour chaque vidéo (titre + Partie X, gros plan émotionnel), livrée avec la vidéo.
- **Dialogues resserrés, pas de silence mort entre répliques** (retour utilisateur 2026-12-14 sur banane prison Partie 1 : « nettement mieux », mais le camarade mettait un petit moment avant de répondre) : au montage, couper les silences morts en tête/queue de chaque clip pour que la réponse enchaîne presque immédiatement, en ne gardant que des respirations naturelles courtes (~0,3-0,6 s). Ne jamais laisser un clip de 10 s entier si la réplique se termine tôt.
- **Post-production** : bruitages réalistes et musique immersive ajoutés en post sans écraser le dialogue natif (ducking sous les répliques) ; sous-titres français synchronisés sur les répliques natives. Applaudissements/foule réalistes (claps individuels décalés, jamais de boucle uniforme), référence fraise DJ v4 pour le niveau de bruitages.
- **Inchangé** : cadence 4 vidéos/jour aux mêmes horaires jusqu'au 18 décembre, livraison dans le chat, enregistrement Drive + mise à jour GitHub à chaque production, rien posté sans l'accord explicite de l'utilisateur, outfits/morphologies variés pour les personnages réutilisés (pas de copié-collé), max 6 clips générés par vidéo, vertical 1080x1920 qualité renforcée, dialogues familiers (« wesh », « merde », « frère ») sans excès.
- **Anciennes vidéos** : toutes les vidéos produites avant le 14 décembre 2026 en méthode TTS sont à refaire en nouvelle méthode avant publication ; elles restent en stock comme brouillons de scénario.


> **Changement de format le 2026-12-12 au soir, à lire en premier.** Le projet n'est plus les vidéos d'animaux « faits insolites » (elles restent en stock) mais des histoires de fruits anthropomorphes 3D expressifs, une histoire différente et complète par vidéo, minimum 1 minute, vertical, export final 1080x1920 qualité renforcée type effet 4K. Dialogues familiers (« wesh », « merde », « frère ») sans excès, voix distinctes, intonation naturelle comme de vrais humains — ni nonchalante, ni cartoon — référence validée : banane prison version 3. Même DA, personnages similaires/cohérents, sous-titres synchronisés, musique immersive discrète, fins variées. Histoires déjà programmées du 13 au 18 décembre à ne pas refaire : citron braqueur, pomme tricheuse, ananas naufragé, poire détective, mariage de la pastèque, mangue trop mûre, raisin star, fraise trahie, citrouille maire, avocat avocat, pêche en voyage, noix de coco au loto. Ne rien poster sans l'accord de l'utilisateur. Les sections ci-dessous décrivent l'ancien format animaux et l'historique ; en cas de contradiction, ce bandeau et les sections « Nouveau format » / « Retours utilisateur » en bas du fichier font foi.


Ce dépôt public contient tout le contexte texte du projet pour qu'une autre IA puisse reprendre le travail là où il s'est arrêté. Les vidéos MP4 ne sont pas dans ce dépôt : elles sont stockées par Muse, qui peut les renvoyer à l'utilisateur sur demande. Ce dépôt contient les scripts, prompts, captions, sources et le catalogue.

## Lire dans cet ordre
1. `README.md` — catalogue des vidéos déjà produites (titre, fichier, durée, sujet).
2. `reprise-et-prompts.md` — état de la série, style choisi, méthode de production, premières répliques exactes, prompts type.
3. `axolotl-full-animation.md` et `pieuvre-full-animation.md` — exemples complets des deux dernières vidéos (script duo, prompts des 6 clips, caption, sources).
4. `scripts-v2-duo.md` — scripts duo et faits sourcés des 5 thèmes.
5. `plan-publication.md` et `compte-tiktok-a-preparer.md` — compte TikTok @animaux.insolite7, bio « 🎬 1 fait insolite par jour », ordre de publication envisagé.

## État au 12 décembre 2026
- Fait : axolotl full animation (11 déc., 68,2 s) et pieuvre full animation (12 déc., 63,6 s), vertical 720×1280, 6 clips IA enchaînés, voix duo, rien posté.
- Planifié par Muse, une vidéo par jour vers 14 h 26 CET : tardigrade (13 déc.), crevette-mante (14 déc.), squelette (15 déc.).
- L'utilisateur préfère attendre avant de poster. Ne rien publier sans son accord explicite sur la vidéo et la caption exactes.
- Compte TikTok @animaux.insolite7 : bio et photo de profil choisies mais pas encore mises en place (blocages de connexion TikTok) ; nouvel essai prévu le 12 décembre au soir.

## Règles de style non négociables
- Français, format TikTok vertical 720×1280, au moins 1 minute.
- Ouverture directe : « Ça, c'est un axolotl. Il est capable de… »
- Toute la vidéo animée, aucun montage d'images fixes.
- Narration en duo la moins robotique possible : narrateur masculin amical + réaction féminine chaleureuse, dialogue très parlé, réactions toutes les 10-15 secondes.
- Faits exacts et nuancés, sources citées, aucun chiffre inventé, aucun texte inventé dans les clips (texte français ajouté au montage).
- Pas de musique couvrant les voix.

## Ce qu'une autre IA peut faire avec ce dépôt
Écrire le script et les prompts de la prochaine vidéo, proposer de nouveaux thèmes, préparer captions et hashtags, générer des clips si elle en a la capacité, relire et améliorer un script. Après chaque avancée, mettre à jour le catalogue et ajouter la fiche de la vidéo dans ce dépôt pour que le travail reste reprenable.

## Direction artistique (DA) à conserver
L'utilisateur veut que toute IA qui reprend le projet garde globalement la même direction artistique que celle déjà utilisée, avec des améliorations possibles mais sans changer l'identité de la série : animation 3D mignonne et claire, animal sympathique et expressif toujours identique d'un clip à l'autre, décor lumineux et coloré cohérent (océan turquoise pour les animaux marins), caméra verticale, mouvements fluides continus, texte français gros et lisible ajouté au montage, ouverture « Ça, c'est… », narration duo. Toute amélioration doit servir la lisibilité, la rétention et la cohérence, pas repartir dans un autre style.

## Nouveau format depuis le 2026-12-12 : histoires de fruits IA (drama fruit)
À la demande de l'utilisateur, les vidéos animaux programmées sont remplacées par des histoires de fruits anthropomorphes 3D expressifs (bras, jambes, vêtements, décor cinématographique), une histoire différente et complète par vidéo, environ 60-75 s, vertical 720x1280, dialogues familiers en français avec un peu d'argot (« wesh », « merde », « frère ») sans excès ni insultes graves, voix distinctes par personnage, sous-titres français lisibles. Même DA d'une vidéo à l'autre, aucun logo de marque dans les clips. Stratégie : 2 vidéos par jour, une produite par Muse (~14h26) et une bonus gratuite via Google Flow/Dreamina/autres outils (~16h06), montée par Muse. Musique de fond immersive discrète sous les dialogues, style tendance TikTok drama (piano/émotionnel ou tension selon la scène), jamais couvrant les voix, libre de droits ou générée. Exemple d'histoire demandée : un fruit pas très joli, un peu trop mûr, embêté par les autres à cause de sa différence, avec une belle morale à la fin.

## Retours utilisateur du 2026-12-12 sur la banane prison (à appliquer partout)
Référence validée : la version 3 de « La banane s'évade de prison à la cuillère » (64 s, 1080x1920). Les visuels sont jugés bons. Intonation des dialogues : naturelle comme de vrais humains, conversation réelle entre potes, émotions présentes mais réalistes et mesurées, petites hésitations naturelles dans l'écriture, voix sobres (vitesses ~98-102, pas de variation artificielle de hauteur/volume). À éviter absolument : la nonchalance monotone de la v1 et l'exagération cartoon/expressive de la v2, toutes deux rejetées par l'utilisateur. Rendu haute qualité type « effet 4K » : export final 1080x1920, netteté/contraste/saturation renforcés avec filtre, sans dégrader (upscale amélioré, pas du vrai 4K natif). Toute IA reprenant le projet doit garder la même qualité, la même DA et des personnages similaires/cohérents d'une vidéo à l'autre (mêmes designs de fruits récurrents quand ils reviennent).
Fins variées : la chute humoristique est appréciée mais pas obligatoire à chaque vidéo ; une histoire peut bien se terminer, mal se terminer, ou se finir en suspens avec une suite possible. Varier les fins d'une vidéo à l'autre.

## Mise à jour 2026-12-13 — session sur le Muse d'un ami
- Trois vidéos produites là-bas dans la DA de référence, à ne pas refaire : « Le kiwi qu'on prenait pour un ballon » (64 s, fin heureuse ; petite bannière de marque visible vers 60 s, l'utilisateur garde comme ça pour le moment, bannière à enlever plus tard avec Muse ou CapCut), « Le citron braqueur » (64 s, fin en suspens, validée « on la garde comme ça » ; une suite est prévue/nécessaire), « La pomme tricheuse » (64 s, fin triste, validée et finalisée le 2026-12-13).
- Les productions citron/pomme programmées le 13 décembre chez Muse d'origine ont été annulées pour éviter les doublons. Programme restant : ananas naufragé + poire détective (14 déc.), mariage de la pastèque + mangue trop mûre (15), raisin star + fraise trahie (16), citrouille maire + avocat avocat (17), pêche en voyage + noix de coco au loto (18), vers 10 h 26 et 12 h 06 CET. Prévoir ensuite la suite du citron braqueur.
- Leçon : ne jamais nommer un studio/marque dans un prompt (logo incrusté). Toujours « high-quality 3D animation », « no text, no logo, no watermark, no readable signs, no brand ».
- Rien posté sur TikTok.

## Règle personnages (2026-12-13)
- Quand un personnage revient (Banane, Orange, etc.), varier son outfit à chaque histoire pour éviter l'effet « copié-collé » : vêtements, accessoires et même morphologie peuvent changer (banane plus costaude ou plus grosse, etc.). Même DA et même espèce reconnaissable, mais pas le même personnage cloné. Vaut pour tous les personnages réutilisés. Seule exception : une suite directe peut garder une cohérence plus forte, tout en changeant de tenue si l'histoire s'y prête.

## Rythme 4 vidéos/jour (décidé 2026-12-13)
- À partir du 2026-12-13 : 4 vidéos/jour vers 10 h 26 (Muse), 12 h 06 (bonus gratuit Dreamina/Flow), 14 h 26 (Muse), 16 h 06 (bonus gratuit rotation Flow/Dreamina/PixVerse/Kling/Hailuo, crédits gratuits uniquement). Histoires supplémentaires : 13 déc. fraise DJ + avocat boxeur ; 14 déc. kiwi détective adjoint + orange marathon ; 15 déc. citron professeur + banane pompier ; 16 déc. poire chanteuse d'opéra + melon gardien de phare ; 17 déc. pêche surfeuse + raisin magicien ; 18 déc. mangue astronaute + fraise maire adjointe. Suite du citron braqueur le 19 déc. vers 10 h 26.

## Bruitages obligatoires (retour utilisateur 2026-12-13)
L'utilisateur trouve l'audio trop plat sans bruitages. Référence validée : « La fraise DJ » v4 (voir ci-dessous). Chaque production doit intégrer dès le montage des bruitages synchronisés (ambiance du lieu, pas, portes, foule, sons comiques discrets aux chutes, effets liés à l'action) et une musique immersive qui baisse sous les dialogues (ducking), voix toujours intelligibles en priorité. Voir la section « Version 2 — bruitages » de fraise-dj.md.
Précision voix (2026-12-13) : après validation des bruitages v2, l'utilisateur a demandé de baisser légèrement les voix. Voix légèrement en retrait (environ -3 dB), toujours intelligibles.
Applaudissements réalistes obligatoires (retour utilisateur 2026-12-13 sur la fraise DJ v3 : applaudissements synthétisés pas réalistes, ça ne lui plaît pas) : foule de claps individuels désynchronisés — chaque spectateur avec son tempo propre qui dérive, ses démarrages/arrêts étalés (montée/descente naturelle), son timbre de paume, sa distance (gain + filtrage passe-bas, loin = sourd) et son panoramique — plus réverbération du lieu ; acclamations en voix de foule ; claps rythmés avec offsets humains individuels et entrées progressives. Jamais de boucle uniforme ni d'effet « pluie de claps ». Référence audio à jour : « La fraise DJ » v4. Le 2026-12-13, les bruitages manquants ont été ajoutés aux premières vidéos : banane prison v4, kiwi ballon v2, citron braqueur v2, pomme tricheuse v2, banane livreuse v2, raisin rappeur v2 (toutes déposées sur Drive, rien posté).

## Mise à jour 2026-12-14 — L'ananas naufragé produite
« L'ananas naufragé » produite le 2026-12-14 au créneau ~10 h 26 CET (66,2 s, 1080x1920, fin en suspens sur une vague géante au moment de prendre la mer, suite possible), déposée sur Drive, rien posté. Fiche : `ananas-naufrage.md`. Coco y est petit/rond, chapeau de paille, chemise corail à fleurs : varier visiblement pour « La noix de coco au loto » (18 décembre). Ne pas refaire cette histoire ; une suite du naufrage est envisageable plus tard si l'utilisateur la demande.

## Mise à jour 2026-12-14 — Banane prison Partie 1 refaite en nouvelle méthode
« La banane s'évade de prison — Partie 1 » produite le 2026-12-14 en avance (« le plus tôt possible ») : 62,5 s, 1080x1920, 6 clips bouche animée/audio natif, couverture titrée, cliffhanger ombre du gardien, Drive + catalogue à jour, rien posté, statut PRÊTE À POSTER (validation utilisateur en attente). Fiche : `banane-prison-partie1-bouche.md`. Ne pas refaire la Partie 1 ; la Partie 2 (évasion/toit/chute ou capture) reste à produire quand l'utilisateur la demandera/programmera. Anciennes versions TTS banane prison : à ne pas poster.

## Mise à jour 2026-12-14 — Poire détective Partie 1 produite (nouvelle méthode)
« La poire détective — Partie 1 » produite le 2026-12-14 au créneau bonus ~12 h 06 CET : 62,5 s, 1080x1920, 6 clips bouche animée/audio natif (générateur intégré, fallback signalé, pas Flow/Dreamina), couverture titrée, cliffhanger « Il est juste derrière toi ! », Drive + catalogue à jour, rien posté, statut PRÊTE À POSTER (validation utilisateur en attente). Fiche : `poire-detective.md`. Ne pas refaire la Partie 1 ; la Partie 2 (révélation du vrai voleur, résolution heureuse) reste à produire quand l'utilisateur la demandera/programmera. Raisin ici en chemise rayée turquoise sans casquette : varier visiblement pour « Le raisin devient star » (16 décembre).
