EDULINK — PROJET ANDROID POUR GÉNÉRER L'APK
Développeur : MKSALA TECHNOLOGIES

Le fichier app/src/main/assets/index.html contient l'application EDULINK existante.
Le projet l'ouvre dans une WebView Android, avec Internet pour Supabase.

GÉNÉRER L'APK AUTOMATIQUEMENT AVEC GITHUB (depuis un téléphone possible)
1. Extraire ce ZIP.
2. Créer ou ouvrir un compte GitHub et créer un nouveau dépôt (Repository) nommé EDULINK.
3. Envoyer TOUS les fichiers et dossiers de ce projet dans le dépôt, en gardant leur structure.
   Important : le dossier .github doit aussi être envoyé.
4. Ouvrir l'onglet Actions du dépôt.
5. Sélectionner « Construire EDULINK APK » puis « Run workflow » (si le workflow n'a pas démarré automatiquement).
6. Attendre la fin avec une coche verte.
7. Ouvrir le résultat du workflow, descendre à « Artifacts », puis télécharger « EDULINK-APK ».
8. Extraire le ZIP téléchargé : le fichier EDULINK.apk s'y trouve.
9. Envoyer EDULINK.apk par WhatsApp ou Bluetooth. Sur le téléphone destinataire, autoriser l'installation depuis cette source si Android le demande.

NOTES
- Cet APK est une version de test/debug partageable. Pour publier sur Google Play, il faudra créer une version signée de production et suivre les exigences Google Play.
- L'application nécessite Internet pour se connecter à Supabase et charger la bibliothèque Supabase JS depuis le CDN.
- Les utilisateurs se connectent à EDULINK avec leurs comptes. Les données restent hébergées dans Supabase, pas dans le fichier APK.
- Ne jamais mettre une clé Supabase service_role dans le HTML ou l'APK. Seule la clé anon/publishable peut être utilisée côté application, avec des règles RLS correctement configurées.
