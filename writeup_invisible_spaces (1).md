# Writeup - Invisible Spaces

**Challenge:** Invisible Spaces  
**Catégorie:** Stéganographie  
**Points:** 150

---

## Description

Fichier texte sur la stéganographie avec l'indice : *"Sometimes, what is invisible is more important than what is visible..."*

---

## Solution

### 1. Analyse

Examen du fichier en hexadécimal révèle des séquences répétitives :
- `e2 80 8b` = U+200B (Zero Width Space)
- `e2 80 8c` = U+200C (Zero Width Non-Joiner)

### 2. Décodage

Les caractères invisibles encodent du binaire :
- U+200B = `0`
- U+200C = `1`

### 3. Script

```python
with open('challenge__1_.txt', 'r', encoding='utf-8') as f:
    content = f.read()

binary = ""
for char in content:
    if char == '\u200b':
        binary += "0"
    elif char == '\u200c':
        binary += "1"

message = ""
for i in range(0, len(binary), 8):
    byte = binary[i:i+8]
    if len(byte) == 8:
        message += chr(int(byte, 2))

print(message)
```

---

## Flag

```
HCTF{1nv1s1bl3_sp4c3s_4r3_3v3rywh3r3}
```

**Solved by:** S!!d 
