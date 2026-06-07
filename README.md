# ViewModelLiveDataDemoEnrichi

Ce projet est une application Android de démonstration illustrant l'utilisation des composants d'architecture Android, spécifiquement **ViewModel** et **LiveData**, pour gérer l'état de l'interface utilisateur de manière robuste et réactive.

## 📝 Description

L'application est un compteur simple qui permet d'incrémenter, décrémenter et réinitialiser une valeur. L'utilisation du `ViewModel` garantit que les données ne sont pas perdues lors des changements de configuration (comme la rotation de l'écran), tandis que le `LiveData` permet une mise à jour automatique de l'interface utilisateur.

## 🚀 Fonctionnalités

- **Incrémentation** : Augmente le compteur de 1.
- **Décrémentation** : Diminue le compteur de 1.
- **Réinitialisation** : Remet le compteur à 0.
- **Persistance au changement de configuration** : Le score est conservé si vous tournez votre téléphone.
- **Mise à jour réactive** : L'interface réagit instantanément aux changements de données dans le ViewModel.

## 🏗️ Architecture

Le projet suit les principes de séparation des préoccupations :

- **MainActivity** : Gère l'affichage et l'interaction utilisateur. Elle observe le `LiveData` exposé par le ViewModel.
- **CounterViewModel** : Contient la logique métier et maintient l'état du compteur dans un `MutableLiveData`.
- **Layout (XML)** : Définit l'interface avec Material Design.

## 🛠️ Technologies utilisées

- **Langage** : Java
- **Android SDK** : 35 (Target), 24 (Min)
- **Bibliothèques** :
    - `androidx.appcompat`
    - `androidx.lifecycle` (ViewModel & LiveData)
    - `com.google.android.material`

## 📦 Installation

1. Clonez ce dépôt.
2. Ouvrez le projet dans **Android Studio**.
3. Synchronisez le projet avec les fichiers Gradle.
4. Lancez l'application sur un émulateur ou un appareil physique.

---
*Projet développé dans le cadre d'une démonstration sur les ViewModels et LiveData.*