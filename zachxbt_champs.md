# Fiche des champs — archive @zachxbt

Compte collecté : **@zachxbt** (ZachXBT). La recherche `from:zackxbt` ne renvoie aucun post.

Heures : `created_at_paris` est l’heure de Paris, avec le décalage (`+02:00` en été, `+01:00` en hiver). `created_at_utc` est en UTC, format `YYYY-MM-DDTHH:MM:SSZ`.

Un post = une ligne JSON (fichier `.jsonl`) et une ligne du CSV.

## Champs du post

| Champ | Sens |
|---|---|
| `id` | Identifiant numérique du post |
| `type` | Voir le tableau des types |
| `conversation_id` | Identifiant du fil. S’il est différent de `id`, le post n’est pas le premier message du fil |
| `author_name` / `author_handle` | Toujours ZachXBT / zachxbt dans cette archive |
| `created_at_utc` | Date et heure UTC |
| `created_at_paris` | Date et heure de Paris, décalage inclus |
| `text` | Texte intégral. Chaîne vide si le post n’a qu’un média |
| `url` | Lien `https://x.com/zachxbt/status/…` |
| `likes`, `reposts`, `quotes`, `replies`, `bookmarks`, `views` | Compteurs au moment de la collecte, pas en direct. `null` si absent |
| `media` | Liste d’URL d’images ou de vidéos |
| `quoted_post` | Post cité, ou `null` |
| `origin` | Tweet d’origine. Pour une citation, c’est le post cité. Pour une réponse ou une suite de fil, c’est la racine du fil quand elle a été récupérée. Sinon `null` |
| `thread` | Fil partiel : `root` et `replies`. `partial: true`. Sinon `null` |

## Types

| Type | Sens |
|---|---|
| `tweet` | Premier message d’une conversation, sans citation |
| `fil` | Suite d’un fil dont la racine est aussi @zachxbt |
| `reponse` | Réponse dans le fil de quelqu’un d’autre (racine récupérée) |
| `reponse_ou_fil` | Dans un fil, mais la racine n’a pas été récupérée |
| `citation` | Le post cite un autre post |
| `repost` | Aucun dans cette archive |

## CSV (Excel)

Fichier `zachxbt.csv` : UTF-8 avec BOM, séparateur **point-virgule**, textes entre guillemets.

Le fichier `zachxbt_texte.txt` reprend les mêmes posts, un bloc par post.
