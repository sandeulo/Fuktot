<p align="center">
  <img src="assets/logo.png" width="128" alt="Logo de Fuktot">
</p>

<h1 align="center">Fuktot</h1>

<p align="center">
  Des machines virtuelles Windows 11 qui utilisent ta vraie carte graphique.<br>
  Simple, en français, sans rien configurer.
</p>

<p align="center">
  <a href="https://github.com/sandeulo/Fuktot/releases/latest"><b>Télécharger Fuktot</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/sandeulo/Fuktot/releases">Toutes les versions</a>
</p>

<p align="center">
  <img src="assets/apercu.png" width="820" alt="Fuktot : aperçu de l'interface">
</p>

---

## Ce que fait Fuktot

Fuktot crée et fait tourner des **machines virtuelles Windows 11** sur ton PC. Chaque machine reçoit une part de **ta carte graphique** (partage GPU d'Hyper-V) : les applications 3D, les logiciels créatifs et les jeux y tournent pour de vrai, pas sur un bureau lent et sans accélération.

Tu donnes une ISO de Windows 11, tu choisis la mémoire, les cœurs et la taille du disque, et Windows s'installe tout seul, puis s'allège pour laisser le maximum de ressources à tes jeux. Ensuite, un clic suffit pour démarrer la machine et ouvrir son écran.

## Fonctionnalités

**Windows allégé tout seul**
- Dès l'installation : performances élevées, priorité aux jeux, souris sans accélération.
- Télémétrie, widgets, Copilot, pubs et services inutiles coupés ; applis préinstallées inutiles retirées (le Store, Xbox et les outils de base restent).

**L'écran de la machine**
- Une fenêtre Windows normale, ou le plein écran (Ctrl+Alt+Entrée).
- L'image prend toute seule la taille exacte de la fenêtre, nette, sans bandes noires.
- Connexion automatique sur ton propre compte : la machine arrive directement sur son bureau, sans mot de passe à taper.

**Entre ton PC et la machine**
- Copier-coller dans les deux sens.
- Glisser-déposer de fichiers et de dossiers vers la machine.
- Le clavier et les outils qui tapent du texte à ta place fonctionnent comme sur ton PC.

**Plusieurs machines**
- **Tout démarrer** en un clic, une machine après l'autre pour ménager la carte graphique.
- **Cloner** une machine pour en avoir une copie complète.
- Un **raccourci clavier** par machine pour ramener son écran de n'importe où.
- Une **couleur** et un **nom** par machine, et un **raccourci sur le bureau** qui la démarre directement.
- Moins d'images par seconde pour les machines en arrière-plan : la carte graphique respire.

**Au quotidien**
- **Instantanés** pour revenir en arrière, à la main ou chaque semaine automatiquement.
- **Consommation en direct** : processeur, mémoire, place sur le disque.
- **Arrêt propre** des machines quand tu éteins le PC.
- **Mises à jour en un clic** : une fenêtre te prévient dès qu'une version sort.
- **Journal de diagnostic** en un clic, sans ton nom ni celui de ton PC. Rien n'est envoyé nulle part.

## Installation

1. Télécharge **`fuktot-setup-X.Y.Z.exe`** depuis la [dernière version](https://github.com/sandeulo/Fuktot/releases/latest).
2. Lance-le et accepte la demande administrateur.
   Si Windows affiche « Windows a protégé votre ordinateur », clique sur **Informations complémentaires**, puis **Exécuter quand même**.
3. Redémarre le PC si l'installeur le demande, puis ouvre **Fuktot** depuis le menu Démarrer.
4. Fuktot vérifie que ton PC est prêt, puis **Nouvelle machine** → choisis l'ISO de Windows 11 → **Créer la VM**.

## Configuration requise

- **Windows 11** (Pro, Famille ou Entreprise).
- La **virtualisation activée dans le BIOS** (Intel VT-x ou AMD-V).
- Une **carte graphique récente** (NVIDIA, AMD ou Intel) avec un pilote à jour.
- Environ **40 Go** de disque par machine, plus selon ce que tu y installes.

## Conseils

- **Le PC se fige au démarrage d'une machine ?** Essaie de désactiver la *planification GPU accélérée* de Windows (Paramètres → Affichage → Graphiques), puis redémarre le PC. Ce n'est pas obligatoire : si tout va bien, laisse-la activée, elle est utile pour les jeux.
- **Garde le pilote de ta carte graphique à jour** : la machine utilise le même que ton PC.
- **Un doute ?** Réglages → **Vérifier ce PC** dit ce qui manque.
- **Un souci ?** Réglages → **Créer le journal**, et joins le fichier à ta demande.

## À propos

Fuktot est basé sur [Guesthouse](https://github.com/ruxnlabs/guesthouse) de ruxnlabs : interface entièrement en français, version Windows uniquement, simplifiée et enrichie. Ce dépôt ne contient que les versions publiées (les installeurs). Les licences des composants sont livrées avec l'application (Réglages → Licences).
