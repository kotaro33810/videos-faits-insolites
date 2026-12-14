# Le citron braqueur — Partie 1 (NOUVELLE MÉTHODE bouche animée, 2026-12-14)

- **Statut : PRÊTE À POSTER** (nouvelle méthode, en attente de validation utilisateur — rien posté). Les anciennes versions TTS `histoire-fruits-citron-braqueur.mp4` et `-v2.mp4` sont **ancienne méthode, à ne pas poster**. La suite déjà programmée le 19 décembre 2026 devient la **Partie 2** (fuite / poursuite de l'inspecteur Melon).
- Fichier : `histoire-fruits-citron-braqueur-partie1-bouche.mp4` — 40,7 s resserrées (dialogues resserrés, aucun padding ; standard 2026-12-14 qui prime sur l'ancien minimum 1 minute), vertical 1080x1920, H.264 + AAC stéréo 48 kHz, -18,4 LUFS, pic vrai -1,6 dBTP.
- Couverture titrée : `histoire-fruits-citron-braqueur-partie1-couverture.jpg` (1080x1920, « LE CITRON BRAQUEUR — Il voulait juste sa photo de famille… — PARTIE 1 », gros plan larme avec la photo).
- Drive : vidéo https://drive.google.com/file/d/10T8nxvVac7j0hflnxHumicYHzIIcKPZP/view?usp=drivesdk (« Vidéo finale - Le citron braqueur Partie 1 (bouche animée).mp4 ») + couverture https://drive.google.com/file/d/1Xb1_eHWn8w1-dKyu09xA_xbK6kU9IHMd/view?usp=drivesdk (« Couverture - Le citron braqueur Partie 1.jpg »).
- Produite le 2026-12-14 en avance (lancée ~13 h 48 CET à la demande de l'utilisateur, au lieu du créneau 18 h 53 ; garde anti-doublon sur le créneau du soir), refonte de l'histoire d'origine en NOUVELLE MÉTHODE (voir `REPRENDRE-LE-PROJET.md`).

## Méthode
6 clips IA générés (max respecté), 1 réplique courte par clip prononcée par le personnage lui-même, bouche animée synchronisée (gros plans émotionnels, bouche bien visible), **audio natif conservé, aucun TTS**. DA fruit mignon stylisé (pas de visage humain), aucun texte/logo/numéro/marque dans les clips (un panneau « EXIT » apparu en arrière-plan du clip 6 a été flouté au montage ; vérifié sur images). **Dialogues resserrés** : silences morts coupés en tête/queue de chaque clip d'après l'activité audio native (respirations ~0,6 s), réponses enchaînées, aucun clip de 10 s laissé entier. Post-production : sous-titres français sur les répliques natives, musique tension (pad + piano) et bruitages ajoutés en post (ambiance banque de nuit, cœur qui bat au guet et à l'arrivée du melon, clics du cadran du coffre, porte qui claque, alarme lointaine, sting au cliffhanger) duckés sous les dialogues natifs par sidechain, upscale renforcé 720x1280 → 1080x1920 (lanczos, contraste/saturation/netteté, CRF 17). Gel final 2,5 s « À SUIVRE... Partie 2 » sur l'inspecteur Melon.

## Vérification audio (obligatoire, avant livraison)
- Durée piste vidéo 40,73 s / piste audio 40,70 s (ffprobe par flux) : égales.
- Aucun segment muet : 0 fenêtre de 0,5 s sous -55 dB RMS sur les 6 répliques.
- Niveau par réplique (RMS) : -19,1 / -18,0 / -18,6 / -18,5 / -18,5 / -18,0 dB — homogène.
- Global : -18,4 LUFS, pic vrai -1,6 dBTP (références validées : banane prison Partie 1 v3 -17,4 LUFS, poire détective Partie 1 v2).

## Personnages (tenues/morphologies variées vs anciennes versions)
- Citron : grand/fin, manteau noir long, écharpe rouge (ancien gardien de la banque).
- Banane : petit/trapu, hoodie vert, casquette à l'envers (guet).
- Inspecteur Melon : gros/rond, trench beige, lampe torche.

## Script Partie 1 (cliffhanger)
1. **Citron** (larme) : « Frère, je braque pas pour l'argent... je veux juste ma photo de famille. »
2. **Banane** (panique) : « Merde, t'es fou ?! L'alarme va sonner d'une seconde à l'autre ! »
3. **Citron** (coffre, émotion) : « Trente ans gardien ici... et ils m'ont tout pris, même ça. »
4. **Banane** (guet, terreur) : « Wesh, dépêche-toi ! J'entends des pas, frère ! »
5. **Citron** (photo, larmes de joie) : « Ça y est... c'est elle. Ma famille... je l'ai retrouvée. »
6. **Inspecteur Melon** (torche, colère) : « Personne bouge ! Citron, je savais que c'était toi ! » **À suivre... Partie 2** (19 décembre).

## Caption proposée
Il braque une banque… pour une photo de famille 🍋😢 Partie 1 — l'inspecteur Melon vient d'arriver, ça va chauffer 😱 Abonne-toi pour la Partie 2 ! #dramafruit #fruitstory #iafruit #tiktokfrance #pourtoi
