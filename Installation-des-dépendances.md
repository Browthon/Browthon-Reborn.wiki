### Installation des dépendances

Browthon-Reborn n'embarque qu'une seule dépendance : PyQt5
Cependant, sur Windows, l'installation est assez périeuse.

## Linux / MacOS

Chez ces OS, il suffit d'avoir Python 3. Puis, d'installer les bons paquets et/ou de faire `pip install -r requirements.txt` dans le dossier de Browthon.

## Windows

Chez Windows, il faut d'abord vérifier que vous ayez Python 3 **64 bits** (rendant Browthon incompatible avec la version 32 bits de Windows).

Pour cela, il suffit de chercher Python sur le menu démarrer et vous devrez voir 64 bits affiché : 
![](http://image.noelshack.com/fichiers/2018/49/6/1544266538-python64bitq.png)

Si ce n'est pas le cas, il faut télécharger la version 64bits trouvable sur [le site officiel](http://python.org). Exemple : [Python 3.7.1](https://www.python.org/downloads/release/python-371/)

Une fois ça fait, vous pourrez faire `pip install -r requirements.txt` dans le dossier de Browthon et vous aurez la dépendance.

En fait, PyQt5 32bits n'inclut pas leur moteur web pour des raisons de compatibilité et pour installer PyQt5 64bits, il faut Python 64bits