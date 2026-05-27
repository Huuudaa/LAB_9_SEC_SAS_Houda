# Analyse des risques - Activites exportees

## LoginActivity

**Composant :** com.example.vulnerableapp.LoginActivity
**Etat d'exportation :** Oui (exported=true)
**Protection :** Aucune permission requise
**Intent-filter :** MAIN / LAUNCHER (requis pour le point d'entree)

**Risque identifie :**
L'activite de connexion est accessible sans restriction depuis n'importe quelle application tierce. Une application malveillante peut lancer directement cette activite et, si elle comporte une logique de contournement (mode debug, backdoor), l'attaquant peut acceder a l'application sans credentials valides.

**Impact :** Contournement potentiel de l'authentification, acces non autorise a l'interface.
**Reference MASVS :** MSTG-PLATFORM-1
**Recommandation :** Conserver exported=true uniquement pour le point d'entree principal. Supprimer tout vecteur de contournement dans la logique de LoginActivity.

---

## UserProfileActivity

**Composant :** com.example.vulnerableapp.UserProfileActivity
**Etat d'exportation :** Oui (exported=true)
**Protection :** Permission ACCESS_PROFILE (niveau normal - insuffisant)
**Intent-filter :** Aucun

**Risque identifie :**
La permission ACCESS_PROFILE n'est pas declaree avec android:protectionLevel. Elle est donc de niveau normal par defaut. N'importe quelle application peut declarer uses-permission pour cette permission et l'obtenir automatiquement sans approbation de l'utilisateur.

**Impact :** Acces aux donnees de profil utilisateur par des applications non autorisees.
**Reference MASVS :** MSTG-AUTH-1
**Recommandation :** Declarer ACCESS_PROFILE avec android:protectionLevel="signature".

---

## DashboardActivity

**Composant :** com.example.vulnerableapp.DashboardActivity
**Etat d'exportation :** Oui (exported=true)
**Protection :** Aucune permission requise
**Intent-filter :** Aucun

**Risque identifie :**
Le tableau de bord est accessible directement depuis l'exterieur sans que l'utilisateur soit authentifie. Un attaquant peut lancer DashboardActivity directement, contournant la verification de session dans LoginActivity.

**Impact :** Contournement de l'authentification, acces aux fonctionnalites reservees aux utilisateurs connectes.
**Reference MASVS :** MSTG-PLATFORM-1
**Recommandation :** Definir android:exported="false" pour DashboardActivity.
