# Plan et volumes

Logiciel pour **dessiner le plan coté d'une maison et le voir en 3D** : murs, pièces, ouvertures, étages et escaliers, couleurs et revêtements des murs et sols, meubles, plomberie et électricité.

Les cotes sont celles d'un **relevé intérieur** : elles tiennent compte de l'épaisseur réelle de chaque mur, comme quand on mesure au mètre.

> Version de test (pré-release). Des bugs sont possibles : enregistrez régulièrement votre plan.

## Télécharger

Prenez le fichier `Plan-et-volumes-…-portable.exe` de la **dernière version** dans
[Releases](https://github.com/akulafr/plan-et-volumes-releases/releases).

## Installer et lancer (Windows 10 / 11)

1. Il n'y a rien à installer : double-cliquez sur le `.exe`. Vous pouvez le ranger où vous voulez, même sur une clé USB.
2. L'exe n'est pas signé, donc Windows affiche « Windows a protégé votre ordinateur ».
   Cliquez sur **Informations complémentaires**, puis **Exécuter quand même**.
3. Le logiciel a besoin de **Microsoft Edge WebView2**, déjà présent sur un Windows 10 ou 11 à jour.
   S'il manque, installez-le depuis le [site de Microsoft](https://developer.microsoft.com/microsoft-edge/webview2/).

## Enregistrer son travail

- Le plan en cours est gardé automatiquement d'une ouverture à l'autre.
- Menu **Plan et volumes ▾ > Enregistrer** : crée un fichier `.json` à garder ou à partager.
  **Ouvrir** recharge ce fichier.
- Le fond de carte (photo aérienne, cadastre IGN, OpenStreetMap) a besoin d'Internet. Tout le reste marche hors ligne.

## Signaler un problème

Décrivez ce que vous faisiez et ce qui s'est passé, avec une capture d'écran si possible,
et joignez le fichier `.json` du plan si le problème en dépend.

## Crédits

Conception : Kevin. Développement : Kevin, avec Claude (Anthropic).
Three.js (MIT), polygon-clipping (MIT), Tauri (MIT / Apache 2.0), police Hanken Grotesk (OFL 1.1).
Fonds de carte : © les contributeurs d'OpenStreetMap (ODbL), © IGN Géoplateforme (Licence Ouverte Etalab 2.0).

© Kevin. Tous droits réservés. Le logiciel est distribué gratuitement pour essai. Le code source n'est pas public.
