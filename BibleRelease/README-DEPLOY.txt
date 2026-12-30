Etapes pour publier
1- Changez le numéro dans AssemblyInfo.cs, compilez, puis créez BibleSetup.exe.
2- Préparez votre BibleSetup.zip comme d'habitude, avec les trois fichiers.
3- Calculer l'empreinte SHA256 du fichier ZIP, en exécutent cette commande powerShell :
	 Get-FileHash "C:\MonDossier\MonApplication.zip" -Algorithm SHA256   
4- Créez la release v3.0.0 (le numéro de la version) dans BibleRelease et joignez-y le .zip
5- Mettez à jour le fichier InfoUpdate.json à la racine du dépôt.