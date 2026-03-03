# lab4

Task 1 — Préparer le workspace et vérifier l'APK
<img width="1218" height="781" alt="image" src="https://github.com/user-attachments/assets/971b005e-482a-41b2-8982-d31030ec03c9" />
<img width="859" height="124" alt="image" src="https://github.com/user-attachments/assets/db910ef2-2c23-4d64-86a4-36e358a1b039" />
<img width="1160" height="388" alt="image" src="https://github.com/user-attachments/assets/a3235091-21ac-4017-8a40-a32417817a98" />
<img width="1200" height="208" alt="image" src="https://github.com/user-attachments/assets/17e40d5d-d170-4797-bd8d-2388ab67058c" />

TASK 2 — Extraire / Obtenir l’APK
nformations sur l’APK analysé

Nom : UnCrackable-Level1.apk

Source : OWASP Android Crackmes

Type : Application pédagogique vulnérable

Taille :  66651 bytes

Localisation : C:\APK-Analysi
<img width="861" height="480" alt="image" src="https://github.com/user-attachments/assets/abe8cd51-0dea-4da4-be37-2b73422afaeb" />

Task 3 — Analyse avec JADX GUI
<img width="1438" height="296" alt="image" src="https://github.com/user-attachments/assets/922c9c4b-9a14-4abc-9acc-2bf70ff677d7" />
Package principal : owasp.mstg.uncrackable1
L'application appartient à l'espace de nom OWASP MSTG (Mobile Security Testing Guide).
<img width="1310" height="727" alt="image" src="https://github.com/user-attachments/assets/7064b5b7-4190-479b-9f2e-e8228df58f53" />
<img width="1317" height="724" alt="image" src="https://github.com/user-attachments/assets/d0ae2da5-406b-41fb-a5bd-3c286cd8e3a9" />
Explorer strings.xml
<img width="982" height="308" alt="image" src="https://github.com/user-attachments/assets/801dbdea-41fc-4535-8034-3a4f73cd6105" />

Task 4 — Recherche de chaînes sensibles 
Recherchez des URLs et endpoints :
<img width="1187" height="736" alt="image" src="https://github.com/user-attachments/assets/8cd19e33-9f98-43dd-b8bb-731a4d13cb92" />
<img width="1173" height="732" alt="image" src="https://github.com/user-attachments/assets/55808d86-4d17-4696-9bc8-14643aae7810" />

Recherchez des informations d'authentification :
<img width="1184" height="525" alt="image" src="https://github.com/user-attachments/assets/d929e872-865b-4a82-bc11-14b79f812244" />
<img width="1183" height="744" alt="image" src="https://github.com/user-attachments/assets/fd2211fc-69ea-446c-a239-ba6cae2e1188" />

Recherchez des indicateurs de mode de développement :
<img width="1185" height="374" alt="image" src="https://github.com/user-attachments/assets/ee083728-15a6-447b-8053-a35e03b9a07e" />
<img width="1182" height="438" alt="image" src="https://github.com/user-attachments/assets/a828cfaf-31d5-478e-8951-97d28af6384b" />
Aucune URL ou endpoint distant n’a été identifié.
Aucune clé API ou token d’authentification en clair n’a été trouvé.
La principale faiblesse identifiée est la présence d’une logique de validation locale codée en dur.
Cela expose l’application au reverse engineering et à la récupération du secret.

Task 5 — Convertir DEX → JAR avec dex2jar
<img width="1151" height="729" alt="image" src="https://github.com/user-attachments/assets/4321a7d3-9a9e-48e9-b665-15bf15178294" />
<img width="1091" height="391" alt="image" src="https://github.com/user-attachments/assets/a3a730df-6dfb-4ede-9dd1-f50ba634146e" />
<img width="847" height="790" alt="image" src="https://github.com/user-attachments/assets/bca34403-a9f0-49a9-989f-8321618424e4" />
<img width="1181" height="436" alt="image" src="https://github.com/user-attachments/assets/ace98531-79de-4bf9-bb48-4077f8dbc94c" />


Task 6 — Comparaison JADX vs JD-GUI
<img width="1213" height="827" alt="image" src="https://github.com/user-attachments/assets/c1ee0be0-bfc8-446c-8a00-ffabf2370648" />
<img width="875" height="496" alt="image" src="https://github.com/user-attachments/assets/86db8125-463a-4e53-a585-55708ab13795" />

3 différences faciles à écrire dans ton rapport

Tu peux copier ça :

🔹 Différence 1 — Ressources

JADX montre AndroidManifest et XML

JD-GUI montre uniquement le code Java

🔹 Différence 2 — Ouverture directe

JADX ouvre directement un APK

JD-GUI nécessite conversion en JAR

🔹 Différence 3 — Structure

JADX = vue complète Android

JD-GUI = vue Java pure

JADX est plus adapté à l’analyse de sécurité Android car il fournit une vue complète de l’APK.
JD-GUI est utile pour une analyse complémentaire du bytecode converti en JAR.
Pour un audit mobile, JADX est l’outil recommandé.

Rapport d'Analyse Statique 
A) Informations générales

Titre : Analyse statique de l'application OWASP Uncrackable Level 1
Date : 3 mars 2026
Analyste : Edroukat Hicham
APK : uncrackable1.apk
Version : 1.0
Provenance : Lab 4 - OWASP Mobile Security Testing Guide (MSTG)
Outils utilisés : JADX GUI v1.4.7, dex2jar v2.1, JD-GUI v1.6.6

B) Résumé exécutif

Cette analyse statique a révélé 3 vulnérabilités majeures dans l'application Uncrackable1. Les principales préoccupations concernent l'utilisation d'un mode de chiffrement obsolète (AES-ECB), la présence de secrets cryptographiques codés en dur et des mécanismes d'auto-protection (Anti-Root / Anti-Debug) facilement identifiables.

Le niveau de risque global est évalué comme Élevé.

Actions prioritaires recommandées :

Remplacer le mode AES-ECB par AES-GCM avec une gestion dynamique des clés.

Implémenter le Android Keystore System pour éviter le stockage de clés en clair dans le code.

Obfusquer les chaînes de caractères sensibles et renforcer les contrôles d'intégrité.

C) Constats détaillés
Constat #1 : Utilisation d'un mode de chiffrement non sécurisé (ECB)

Sévérité : Élevée

Description :
L'application initialise un objet Cipher avec le mode AES/ECB/PKCS7Padding. Le mode ECB (Electronic Codebook) est considéré comme non sécurisé car il n'utilise pas de vecteur d'initialisation (IV), ce qui rend les données chiffrées prévisibles.

Localisation :
Fichier : sg.vantagepoint.a.a
Méthode : a(byte[] bArr, byte[] bArr2)

Impact potentiel :
Un attaquant pourrait effectuer une analyse de motifs sur le texte chiffré afin de déduire des informations sensibles sans posséder la clé.

Remédiation recommandée :
Utiliser un mode de chiffrement authentifié comme AES-GCM avec un IV aléatoire unique pour chaque opération.

Constat #2 : Secrets et clés cryptographiques codés en dur

Sévérité : Élevée

Description :
La clé de déchiffrement (bArr) est passée sous forme de tableau d'octets statique. Bien que la méthode soit isolée, l'appelant fournit une clé fixe qui peut être extraite via une recherche de références dans le bytecode.

Localisation :
Classe : sg.vantagepoint.uncrackable1.MainActivity
(Logique de vérification)

Impact potentiel :
Un attaquant peut récupérer la "Secret String" originale rapidement en réutilisant la clé extraite du code.

Remédiation recommandée :
Ne jamais coder de clés en dur. Utiliser une dérivation de clé à partir d’un secret utilisateur ou le stockage sécurisé matériel (Android Keystore / TEE).

Constat #3 : Détection de Root et Debug contournable

Sévérité : Moyenne

Description :
L'application contient une liste de chemins de fichiers système (Superuser.apk, daemonsu, etc.) et des vérifications de Build.TAGS afin de bloquer l’exécution sur les appareils rootés.

Localisation :
Classe : sg.vantagepoint.a.c
Méthodes : a(), b() et c()

Impact potentiel :
Ces vérifications étant purement logicielles, elles peuvent être neutralisées par injection de code (Frida) ou modification du bytecode (Smali patching).

Remédiation recommandée :
Mettre en place une solution d’attestation côté serveur comme la Play Integrity API.

D) Annexes
Permissions demandées

Aucune permission sensible détectée dans le Manifest.

Vérification de android.permission.INTERNET : absente.

Task 8 — Nettoyage 
<img width="776" height="619" alt="image" src="https://github.com/user-attachments/assets/6221a3db-fbc0-43ae-9930-674564e7abc0" />
<img width="590" height="79" alt="image" src="https://github.com/user-attachments/assets/4295aa9d-22fa-4ffe-8c30-560cce5e949a" />









