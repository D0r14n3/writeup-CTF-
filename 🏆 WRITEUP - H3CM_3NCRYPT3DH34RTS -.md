🏆 WRITEUP - H3CM_3NCRYPT3DH34RTS - OSINT Challenge
📋 Table des matières

Introduction
Analyse initiale
Étape 1: Analyse des fichiers
Étape 2: Découverte du profil Reddit
Étape 3: Décodage du message Reddit
Étape 4: Analyse du code source HTML
Étape 5: Recherche sur Quora
Étape 6: Décodage final
Conclusion


Introduction
Challenge: H3CM_3NCRYPT3DH34RTS - Valentine's Hacker Challenge 2026
Niveau: HARD
Catégorie: OSINT
Flag Format: HCTF{...}
Description: Un développeur a laissé des traces numériques avant de disparaître. Son dernier commit contenait un message d'amour crypté, des métadonnées cachées, et des indices dispersés à travers le web.

Analyse initiale
Fichiers fournis
L'archive téléchargée contient :

love__1_.pdf - Un PDF contenant une image
love__6_.jpeg - Une image "Love Shack" en néon
here.txt - Un fichier avec le premier faux flag

Premier faux flag
Waoooh you can try me : HCTF{R3ally_l0v3ly!}
I'm so sorry guys but you should Tryh4rd3r. !!!! 
Bye bye!!!
Indice clé: "Tryh4rd3r" - Il faut chercher plus profondément !

Étape 1: Analyse des fichiers
Analyse des métadonnées
PDF Analysis
Le PDF contient simplement l'image "Love Shack" avec le username dans le contenu décompressé :
u/WeatherDecent5630
Image Analysis - Métadonnées XMP
bashexiftool love__6_.jpeg
Métadonnées XMP trouvées :
xml<dc:description>
  Une plateforme numérique permet aux individus de partager du contenu, 
  d'échanger des informations et de laisser des traces publiques autour 
  de centres d'intérêt communs. Ces interactions, souvent anodines en 
  apparence, peuvent constituer le point de départ d'une investigation 
  plus large.
</dc:description>
```

**Indice:** "Plateforme numérique" + "traces publiques" → **Reddit**

---

## Étape 2: Découverte du profil Reddit

### Recherche du profil
Username trouvé dans les fichiers : **u/WeatherDecent5630**

### Contenu du post Reddit
```
I archived everything before deleting this.
I archived everything before deleting my account.
Some memories shouldn't disappear.

61 48 52 30 63 48 4d 36 4c 79 38 77 65 47 67 30 64 6a 4e 75 4c 6d 64 70 
64 47 68 31 59 69 35 70 62 79 39 6f 4e 47 4e 72 64 6a 52 32 4d 32 35 30 
4d 57 34 76
```

### Message cryptique du post
Le post Reddit contenait aussi :
```
I never said it out loud, but everything was hidden in plain sight
People think love dies loudly.
It doesn't.
It disappears quietly.
In places where nobody checks.
In details nobody reads.
I left everything there.
Not for her.
For whoever is patient enough to look.
Indices clés:

"hidden in plain sight" - caché à la vue de tous
"In details nobody reads" - dans les détails = métadonnées
"I archived everything" - référence à Wayback Machine / Archives


Étape 3: Décodage du message Reddit
Décodage Hexadécimal → Base64
pythonhex_string = "61 48 52 30 63 48 4d 36 4c 79 38 77 65 47 67 30 64 6a 4e 75..."

# Étape 1: Hex → ASCII
decoded_hex = bytes.fromhex(hex_string.replace(" ", "")).decode('utf-8')
# Résultat: aHR0cHM6Ly8weGg0djNuLmdpdGh1Yi5pby9oNGNrdjR2M250MW4v

# Étape 2: Base64 → URL
import base64
final_url = base64.b64decode(decoded_hex).decode('utf-8')
# Résultat: https://0xh4v3n.github.io/h4ckv4v3nt1n/
```

**Résultat:** URL du site web GitHub Pages

---

## Étape 4: Analyse du code source HTML

### Inspection de la page
En visitant `https://0xh4v3n.github.io/h4ckv4v3nt1n/`, on trouve le site du challenge.

### Deuxième faux flag
Visible sur la page :
```
mAYBE: HCTF{f4k3_fl4g_l00k_d33p3r}
Indice: "look deeper" - encore un faux flag !
Métadonnées HTML cachées
En inspectant le code source, on trouve dans la balise <meta> :
html<meta name="hint" content="51 6d 6c 6c 62 6e 5a 6c 62 6e 56 6c 49 47 46 79 63 6d 6c 32...">
Décodage du hint
pythonhex_hint = "51 6d 6c 6c 62 6e 5a 6c 62 6e 56 6c 49 47 46 79 63 6d 6c 32..."

# Étape 1: Hex → Base64
decoded_hex = bytes.fromhex(hex_hint.replace(" ", "")).decode('utf-8')

# Étape 2: Base64 → Texte français
message = base64.b64decode(decoded_hex).decode('latin-1')
```

**Message décodé:**
```
Bienvenue arrivee ici vous devrez maintenant rechercher un site web 
de partage de connaissances et une plateforme de questions-réponses 
en ligne correspondant a l'un des profil github que vous avez 
parcouru jusque la
```

**Indice:** Chercher sur une plateforme de Q&A (Questions-Réponses) comme **Stack Overflow** ou **Quora**

---

## Étape 5: Recherche sur Quora

### Profil GitHub
Nom d'utilisateur : **0xh4v3n** (trouvé dans l'URL GitHub Pages)

### Recherche sur Quora
En cherchant le profil **0xh4v3n** sur Quora, on trouve un message avec un nouveau code hexadécimal :
```
55 47 56 79 5a 48 55 67 5a 47 46 75 63 79 42 6b 5a 58 4d 67 62 32 50 44 
71 57 46 75 63 79 42 6b 5a 53 42 6b 62 32 35 75 77 36 6c 6c 63 79 77 67 
5a 57 35 30 63 6d 55 67 5a 47 56 7a 49 47 78 68 62 6d 64 68 5a 32 56 7a 
...
43 6e 31 75 4d 57 63 78 63 6a 42 66 5a 44 4e 34 4d 57 31 66 63 7a 4e 6e 
4e 48 56 6e 62 6a 52 73 58 32 51 7a 65 44 46 74 65 30 5a 55 51 30 67 3d

Étape 6: Décodage final
Triple décodage
pythonimport base64

hex_data = "55 47 56 79 5a 48 55 67 5a 47 46 75 63 79 42 6b 5a 58 4d..."

# Étape 1: Hex → Base64
step1 = bytes.fromhex(hex_data.replace(" ", "")).decode('utf-8')
# Résultat: UGVyZHUgZGFucyBkZXMgb2PDqWFucyBkZSBkb25uw6llcywg...

# Étape 2: Base64 → Texte + Flag inversé
step2 = base64.b64decode(step1).decode('utf-8')
```

**Résultat:**
```
Perdu dans des océans de données, entre des langages qui se croisent 
et des signes qui s'imbriquent, j'ai suivi le fil invisible des idées 
jusqu'à ce point précis où tout converge, ici même, dans ce mélange 
improbable qui raconte mon voyage.
}n1g1r0_d3x1m_s3g4ugn4l_d3x1m{FTCH
Inversion du flag
Le flag est à l'envers !
pythonreversed_flag = "}n1g1r0_d3x1m_s3g4ugn4l_d3x1m{FTCH"
real_flag = reversed_flag[::-1]

print(real_flag)
# HCTF{m1x3d_l4ngu4g3s_m1x3d_0r1g1n}
```

---

## Conclusion

### 🏆 FLAG FINAL
```
HCTF{m1x3d_l4ngu4g3s_m1x3d_0r1g1n}
Chaîne d'investigation complète

Archive → Fichiers (PDF + Image + here.txt)
Métadonnées PDF → Username Reddit (u/WeatherDecent5630)
Métadonnées XMP → Indice vers plateforme sociale
Post Reddit → Hex → Base64 → URL GitHub Pages
Code source HTML → Meta tag → Hex → Base64 → Indice Quora
Profil Quora (0xh4v3n) → Hex → Base64 → Texte français + Flag inversé
Inversion → FLAG FINAL

Techniques OSINT utilisées

✅ Analyse de métadonnées (EXIF/XMP)
✅ Username tracking (Reddit, GitHub, Quora)
✅ Décodage multi-couches (Hex → Base64)
✅ Code source inspection
✅ Recherche sur plateformes sociales
✅ Pattern recognition (flag inversé)

Encodages rencontrés

Hexadécimal (multiple fois)
Base64 (multiple fois)
Leet speak (dans le nom du challenge)
Texte inversé (flag final)

Message du flag
Le flag "m1x3d_l4ngu4g3s_m1x3d_0r1g1n" (mixed languages, mixed origin) fait référence au message poétique en français qui parle des "océans de données" et des "langages qui se croisent" - une métaphore parfaite pour ce challenge OSINT multi-plateformes !

Temps estimé: 2-4 heures
Difficulté: HARD ⚡
Points clés: Patience, méthodologie OSINT, décodage multi-couches
💔 Hack with love, exploit with passion 💔


**Solved by:** S!!d 