# Analyse des risques - Services exportes

## DataSyncService

**Composant :** com.example.vulnerableapp.DataSyncService
**Etat d'exportation :** Oui (exported=true)
**Protection :** Aucune permission requise
**Intent-filter :** Aucun

**Risque identifie :**
Le service de synchronisation est demarrable par n'importe quelle application sans restriction. En l'absence de validation des intents entrants, le service ne peut pas distinguer une demande legitime d'une demande malveillante. Un attaquant peut declencher une synchronisation vers une destination non prevue si les parametres de synchronisation sont configures via l'intent.

**Impact :** Execution de synchronisation de donnees non autorisee, risque d'exfiltration si la destination est parametrable via l'intent.
**Reference MASVS :** MSTG-PLATFORM-2
**Recommandation :**
1. Definir android:exported="false" si le service est strictement interne.
2. Si l'export est necessaire, ajouter android:permission avec un niveau signature.
3. Implementer une validation stricte des intents dans onStartCommand.
