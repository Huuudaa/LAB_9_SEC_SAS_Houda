# Analyse des risques - Content Providers exportes

## UserDataProvider

**Composant :** com.example.vulnerableapp.UserDataProvider
**Etat d'exportation :** Oui (exported=true)
**Permission de lecture :** Aucune (null)
**Permission d'ecriture :** Aucune (null)
**Autorite :** com.example.vulnerableapp.provider.userdata
**Grant Uri Permissions :** false

**URI exposees (identifiees par scanner.provider.finduris) :**
- content://com.example.vulnerableapp.provider.userdata/users
- content://com.example.vulnerableapp.provider.userdata/users/1
- content://com.example.vulnerableapp.provider.userdata/contacts

**Risque identifie :**
L'ensemble des URI du provider est accessible en lecture et en ecriture sans aucune permission requise. Toute application installee sur l'appareil peut effectuer des operations CRUD sur la base de donnees de l'application. Ce defaut constitue la vulnerabilite la plus critique identifiee lors de l'audit.

**Impact :**
- Lecture de toutes les donnees utilisateur stockees (noms, contacts, donnees de profil)
- Modification ou suppression des donnees utilisateur
- Injection de donnees malveillantes dans la base de l'application

**Reference MASVS :** MSTG-STORAGE-2
**Recommandation :**
1. Priorite absolue : definir android:readPermission et android:writePermission avec une permission de niveau signature.
2. Si le provider est strictement interne, definir android:exported="false".
3. Implementer une validation des entrees dans chaque methode du provider (query, insert, update, delete).
4. Ajouter une verification de permission par code en complement de la declaration dans le manifeste.
