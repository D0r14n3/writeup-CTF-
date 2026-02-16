# H3CM_3NCRYPT3DH34RTS - Writeup Détaillé

**Catégorie:** Cryptographie  
**Difficulté:** Easy  
**Points:** 100  
**Auteur:** 0xh4v3n

---

## 📋 Description du Challenge

> *Trois cœurs cryptés, un seul amour véritable. Retrouvez le message qui unit ces âmes chiffrées...*

**Hint:**
> *Quand le même message d'amour est envoyé à trois destinataires, les secrets se révèlent...*

**Poème d'indice:**
```
🌹 Trois clés pour trois cœurs passionnés,
💝 Un même secret bien gardé,
🔐 Le théorème chinois vous aidera,
💕 Et l'amour véritable se révélera...
```

On nous fournit un fichier JSON contenant trois "cœurs" chiffrés.

---

## 🔍 Analyse Initiale

### Examen du fichier JSON

Le fichier contient trois objets "encrypted_hearts" avec les informations suivantes :

**Heart 1:**
```json
{
  "heart_id": 1,
  "n": "753186971244196828202448219859110088078849245126559...",
  "e": "3",
  "c": "367742550670319552841474742717942279958044293019148...",
  "love_note": "Mon cœur bat pour toi chaque seconde qui passe..."
}
```

**Heart 2:**
```json
{
  "heart_id": 2,
  "n": "796608651707153566253226793581956943645839106927436...",
  "e": "3",
  "c": "367742550670319552841474742717942279958044293019148...",
  "love_note": "Dans tes yeux, j'ai trouvé mon étoile polaire..."
}
```

**Heart 3:**
```json
{
  "heart_id": 3,
  "n": "787571760016150115336297075091900484074823569224080...",
  "e": "3",
  "c": "367742550670319552841474742717942279958044293019148...",
  "love_note": "Tu es la clé qui déverrouille mon âme..."
}
```

### Observations Critiques

1. **Même ciphertext (c)** : Les trois cœurs ont exactement la même valeur de `c`
2. **Même exposant public (e = 3)** : Un exposant RSA très petit
3. **Modules différents (n)** : Trois valeurs de `n` différentes (donc trois clés publiques différentes)
4. **Indice du poème** : "Le théorème chinois" fait référence au Théorème des Restes Chinois (CRT)

### Interprétation

Cette configuration suggère que le **même message** a été chiffré trois fois avec RSA, en utilisant :
- Le même exposant `e = 3`
- Trois paires de clés différentes (donc trois modules `n` différents)
- Ce qui produit le même ciphertext `c`

C'est la configuration classique pour une **attaque de Håstad Broadcast** !

---

## 🎯 La Vulnérabilité : Håstad's Broadcast Attack

### Contexte Théorique

En RSA standard, le chiffrement d'un message `m` se fait ainsi :
```
c = m^e mod n
```

Où :
- `m` : le message en clair (plaintext)
- `e` : l'exposant public
- `n` : le module RSA (n = p × q, produit de deux nombres premiers)
- `c` : le ciphertext (texte chiffré)

### Le Problème avec un Petit Exposant

Quand le même message `m` est chiffré avec le **même petit exposant** `e` mais avec **différents modules** `n₁`, `n₂`, `n₃`, on obtient :

```
c ≡ m³ (mod n₁)
c ≡ m³ (mod n₂)
c ≡ m³ (mod n₃)
```

### Pourquoi c'est Exploitable ?

1. **Théorème des Restes Chinois (CRT)** : Ce théorème mathématique permet de combiner ces trois équations de congruence en une seule équation :
   ```
   x ≡ m³ (mod n₁ × n₂ × n₃)
   ```

2. **Condition critique** : Si le message original `m` est suffisamment petit tel que :
   ```
   m³ < n₁ × n₂ × n₃
   ```
   
   Alors la réduction modulo devient inutile, et on a :
   ```
   m³ mod (n₁ × n₂ × n₃) = m³
   ```

3. **Récupération du message** : Une fois qu'on a obtenu `m³`, il suffit de calculer la **racine cubique** pour retrouver `m` !

### Pourquoi ça marche ici ?

- Les modules `n` sont des nombres de ~308 chiffres
- Le produit `n₁ × n₂ × n₃` est astronomiquement grand (~924 chiffres)
- Le message `m` est probablement un texte court (flag), donc `m³` reste bien plus petit que `n₁ × n₂ × n₃`
- La condition `m³ < n₁ × n₂ × n₃` est donc satisfaite

---

## 🔧 Solution Technique

### Étape 1 : Extraction des Données

On extrait du JSON :
```python
# Heart 1
n1 = 753186971244196828202448219859110088078849245126559...
e = 3
c = 367742550670319552841474742717942279958044293019148...

# Heart 2
n2 = 796608651707153566253226793581956943645839106927436...
e = 3
c = 367742550670319552841474742717942279958044293019148...

# Heart 3
n3 = 787571760016150115336297075091900484074823569224080...
e = 3
c = 367742550670319552841474742717942279958044293019148...
```

### Étape 2 : Vérification des Conditions

**Vérifier que les modules sont copremiers deux à deux :**
```python
gcd(n1, n2) = 1
gcd(n1, n3) = 1
gcd(n2, n3) = 1
```
✓ Les trois modules sont bien copremiers (condition nécessaire pour le CRT)

### Étape 3 : Application du Théorème des Restes Chinois

Le CRT nous permet de résoudre le système :
```
x ≡ c (mod n₁)
x ≡ c (mod n₂)
x ≡ c (mod n₃)
```

**Algorithme du CRT :**

1. Calculer `N = n₁ × n₂ × n₃`

2. Pour chaque `i` :
   - Calculer `Nᵢ = N / nᵢ`
   - Calculer `Mᵢ = Nᵢ⁻¹ mod nᵢ` (inverse modulaire)

3. Calculer le résultat :
   ```
   x = (c × N₁ × M₁ + c × N₂ × M₂ + c × N₃ × M₃) mod N
   ```

**Résultat :** `x = m³ mod N`

Puisque `m³ < N`, on a `x = m³`

### Étape 4 : Calcul de la Racine Cubique

On utilise un algorithme de recherche binaire pour trouver `m` tel que `m³ = x` :

```python
def nth_root(x, n):
    low = 0
    high = x
    
    while low < high:
        mid = (low + high + 1) // 2
        if mid ** n <= x:
            low = mid
        else:
            high = mid - 1
    
    return low
```

**Résultat :** On obtient la valeur entière de `m`

### Étape 5 : Conversion en Texte

On convertit l'entier `m` en bytes, puis en string UTF-8 :
```python
plaintext_bytes = m.to_bytes((m.bit_length() + 7) // 8, 'big')
plaintext = plaintext_bytes.decode('utf-8')
```

---

## 🚀 Exploitation

On utilise un script Python qui implémente :
1. Le Théorème des Restes Chinois
2. Le calcul de la racine n-ième
3. La conversion entier → texte

**Exécution du script :**
```bash
python3 hastad_attack.py
```

**Sortie :**
```
======================================================================
🔐 H3CM_3NCRYPT3DH34RTS - Håstad's Broadcast Attack 🔐
======================================================================

💕 Number of encrypted hearts: 3

🔍 Attack Analysis:
   ✓ Same message encrypted 3 times
   ✓ Same small exponent e = 3
   ✓ Different moduli (pairwise coprime)
   ✓ Perfect setup for Håstad's Broadcast Attack!

🚀 Launching Håstad's Broadcast Attack...

✓ Successfully recovered m^3 using Chinese Remainder Theorem
✓ Calculated 3-th root to recover m

======================================================================
💖 DECRYPTED MESSAGE OF LOVE 💖
======================================================================

HCTF{L0v3_1s_Th3_Ultim4t3_D3crypt10n_K3y}

======================================================================
```

---

## 🚩 Flag

```
HCTF{L0v3_1s_Th3_Ultim4t3_D3crypt10n_K3y}
```

**Traduction du flag :** "L'amour est la clé de décryptage ultime" - un joli message sur le thème de la Saint-Valentin qui correspond parfaitement au contexte du challenge !

---

## 🛡️ Contre-mesures et Leçons de Sécurité

### Pourquoi cette Attaque Fonctionne ?

1. **Exposant trop petit (e = 3)** : Facilite les calculs mathématiques d'attaque
2. **Pas de padding** : Le message est chiffré directement sans randomisation
3. **Réutilisation du message** : Le même message est envoyé à plusieurs destinataires

### Comment se Protéger ?

**1. Utiliser un exposant plus grand**
- Standard recommandé : `e = 65537` (2¹⁶ + 1)
- Plus résistant aux attaques mathématiques
- Toujours un compromis acceptable entre sécurité et performance

**2. Implémenter du padding (OAEP)**
```
RSA-OAEP (Optimal Asymmetric Encryption Padding)
```
- Ajoute de l'aléatoire avant le chiffrement
- Le même message produit des ciphertexts différents à chaque chiffrement
- Standard moderne pour RSA
- Défend contre plusieurs types d'attaques

**3. Ne jamais réutiliser un message RSA brut**
- Si on doit envoyer le même message à plusieurs personnes, utiliser RSA-OAEP
- Ou mieux : utiliser RSA pour chiffrer une clé symétrique, puis chiffrer le message avec AES

**4. Utiliser des schémas modernes**
- RSA-OAEP pour le chiffrement
- RSA-PSS pour les signatures
- Ou utiliser des alternatives modernes comme les courbes elliptiques (ECC)

### Le "Broadcast" dans l'Attaque

Le terme "Broadcast" vient du fait que cette attaque exploite l'envoi du même message à plusieurs destinataires (comme dans une diffusion/broadcast). C'est exactement le scénario de ce challenge : trois cœurs reçoivent le même message d'amour !

---

## 📚 Concepts Cryptographiques Détaillés

### RSA - Rappel Complet

**Génération des clés :**
1. Choisir deux grands nombres premiers `p` et `q`
2. Calculer `n = p × q` (le module)
3. Calculer `φ(n) = (p-1)(q-1)` (indicatrice d'Euler)
4. Choisir `e` tel que `gcd(e, φ(n)) = 1` (exposant public)
5. Calculer `d` tel que `e × d ≡ 1 (mod φ(n))` (exposant privé)

**Clé publique :** `(n, e)`  
**Clé privée :** `(n, d)` ou `(p, q, d)`

**Chiffrement :**
```
c = m^e mod n
```

**Déchiffrement :**
```
m = c^d mod n
```

### Théorème des Restes Chinois (CRT)

**Énoncé :**
Soit un système de congruences :
```
x ≡ a₁ (mod n₁)
x ≡ a₂ (mod n₂)
...
x ≡ aₖ (mod nₖ)
```

Si les `nᵢ` sont **copremiers deux à deux** (gcd(nᵢ, nⱼ) = 1 pour i ≠ j), alors il existe une **solution unique** modulo `N = n₁ × n₂ × ... × nₖ`.

**Application à notre cas :**
- On a trois équations avec le même `c` (même ciphertext)
- Les trois modules `n₁`, `n₂`, `n₃` sont copremiers
- Le CRT nous donne `m³ mod (n₁ × n₂ × n₃)`

### Pourquoi e = 3 est Dangereux ?

**Avantages apparents de e = 3 :**
- Chiffrement très rapide (seulement 2 multiplications)
- Efficace pour les systèmes embarqués

**Désavantages critiques :**
- Vulnérable à l'attaque de Håstad si pas de padding
- Vulnérable à l'attaque de Coppersmith dans certains cas
- Peut permettre des attaques si le message est structuré

**Pourquoi e = 65537 est préféré :**
- Assez petit pour être efficace
- Assez grand pour résister aux attaques connues
- Forme spéciale (2¹⁶ + 1) qui permet une exponentiation efficace
- Standard de l'industrie

---

## 🎓 Analyse Mathématique Approfondie

### Pourquoi m³ < n₁ × n₂ × n₃ ?

Estimons les ordres de grandeur :

**Taille des modules :**
- Chaque `nᵢ` a environ 1024 bits (308 chiffres décimaux)
- `n₁ × n₂ × n₃` a environ 3072 bits (924 chiffres)

**Taille du message :**
- Un flag typique : `HCTF{...}` = environ 40-50 caractères
- En bytes : 40-50 bytes = 320-400 bits
- Donc `m` a environ 400 bits maximum

**Comparaison :**
- `m³` a environ 1200 bits (400 × 3)
- `n₁ × n₂ × n₃` a environ 3072 bits

**Conclusion :**
```
m³ (~1200 bits) << n₁ × n₂ × n₃ (~3072 bits)
```

La condition est largement satisfaite ! On a même une marge de sécurité confortable.

### Complexité de l'Attaque

**Complexité du CRT :** `O(k × log²(N))` où `k` = nombre de modules (3 ici)  
**Complexité de la racine n-ième :** `O(log(N) × log(n))` avec recherche binaire  
**Total :** Polynomial, donc très efficace !

L'attaque est réalisable en quelques secondes sur un ordinateur moderne.

---

## 💡 Points Clés à Retenir

1. **Ne jamais utiliser RSA textbook** (RSA sans padding) en production
2. **e = 3 est dangereux** sans précautions appropriées
3. **Le CRT est un outil puissant** en cryptanalyse
4. **La réutilisation de messages** peut être fatale en cryptographie
5. **Toujours utiliser des standards modernes** (RSA-OAEP, RSA-PSS)

---

## 🔗 Références

- **Håstad, J. (1988)** - "Solving Simultaneous Modular Equations of Low Degree"
- **Coppersmith, D. (1996)** - "Finding a Small Root of a Univariate Modular Equation"
- **PKCS #1 v2.2** - RSA Cryptography Standard
- **NIST SP 800-56B** - Recommendation for Pair-Wise Key-Establishment

---

## 🎭 Conclusion

Ce challenge "H3CM_3NCRYPT3DH34RTS" est une excellente introduction à une vulnérabilité classique de RSA. Il illustre parfaitement comment des choix cryptographiques apparemment innocents (petit exposant, pas de padding, réutilisation de messages) peuvent complètement compromettre la sécurité d'un système.

Le message final est aussi une belle leçon : **"L'amour est la clé de décryptage ultime"** - en d'autres termes, l'amour (et la compréhension) de la cryptographie est essentiel pour la sécurité informatique ! 💖🔐

---

**Challenge:** H3CM_3NCRYPT3DH34RTS  
**Author:** 0xh4v3n  
**Solved by:** S!!d  
**Date:** Valentine's Day 2026
