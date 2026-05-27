# Analyse des risques - Broadcast Receivers exportes

## BootReceiver

**Composant :** com.example.vulnerableapp.BootReceiver
**Etat d'exportation :** Oui (exported=true)
**Protection :** Aucune permission requise pour l'expediteur
**Intent-filter :** android.intent.action.BOOT_COMPLETED

**Risque identifie :**
Le receiver est exporte sans restriction. Bien qu'il soit concu pour reagir au demarrage du systeme, l'absence de validation de l'action dans onReceive() permet a un attaquant d'envoyer un intent different pour tenter de declencher le comportement du receiver hors contexte. De plus, toute application avec la permission RECEIVE_BOOT_COMPLETED peut envoyer un broadcast simule.

**Impact :** Declenchement non autorise des actions de demarrage, risque de persistence malveillante si le receiver lance des services au boot.
**Reference MASVS :** MSTG-PLATFORM-3
**Recommandation :**
1. Ajouter android:permission="android.permission.RECEIVE_BOOT_COMPLETED" dans la declaration du receiver.
2. Implementer une validation stricte de l'action dans onReceive() avant tout traitement.
3. Evaluer si le receiver doit rester exporte ou peut etre restreint.
