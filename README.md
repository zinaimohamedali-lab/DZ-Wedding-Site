# 🌐 Site vitrine — DZ Wedding

Page de présentation du logiciel **DZ Wedding** (gestion de salles des fêtes, traiteurs et négafate).
Site statique, bilingue français / arabe, sans dépendance externe.

## 🚀 Mise en ligne en un clic

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/zinaimohamedali-lab/DZ-Wedding-Site)

Une fois le site connecté à ce dépôt, **chaque modification poussée ici se déploie
automatiquement** — aucune manipulation supplémentaire.

## 📁 Contenu

```
index.html        Page unique (HTML + CSS + JS inclus)
netlify.toml      Configuration Netlify : cache, en-têtes, redirection /download
fonts/            Playfair Display (latin) + Amiri (arabe) — embarquées, hors-ligne
```

## 🔗 Liens de téléchargement

Le bouton de téléchargement pointe vers la Release GitHub du logiciel :

- Installateur : `https://github.com/zinaimohamedali-lab/DZ-Wedding/releases/latest/download/DZWedding-Setup-1.0.exe`
- Page de la Release : `https://github.com/zinaimohamedali-lab/DZ-Wedding/releases/latest`
- Raccourci du site : `/download` (redirige vers l'installateur)

Le chemin `/latest/` reste valide à chaque nouvelle version : **rien à modifier ici**
lors d'une mise à jour du logiciel, tant que le nom du fichier ne change pas.

## ⚙️ Réglages de build

Site statique — **aucune compilation** :

| Réglage | Valeur |
|---|---|
| Build command | *(vide)* |
| Publish directory | `.` |

## 🌍 Bilingue

La bascule FR / AR est gérée en JavaScript via les attributs `data-fr` et `data-ar`,
avec passage automatique en `dir="rtl"` et en police Amiri pour l'arabe.
Le choix est mémorisé dans le navigateur du visiteur.
