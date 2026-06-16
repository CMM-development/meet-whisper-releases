# meet-whisper

**Souffleur de réunion en temps réel** : meet-whisper transcrit votre conversation
en direct (vous / interlocuteur) et vous propose, à la demande, une réponse
rédigée par Claude dans une fenêtre flottante — prête à dire.

> Ce dépôt héberge uniquement les **installeurs** (distribution + mises à jour).
> Le code source est privé.

---

## ⬇️ Télécharger

### Windows
**[Télécharger meet-whisper (Windows)](https://github.com/CMM-development/meet-whisper-releases/releases/latest/download/meet-whisper-Setup.exe)**
— installeur `.exe`, toujours la dernière version.

À l'installation, Windows peut afficher « éditeur inconnu » (l'app n'est pas
encore signée) → *Informations complémentaires* → *Exécuter quand même*.

### Linux (Ubuntu/Debian)
Depuis la **[dernière release](https://github.com/CMM-development/meet-whisper-releases/releases/latest)**, télécharger le `.deb` puis :

```bash
sudo apt install ./meet-whisper_*_amd64.deb
```

(installe automatiquement la dépendance PipeWire). Un `.AppImage` portable est
aussi fourni.

---

## 🚀 Premier lancement

1. Au démarrage, l'écran **Réglages (⚙)** s'ouvre : renseignez vos clés
   **Anthropic** et **Azure Speech** (+ région). Elles sont stockées localement,
   jamais envoyées ailleurs qu'aux API officielles.
2. Saisissez un **titre** + un **sujet/contexte** (ou chargez un fichier `.md`).
3. **Démarrer** → parlez / laissez la réunion tourner → la transcription défile.
4. **Ctrl + Shift + Espace** (ou *Souffler*) → la suggestion de Claude s'affiche
   dans l'overlay.
5. **Arrêter** → la session est sauvegardée (et exportée en `.md` si un fichier
   de contexte était chargé).

---

## 🔄 Mises à jour

Automatiques : à chaque lancement, l'application vérifie s'il existe une nouvelle
version ici et l'installe à la fermeture.

---

## 🔒 Confidentialité

Pendant une session, l'audio est envoyé à **Microsoft Azure** (transcription) et
le texte à **Anthropic** (suggestions). À utiliser en connaissance de cause.
