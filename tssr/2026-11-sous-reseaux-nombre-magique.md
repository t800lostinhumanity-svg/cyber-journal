# Sous-réseaux IPv4 : la méthode du nombre magique — fiche de révision TSSR

- **Module :** CCP 2 infrastructure centralisée
- **Date :** 2026-11-26

## L'essentiel en 5 lignes
1. Le préfixe `/n` donne le masque : n bits à 1, le reste à 0.
2. On cherche l'octet où le masque n'est ni 255 ni 0 : c'est l'octet « intéressant ».
3. Nombre magique = 256 − valeur du masque dans cet octet : c'est la taille des blocs.
4. Les réseaux commencent à 0, puis avancent de ce nombre (0, 32, 64…). L'adresse tombe dans un bloc : début = réseau, fin = broadcast.
5. Hôtes utilisables = 2^(bits d'hôte) − 2.

## Exemple
`192.168.37.200/27` → masque `255.255.255.224` → nombre magique 256 − 224 = **32** → blocs 0, 32, … 192, 224 → 200 est dans **192–223**.
Réseau `192.168.37.192`, broadcast `192.168.37.223`, hôtes `.193` à `.222` (30 hôtes).

## Pièges et erreurs fréquentes
- Oublier le −2 (adresse réseau et broadcast) sauf en /31 et /32.
- En VLSM, placer d'abord les plus grands sous-réseaux, sinon les blocs se chevauchent.

## Je l'ai pratiqué ?
Oui : j'ai construit [Subnet Trainer](https://t800lostinhumanity-svg.github.io/subnet-trainer/) pour m'entraîner (et la promo).
