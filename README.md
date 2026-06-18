# 🔴🟡 Puissance 4 — Serveur de Matchmaking

Un système de matchmaking en ligne pour le jeu **Puissance 4**, avec un serveur
multi-clients en Python (sockets) et une interface client en **Tkinter**.

## ✨ Fonctionnalités

- Matchmaking automatique entre joueurs
- Interface graphique Tkinter (connexion, plateau, file d'attente)
- Serveur multi-threadé gérant connexions, déconnexions et parties simultanées
- Protocole de communication maison (messages JSON préfixés par leur longueur)
- Persistance des parties et des joueurs dans une base **SQLite**
- Système de logging serveur/client pour le débogage
- Launcher graphique (`launcher.py`) pour démarrer serveur + clients en un clic

## 🏗️ Structure

```
.
├── launcher.py            # Launcher graphique (lance serveur + clients)
├── client/
│   └── client.py          # Client avec interface Tkinter
├── server/
│   ├── server.py          # Serveur principal (matchmaking + logique de jeu)
│   └── database.py        # Persistance SQLite
├── shared/                # Code partagé client/serveur
│   ├── models.py          # Modèles de données (Player, Match, GameState…)
│   ├── protocol.py        # Encodage/décodage des messages réseau
│   └── game.py            # Règles du Puissance 4
└── requirements.txt
```

## 📋 Prérequis

- **Python 3.7+** — c'est tout : le jeu n'utilise que la bibliothèque standard
  (`socket`, `json`, `tkinter`, `threading`, `sqlite3`, `logging`).
  Tkinter est inclus avec Python sous Windows/macOS ; sous Linux installez-le via
  votre gestionnaire de paquets (`sudo apt install python3-tk`).

## 🚀 Utilisation

### Option 1 — Launcher (le plus simple)

```bash
python launcher.py
```

### Option 2 — Manuellement

1. Démarrer le serveur (écoute sur `127.0.0.1:5000` par défaut) :
   ```bash
   python server/server.py
   ```
2. Démarrer un client dans un autre terminal :
   ```bash
   python client/client.py
   ```
3. Répéter l'étape 2 dans un troisième terminal pour le deuxième joueur.

## 🎮 Comment jouer

1. Saisissez un nom d'utilisateur dans chaque client puis **Se connecter**.
2. Attendez qu'un adversaire rejoigne (matchmaking automatique).
3. Cliquez sur une colonne pour y déposer un jeton.
4. Le premier à aligner **4 jetons** (horizontal, vertical ou diagonal) gagne !

## 🛠️ Développement

- `shared/models.py` — modèles de données (Player, Match, etc.)
- `shared/protocol.py` — sérialisation des messages réseau
- `shared/game.py` — règles et détection de victoire
- `server/database.py` — persistance SQLite
- `server/server.py` — connexions et logique de jeu
- `client/client.py` — interface et communication réseau

> Les logs (`*.log`) et la base (`*.db`) sont générés à l'exécution et ignorés par Git.

## 👨‍💻 Auteur

Louey Barbirou — projet de développement (Ynov).
