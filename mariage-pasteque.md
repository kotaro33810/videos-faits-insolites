# Le mariage de la pastèque — Partie 1 (NOUVELLE MÉTHODE bouche animée)

- **Statut : BLOQUÉE le 2026-12-14 — quota vidéo quotidien épuisé, AUCUN clip généré, rien posté.**
- Tentative le 2026-12-14 vers 14 h 07 CET (enchaînement anticipé des productions du lendemain) : les 6 générations de clips ont toutes été refusées avec l'erreur `video_daily_budget_exhausted` (« Your video limit for the last 24 hours has been reached. Please try again later. », HTTP 429). Aucun MP4 produit : le fichier visé `histoire-fruits-mariage-pasteque.mp4` n'existe pas encore.
- **Reprise : relancer exactement les 6 prompts ci-dessous après la réinitialisation du quota** (le programme continue les 16-18 décembre, ce n'est pas la dernière vidéo ; ne pas perdre ce créneau, le décaler). Ne pas régénérer autre chose à la place, ne pas passer en TTS.
- Histoire d'origine : la pastèque épouse le melon, le citron jaloux tente de gâcher la fête, fin douce avec réconciliation. En NOUVELLE MÉTHODE 2026-12-14, elle devient une **Partie 1 avec cliffhanger** ; la réconciliation douce est réservée à la Partie 2.

## Méthode prévue (à appliquer à la reprise)
6 clips IA max, 1 réplique courte par clip prononcée par le personnage lui-même, bouche animée synchronisée (on doit presque lire sur les lèvres), audio natif conservé, **aucun TTS**. DA fruit mignon stylisé (cute stylized fruit face, not human face), gros plans émotionnels, bouche bien visible, aucun texte/logo/numéro/marque dans les clips. Post-production : dialogues **resserrés** (couper les silences morts en tête/queue de chaque clip, respirations ~0,3-0,6 s, ~45-55 s au total, pas de padding pour atteindre 1 minute ; références validées banane prison Partie 1 v3 48 s et poire détective Partie 1 v2 45,7 s), sous-titres français synchronisés sur les répliques natives, bruitages de mariage synchronisés (ambiance de jardin, invités, gasp collectif à la disparition des alliances, clochettes, sting + cœur qui bat au cliffhanger, applaudissements réalistes type fraise DJ v4 si ovation) et musique romantique immersive duckée sous les dialogues natifs, upscale renforcé 1080x1920 (lanczos, contraste/saturation/netteté, CRF 17). Gel final ~2,5 s « À SUIVRE... Partie 2 ». Couverture titrée lisible livrée avec la vidéo : « LE MARIAGE DE LA PASTÈQUE — LES ALLIANCES ONT DISPARU ! — PARTIE 1 » (gros plan pastèque en larmes ou citron tenant les alliances). **Vérification audio obligatoire avant livraison** : durée piste audio == durée vidéo (ffprobe par flux), aucun segment muet, niveau de chaque réplique (volumedetect/astats par segment), LUFS global — ne rien livrer sans ces chiffres. Drive + GitHub + catalogue à jour, rien posté sans accord.

## Personnages (tenues/morphologies variées)
- Pastèque mariée : grande/ronde, écorce verte rayée, robe de mariée blanche, voile, petit bouquet.
- Melon marié : ovale vert pâle, costume bleu marine, nœud papillon (différent du melon arrogant raisin rappeur/fraise DJ).
- Citron jaloux : petit/fin, costume gris clair, cravate jaune dénouée (différent du gardien citron banane prison et du citron boxeur).

## Script Partie 1 (cliffhanger)
1. **Pastèque** (larme de joie) : « Frère, aujourd'hui j'épouse le melon... c'est le plus beau jour de ma vie. »
2. **Melon** (tendre, protecteur) : « Wesh mon amour, t'es magnifique. Personne gâchera notre mariage. »
3. **Citron** (jaloux, caché derrière les fleurs) : « Merde... elle aurait dû m'épouser moi. Attendez voir la fête... »
4. **Pastèque** (panique, coussin d'alliances vide) : « Attends, les alliances ont disparu ! Qui les a prises ?! »
5. **Melon** (colère contenue, pointe le citron) : « Citron, je t'ai vu près du gâteau, frère. Rends-les maintenant ! »
6. **Citron** (en larmes, serre les deux alliances dorées contre lui, ne les rend pas) : « Pardon... je voulais juste que tu me regardes encore une fois. » — **À suivre... Partie 2** (réconciliation douce : le citron rend les alliances, est pardonné et invité à la fête, mariage célébré).

## Prompts exacts des 6 clips (à relancer tels quels à la reprise)
Base commune : vertical 9:16, high-quality 3D animation, cute stylized anthropomorphic fruit, not human face, emotional close-up, mouth clearly visible, French line lip-synced with native audio, no other dialogue, no text/logo/watermark/readable signs/numbers/brand.

1. `mariage-pasteque-p1-clip1` — Pastèque mariée, robe blanche + voile + bouquet, larme de joie, jardin de mariage ensoleillé : « Frère, aujourd'hui j'épouse le melon... c'est le plus beau jour de ma vie. » (voix féminine jeune naturelle, émue et joyeuse)
2. `mariage-pasteque-p1-clip2` — Melon ovale vert pâle, costume bleu marine + nœud papillon, arche de roses : « Wesh mon amour, t'es magnifique. Personne gâchera notre mariage. » (voix masculine jeune naturelle, chaude et protectrice)
3. `mariage-pasteque-p1-clip3` — Petit citron fin, costume gris clair, cravate jaune dénouée, à moitié caché derrière les fleurs, regard amer : « Merde... elle aurait dû m'épouser moi. Attendez voir la fête... » (voix masculine jeune naturelle, jalouse et amère)
4. `mariage-pasteque-p1-clip4` — Pastèque mariée en panique, larmes, coussin d'alliances vide, gâteau flou derrière : « Attends, les alliances ont disparu ! Qui les a prises ?! » (voix féminine jeune naturelle, paniquée ; gasp des invités en fond)
5. `mariage-pasteque-p1-clip5` — Melon en colère contenue, pointe hors champ, gâteau et fleurs flous derrière : « Citron, je t'ai vu près du gâteau, frère. Rends-les maintenant ! » (voix masculine jeune naturelle, en colère mais contrôlée)
6. `mariage-pasteque-p1-clip6` — Citron en gros plan, larmes, serre deux alliances dorées contre sa poitrine sans les rendre, golden hour : « Pardon... je voulais juste que tu me regardes encore une fois. » (voix masculine jeune naturelle, brisée et larmoyante ; mood cliffhanger)

## Caption proposée
Le mariage de la pastèque 🍉💍 Partie 1 — les alliances ont disparu en pleine cérémonie... et le citron jaloux les tient dans ses mains 😱 Abonne-toi pour la Partie 2 ! #dramafruit #fruitstory #iafruit #tiktokfrance #pourtoi
