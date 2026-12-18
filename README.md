# Tontine Digitale

Application de gestion de tontine en Java (Swing), réalisée avec NetBeans dans le cadre du cours de Java.

## Description
L'application permet de gérer une tontine entre plusieurs membres : on enregistre les membres et leurs cotisations, puis un tirage au sort désigne le bénéficiaire de la cagnotte. Chaque membre ne peut être tiré qu'une seule fois par tour.

## Fonctionnalités
- Ajout d'un membre avec sa cotisation (contrôle des saisies)
- Tableau de la liste des membres (nom, cotisation, a reçu)
- Calcul automatique de la cagnotte
- Tirage au sort parmi les membres qui n'ont pas encore reçu
- Nouveau tour, disponible seulement quand tout le monde a reçu
- Messages en rouge (erreur) et en vert (réussite)

## Technologies
- Java
- Swing (JFrame, JTable, JButton, JLabel, JTextField)
- NetBeans IDE

## Lancer le projet
1. Télécharger le dépôt.
2. Ouvrir le dossier dans NetBeans (File, puis Open Project).
3. Faire un clic droit sur `ton.java`, puis Run File.

