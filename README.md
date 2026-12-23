# Push — Landing page

Site statique (landing + pages légales) pour Push : entraînement, nutrition, activité et social. Template visuel hérité de **Stack**.

## Contenu

| Fichier | URL après déploiement |
| --- | --- |
| `index.html` | `/` |
| `legal/privacy.html` | `/legal/privacy` |
| `legal/terms.html` | `/legal/terms` |
| `legal/support.html` | `/legal/support` |

`vercel.json` et `_redirects` mappent aussi `/privacy`, `/terms`, `/support` vers `/legal/…`.

## Avant déploiement

1. Vérifie le nom légal, l’email de contact et l’adresse dans `legal/` avant publication.
2. Quand l’app est sur les stores, remplace les badges « Bientôt » dans `index.html` par les vrais liens.
3. Déploie ce dossier en HTTPS.
4. Déploie ce dossier en HTTPS (Vercel / Cloudflare Pages / Netlify).
5. Site en prod : `https://push.nassimelh.me`  
   Dans l’app mobile : `EXPO_PUBLIC_LEGAL_ORIGIN=https://push.nassimelh.me` (sans slash final).

Voir aussi `Push - Application mobile/Bulk-App/PUBLISH.md`.
