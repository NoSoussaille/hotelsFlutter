# 🏨 hotelsFlutter

Une application Flutter de démonstration pour la recherche et l'affichage d’hôtels, avec un sélecteur de dates interactif et un design moderne basé sur **Material Design**.

## 📱 Fonctionnalités
- **Recherche d’hôtels** avec champ de texte et bouton d’action.
- **Calendrier interactif** pour sélectionner des dates (via `table_calendar`).
- **Liste d’hôtels** avec :
  - Photo
  - Nom et emplacement
  - Distance du centre
  - Nombre d’avis et note en étoiles
  - Prix par nuit
- **Navigation** entre l’accueil et la page calendrier.

## 🛠️ Technologies utilisées
- **Flutter** (Framework cross-platform)
- **Dart** (Langage de programmation)
- **Google Fonts** (Personnalisation de la typographie)
- **Table Calendar** (Sélection de dates)
- **Material Design** pour les composants UI

## 📂 Structure du projet
```
lib/
 ├── main.dart           # Point d'entrée de l'application
 ├── calendar.dart       # Page calendrier
 ├── widgets/            # (Optionnel) Composants réutilisables
images/                  # Images des hôtels
pubspec.yaml             # Dépendances et configuration du projet
```

## 🚀 Installation et exécution
1. **Cloner le projet**
   ```bash
   git clone https://github.com/USERNAME/hotelsFlutter.git
   cd hotelsFlutter
   ```
2. **Installer les dépendances**
   ```bash
   flutter pub get
   ```
3. **Lancer l’application**
   ```bash
   flutter run
   ```

## 📜 Licence
Ce projet est libre d’utilisation à des fins éducatives.
