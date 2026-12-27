**Français** | [English](README.en.md)

# vaft ad blocker for twitch max quality

Bloque les pubs vidéo sur Twitch en gardant la meilleure qualité d'image possible pendant la pub.
Disponible en extension (Chrome, Edge) et en userscript (Tampermonkey).

Version modifiée du script **vaft** de [TwitchAdSolutions](https://github.com/pixeltris/TwitchAdSolutions).
Projet non officiel, sans lien avec Twitch.

## Installer (le plus simple)

**[Ouvrir la page d'installation](https://genuge.github.io/vaft-ad-blocker-for-twitch-max-quality/#fr)** : 4 étapes, environ 3 minutes, avec Tampermonkey.
Les mises à jour s'installent ensuite toutes seules.

## Installer l'extension (Chrome, Edge)

Sans Tampermonkey, mais sans mises à jour automatiques.

1. Clique sur **Code > Download ZIP**, puis extrais le ZIP dans un dossier que tu garderas.
2. Ouvre `chrome://extensions` ou `edge://extensions` et active le **mode développeur**.
3. Clique sur **Charger l'extension non empaquetée** et choisis le dossier `extension`.
4. Recharge Twitch.

N'active pas l'extension et le userscript en même temps, ni un autre bloqueur dédié à Twitch.

## Ce qui change par rapport à vaft 37.0.0

- Les flux de secours sont demandés sans compte d'abord, puis avec le compte.
- Ils sont interrogés en parallèle et restent ouverts pendant la pub.
- Les segments sont renumérotés à chaque changement de flux, pour éviter que le lecteur se bloque.
- Le 360p ne sert qu'en dernier recours.
- Les mises à jour automatiques viennent de ce dépôt.

## Limites connues

- Si Twitch met une pub dans tous les flux à la fois, l'image attend la fin de la première : environ 15 s constatées à l'ouverture d'une chaîne, 34 s en simulation en plein stream.
- Le lecteur se recharge à la fin de la pub (environ 1 s de coupure).
- Twitch peut rendre le script inefficace à tout moment.
- Firefox n'a pas été testé.

## Données

Le script utilise la session Twitch déjà ouverte dans le navigateur pour demander les flux à Twitch.
Il n'envoie rien à un autre service.

**Pour signaler un problème**, ne copie jamais le code du worker affiché par la console : il peut contenir ton jeton de connexion Twitch. Les lignes `Blocking ads (...)` suffisent.

## Crédits et licence

- [pixeltris/TwitchAdSolutions](https://github.com/pixeltris/TwitchAdSolutions) (MIT, voir `LICENSE-MIT-TwitchAdSolutions`)
- [cleanlock/VideoAdBlockForTwitch](https://github.com/cleanlock/VideoAdBlockForTwitch) (GPL-3.0)

Cette version est distribuée sous GPL-3.0, voir `LICENSE`. Modifiée en décembre 2026.
