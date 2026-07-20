# 📸 Système de Gestion des Présences (Face Recognition)

Application de bureau développée en Python (Tkinter & OpenCV) pour la gestion automatisée des présences par **reconnaissance faciale**.

---

## 🚀 Fonctionnalités
* **Gestion des Étudiants :** Ajout d'étudiants avec capture de photos directes et mise à jour de la base de données.
* **Reconnaissance Faciale en Direct :** Utilisation d'OpenCV et de la webcam pour identifier automatiquement les présences en temps réel.
* **Statistiques et Suivi :** Tableau de bord dynamique affichant le taux de présence, le nombre de présents et d'absents.
* **Journal des Événements (Logs) :** Historique détaillé de toutes les actions et détections de la journée.
* **Exportation des Rapports :** Génération et export des feuilles de présence au format CSV.

---

## 🛠️ Technologies Utilisées
* **Langage :** Python 3.x
* **Interface Graphique :** Tkinter / ttk
* **Vision par Ordinateur :** OpenCV, face_recognition, Pillow
* **Base de Données :** SQLite

---

## 📁 Structure du Projet
```text
gestion_absence/
├── app/
│   ├── config.py            # Configuration (chemins, paramètres)
│   ├── database.py          # Gestion de la base SQLite
│   ├── face_system.py       # Encodages et reconnaissance faciale
│   ├── attendance_manager.py # Gestion de la caméra et des présences
│   └── utils.py             # Fonctions utilitaires (export CSV)
├── gui/
│   ├── main_window.py       # Fenêtre principale
│   ├── student_manager.py   # Gestion des étudiants
│   ├── attendance_view.py   # Interface de prise de présence
│   └── styles.py            # Couleurs et thèmes visuels
├── data/                    # Données (photos, encodages, base de données)
├── reports/                 # Rapports CSV exportés
├── requirements.txt         # Dépendances du projet
└── main.py                  # Point d'entrée de l'application
⚙️ Installation et Lancement
Cloner le projet :

Bash
git clone [https://github.com/votre-nom-utilisateur/gestion_absence.git](https://github.com/votre-nom-utilisateur/gestion_absence.git)
cd gestion_absence
Créer et activer un environnement virtuel (Recommandé) :

Bash
python -m venv venv
# Sur Windows :
venv\Scripts\activate
Installer les dépendances :

Bash
pip install -r requirements.txt
Lancer l'application :

Bash
python main.py
👨‍💻 Auteur
Développé par soufiane radouan.
