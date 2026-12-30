# Journal des versions

La version de l'app suit celle de RustNVR (voir le
[CHANGELOG de RustNVR](https://github.com/Guiyomee/RustNVR/blob/main/CHANGELOG.md)).

## 2026.12.03

- RustNVR 2026.12.03 : notifications au choix (vidéo seule, texte propre,
  langue de RustNVR), modèle de vision en test (phrase et second avis sur
  les personnes), voitures garées sans événement, moins de fausses alertes,
  compteurs d'objets par type et par zone dans Home Assistant, parole par
  la caméra, détections ONVIF de la caméra, interface en danois et de
  nombreuses corrections (voir son CHANGELOG).
- Sécurité : trois correctifs (jetons d'API tenus à l'écart des sauvegardes,
  retour à une version plus ancienne refusé, connexions coupées à la
  déconnexion). Merci à boscorelly pour les signalements.

## 2026.12.02

- RustNVR 2026.12.02 : serveur MCP pour les assistants IA, clips vidéo des
  événements pour Home Assistant, time-lapses au choix, capteurs
  « Véhicule » et « Animal », suppression de plusieurs événements ou images
  d'un coup, interface en danois, masques en polygone, direct sur iPhone et
  de nombreuses corrections (voir son CHANGELOG).
- Enregistrement sur un partage réseau ajouté dans Home Assistant (NAS,
  partage Windows : Paramètres → Système → Stockage) : RustNVR n'avait pas
  le droit d'y écrire, quels que soient les droits donnés sur le NAS, car
  Home Assistant monte ces partages pour son compte principal seulement.
  L'app lance maintenant RustNVR avec ce compte, comme la plupart des apps.
  Signalé par jfc sur Discord.
- Documentation : la republication RTSP depuis l'app (champ du port caché
  dans l'onglet Réseau, adresse d'écoute `0.0.0.0:8554`, un numéro par
  port, conflit possible avec Frigate sur le 8554). Issue #37 de RustNVR.

## 2026.12.01

- RustNVR 2026.12.01 : IA sur la puce graphique Intel, sur Google Coral et
  sur carte NVIDIA (en test), statistiques, redémarrage depuis l'interface,
  moins de faux mouvements la nuit, caméras masquées de l'accueil, capteur
  « Personnes », moins de mémoire et de nombreuses corrections (voir son
  CHANGELOG).

## 2026.11.11

- Première version : RustNVR dans Home Assistant (x86-64 et ARM 64 bits),
  interface dans la barre latérale (ingress), enregistrements dans
  `/media/rustnvr`, MQTT branché sur le broker de Home Assistant au premier
  démarrage.
