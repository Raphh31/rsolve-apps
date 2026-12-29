<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/rsolve-logo-fond-sombre.png">
    <img src="images/rsolve-logo.png" alt="Rsolve" width="260">
  </picture>
</p>

<h1 align="center">Les applis Rsolve pour Windows</h1>

<p align="center">Un seul fichier par appli. Rien à installer, tu le télécharges et tu le lances.</p>

| Appli | Pour quoi faire | Télécharger |
|---|---|---|
| **Rsolve Toolkit** | Diagnostiquer, réparer et sauvegarder un PC | <!-- toolkit:debut -->[Télécharger 1.0.26](https://github.com/Raphh31/rsolve-apps/releases/download/toolkit-v1.0.26/RsolveToolkit.exe)<!-- toolkit:fin --> |
| **Rsolve Convert** | Convertir, compresser et nettoyer ses fichiers sans les envoyer sur un site | <!-- convert:debut -->[Télécharger 1.1.29](https://github.com/Raphh31/rsolve-apps/releases/download/convert-v1.1.29/RsolveConvert.exe)<!-- convert:fin --> |

Les versions précédentes sont dans les [releases](https://github.com/Raphh31/rsolve-apps/releases).

## Rsolve Toolkit

- **Diagnostiquer** : bilan du PC en un clic, santé des disques, températures, écrans bleus expliqués, réseau.
- **Réparer** : fichiers de Windows, Windows Update, pilotes, son ou Wi-Fi disparu, imprimante bloquée, nettoyage.
- **Sauver et installer** : sauvegarde des données contrôlée fichier par fichier, clonage de disque, partitions, clé de secours pour un PC qui ne démarre plus.

Windows 10 et 11. Les droits administrateur sont demandés au lancement : sans eux, impossible de lire la santé des disques ou de réparer Windows.

<p>
  <img src="images/toolkit-bilan.png" width="49%" alt="Rsolve Toolkit : le bilan du PC">
  <img src="images/toolkit-reparations.png" width="49%" alt="Rsolve Toolkit : les réparations">
</p>

## Rsolve Convert

- **Convertir** : photos (HEIC d'iPhone, WebP, RAW…), PDF, vidéos, son, tableaux, archives.
- **Compresser** jusqu'à une taille choisie, pour qu'une pièce jointe passe dans un mail par exemple.
- **Protéger** : retirer la position GPS et les autres informations cachées, mettre un filigrane sur un justificatif, caviarder un document.

Windows 10 et 11, en 64 bits. Pas besoin des droits administrateur.

<p>
  <img src="images/convert-convertir.png" width="49%" alt="Rsolve Convert : convertir des fichiers">
  <img src="images/convert-dossier-surveille.png" width="49%" alt="Rsolve Convert : le dossier surveillé">
</p>

## Bon à savoir

- **Windows affiche « Windows a protégé votre ordinateur » ?** Les applis ne sont pas signées, c'est normal. Vérifie que tu l'as bien téléchargée ici, puis choisis *Informations complémentaires* et *Exécuter quand même*.
- **Vérifier un fichier** : chaque version est publiée avec son empreinte SHA-256. Dans PowerShell, `Get-FileHash .\RsolveToolkit.exe` doit donner la même valeur que le fichier `.sha256` (majuscules ou minuscules, peu importe).
- **Mises à jour** : l'appli prévient quand une nouvelle version sort, et contrôle l'empreinte avant de l'installer.
- **Un problème, une idée ?** Écris-le dans les [issues](https://github.com/Raphh31/rsolve-apps/issues). La page est publique : pas de nom, de numéro de série ni de mot de passe.

Applis fournies telles quelles, sans garantie. Sauvegarde tes données avant de toucher à un disque.
Le code n'est pas publié et tous les droits sont réservés. Les composants d'autres auteurs gardent leur propre licence, livrée avec chaque appli dans le dossier `licences`.
