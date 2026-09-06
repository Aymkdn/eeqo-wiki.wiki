Afin d'utiliser le **lien de renouvellement d'un enregistrement**, il est nécessaire d'ouvrir ce lien depuis un système où **l'application est installée** (à partir de la v3).

Pour [Android](https://play.google.com/store/apps/details?id=info.kodono.eeqo) et [iOS](https://eeqo.kodono.info/wiki.php?page=iOS), cela devrait directement ouvrir l'application avec les champs pré-remplis.

Si vous utilisez [l'application Windows](https://eeqo.kodono.info/windows/eeqo.exe), cela demande un peu plus de bidouilles : 
  1. Télécharger le fichier [eeqo.reg](https://eeqo.kodono.info/windows/eeqo.reg), ou bien créer manuellement ce fichier `eeqo.reg` sur son ordinateur avec le contenu suivant&nbsp;:  
     ```reg
     Windows Registry Editor Version 5.00
     
     [HKEY_CLASSES_ROOT\eeqo]
     @="URL:eeqo Protocol"
     "URL Protocol"=""
     
     [HKEY_CLASSES_ROOT\eeqo\shell]
     
     [HKEY_CLASSES_ROOT\eeqo\shell\open]
     
     [HKEY_CLASSES_ROOT\eeqo\shell\open\command]
     @="\"C:\\Chemin\\Vers\\Ton\\Application\\eeqo.exe\" \"%1\""
     ```
  2. Modifier la dernière ligne du fichier en remplaçant `C:\\Chemin\\Vers\\Ton\\Application\\eeqo.exe` par le chemin d'accès jusqu'au fichier voulu (conserver les doubles `\`)   
  3. Une fois fait, double-cliquer sur ce fichier `eeqo.reg` : Windows demande si on veut appliquer les modifications.  
  4. Dorénavant, depuis l'email reçu, il faudra utiliser le lien indiqué en bas de celui-ci pour ouvrir l'application `eeqo.exe`.  