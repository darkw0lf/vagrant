# vagrant

### Version optimisée pour CachyOS

Script de lancement (type `AppRun`) pour une version portable de **Vagrant** empaquetée en AppImage, destinée principalement à **Arch Linux** (et ses dérivées).

Le script se place dans le dossier de l'application, exporte les variables d'environnement nécessaires (`PATH`, `LD_LIBRARY_PATH`, `LD_PRELOAD`, `PYTHONPATH`, `PERLLIB`, `QT_PLUGIN_PATH`…) vers les bibliothèques embarquées, puis exécute la commande définie dans la ligne `Exec=` du fichier `.desktop`.

## Utilisation

```bash
chmod +x vagrant
./vagrant up
```
