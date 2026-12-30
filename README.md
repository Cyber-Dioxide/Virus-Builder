# 🦠 Virus-Builder

![Python](https://img.shields.io/badge/python-3.x-blue.svg)
![Platform](https://img.shields.io/badge/platform-Windows-0078D6.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

> Un outil en Python conçu pour générer une charge virale destructive, spécifiquement pour les machines **Windows**. Il propose également de configurer l'exécution automatique depuis une clé USB, ce qui facilite le déploiement via un support physique.

---

## 📑 Sommaire

- [Fonctionnalités](#-fonctionnalités)
- [Prérequis](#-prérequis)
- [Installation & Utilisation](#-installation--utilisation)
- [Déploiement sur USB / carte SD](#-déploiement-sur-usb--carte-sd)
- [Structure du projet](#-structure-du-projet)
- [Licence](#-licence)
- [Contributeurs & Crédits](#-contributeurs--crédits)
- [Avertissement](#-avertissement)

---

## ✨ Fonctionnalités

- **Destruction ciblée** : génère une charge virale optimisée pour endommager les systèmes Windows.
- **Auto-run USB** : option configurable pour que le virus s'exécute automatiquement dès le branchement sur une machine Windows.
- **CLI simple** : interface en ligne de commande facile à utiliser, écrite en Python.
- **Extensible** : d'autres scripts et charges utiles seront ajoutés au fil du temps.

## 📋 Prérequis

- **Python 3.x** installé sur votre système.
- **Colorama** : utilisé pour la sortie colorée du terminal (installé via `requirements.txt`).
- Une machine **Windows** comme cible de test.

## 🚀 Installation & Utilisation

Suivez ces étapes pour cloner, installer et lancer le builder :

1. **Cloner le dépôt :**

   ```bash
   git clone https://github.com/Cyber-Dioxide/Virus-Builder/
   ```

2. **Se rendre dans le dossier du projet :**

   ```bash
   cd Virus-Builder
   ```

3. *(Optionnel)* **Lister les fichiers pour vérifier la structure :**

   ```bash
   ls
   ```

4. **Installer les dépendances :**

   ```bash
   pip install -r requirements.txt
   ```

5. **Lancer le builder :**

   ```bash
   python3 Builder.py
   ```

6. **Suivre les invites du terminal** pour générer la charge et choisir les options (dont l'auto-run USB).

## 💾 Déploiement sur USB / carte SD

Une fois le virus généré, quittez l'outil et copiez le script d'infection sur votre support amovible :

```bash
cp infection.bat /sdcard/
```

> **Note :** adaptez le chemin `/sdcard/` à votre point de montage réel, par exemple `/media/usb/`, `/mnt/usb/` ou `E:\` sous Windows.

Assurez-vous ensuite que l'option d'auto-run a bien été activée si vous voulez que le script se déclenche au branchement.

## 📂 Structure du projet

```text
Virus-Builder/
├── Builder.py          # Script principal qui génère la charge virale
├── infection.bat       # Fichier batch déployé sur la clé USB pour déclencher le virus
├── requirements.txt    # Bibliothèques Python nécessaires (ex. colorama)
├── scripts/            # Scripts additionnels (à enrichir)
└── files/              # Fichiers de ressources supplémentaires
```

- **`Builder.py`** : le script principal qui génère la charge virale.
- **`infection.bat`** : le fichier batch déployé sur la clé USB pour déclencher le virus.
- **`requirements.txt`** : liste les bibliothèques Python nécessaires (ex. `colorama`).
- **`scripts/`** : dossier contenant des scripts additionnels (destiné à être étoffé).
- **`files/`** : fichiers de ressources supplémentaires.

## 📜 Licence

Ce projet est sous licence **MIT**. Voir le fichier [LICENSE](LICENSE) pour plus de détails.

## 👥 Contributeurs & Crédits

- **Auteur :** Saad Khan ([@Cyber-Dioxide](https://github.com/Cyber-Dioxide))
- **Sujets :** `python`, `virus`, `malware`, `windows`, `usb`, `hacking-toolkit`, `termux-tools`

Les contributions sont les bienvenues : ouvrez une issue ou une pull request.

## ⚠️ Avertissement

> Cet outil est destiné à l'apprentissage et aux tests. Utilisez-le de manière responsable.
