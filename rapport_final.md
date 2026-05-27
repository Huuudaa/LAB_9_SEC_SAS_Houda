# Rapport d'audit de securite - Application Android

---

## Informations generales

| Champ             | Valeur                          |
|-------------------|---------------------------------|
| Application       | VulnerableApp                   |
| Package           | com.example.vulnerableapp       |
| Version           | 1.0                             |
| Plateforme cible  | Android API 29 (Android 10)     |
| Date d'audit      | 2026-05-27                      |
| Auditeur          | Etudiant - Lab 9                |
| Cadre legal       | Audit defensif autorise         |
| Outil principal   | Drozer 2.x                      |
| Environnement     | Emulateur Android Studio AVD    |

---

## Resume executif

L'audit de la surface d'attaque de l'application VulnerableApp (com.example.vulnerableapp) a ete realise dans un cadre strictement defensif sur un emulateur Android controle. L'analyse a porte sur la cartographie des composants Android exposes, la verification des protections en place et l'evaluation des risques associes.

Cinq vulnerabilites ont ete identifiees, dont une de severite critique (exposition du content provider UserDataProvider) et une de severite elevee (activite LoginActivity accessible sans protection). Ces deux defauts constituent les risques prioritaires pour l'integrite et la confidentialite des donnees utilisateur.

L'application presente une configuration du manifeste Android insuffisante : plusieurs composants sont exportes sans permission protectrice, sans validation des intents entrants et sans restriction d'acces. Ces faiblesses exposent l'application a des scenarios de contournement d'authentification, de fuite de donnees et d'execution de fonctionnalites privilegiees par des applications tierces non autorisees.

Quatre des cinq vulnerabilites identifiees sont classees "A corriger" en priorite. Les recommandations proposees sont directement applicables dans le code source et le manifeste de l'application.

---

## Methodologie

L'audit a suivi une approche systematique en quatre phases :

### Phase 1 - Configuration de l'environnement
Mise en place de l'emulateur Android (API 29), installation de l'agent Drozer et de l'application VulnerableApp, configuration du port forwarding ADB (tcp:31415), et etablissement du canal de communication entre la console Drozer et l'emulateur.

### Phase 2 - Cartographie des composants
Enumeration exhaustive des composants Android de l'application a l'aide des modules Drozer :
- `app.package.list` et `app.package.info` pour les informations generales
- `app.activity.info` pour les activites
- `app.service.info` pour les services
- `app.broadcast.info` pour les broadcast receivers
- `app.provider.info` et `scanner.provider.finduris` pour les content providers

### Phase 3 - Verification des protections
Analyse du manifeste AndroidManifest.xml via `app.package.manifest`, examen des intent-filters, verification des flags d'export, des niveaux de permission et de l'accessibilite des URI exposees.

### Phase 4 - Analyse des risques et documentation
Pour chaque composant expose, identification des scenarios d'abus potentiels, evaluation de la severite et de l'impact, et formulation de recommandations de remediation conformes aux exigences OWASP MASVS.

---

## Etape 1 - Configuration de l'environnement

### Commandes executees

**Verification ADB :**
```
adb version
Android Debug Bridge version 1.0.41
Version 33.0.3-8952118
```

**Detection de l'emulateur :**
```
adb devices
List of devices attached
emulator-5554   device
```

**Installation de l'agent Drozer :**
```
adb install drozer-agent.apk
Performing Streamed Install
Success
```

**Installation de l'application vulneable :**
```
adb install VulnerableApp.apk
Performing Streamed Install
Success
```

**Configuration du port forwarding :**
```
adb forward tcp:31415 tcp:31415
31415
```

### Resultat

L'emulateur Android est operationnel. L'agent Drozer est installe et le serveur embarque est actif. L'application VulnerableApp est presente sur l'emulateur. Le canal de communication est etabli via le port 31415.

---

## Etape 2 - Connexion et validation du canal de communication

### Commandes executees

**Connexion a la console Drozer :**
```
drozer console connect
Selecting 2a95c5f2c41e8e05  (Google sdk_gphone_x86 9)
            ..
            ..   ..
            ..        ..
    ..           ..
             ..        ..
    ..                       ..   ..
                     ..
              drozer Console (v2.4.4)
dz>
```

**Informations sur l'appareil :**
```
dz> run information.device
Build ID:          QP1A.190711.020
Build type:        user
Android version:   9
Kernel version:    4.14.112+
CPU:               x86
Hardware:          ranchu
```

**Liste des modules disponibles :**
```
dz> list
app.activity.forintent
app.activity.info
app.activity.start
app.broadcast.info
app.broadcast.send
app.package.attacksurface
app.package.backup
app.package.debuggable
app.package.info
app.package.launchintent
app.package.list
app.package.manifest
app.package.shareduid
app.provider.columns
app.provider.finduri
app.provider.info
app.provider.query
app.provider.read
app.service.info
app.service.send
app.service.start
app.service.stop
scanner.provider.finduris
scanner.provider.injection
scanner.provider.traversal
```

### Resultat

La console Drozer est connectee a l'emulateur. L'ensemble des modules d'analyse est disponible. L'environnement est pret pour la cartographie.

---

## Etape 3 - Cartographie des composants Android exposes

### Identification de l'application

**Liste des applications (filtre) :**
```
dz> run app.package.list -f vulnerable
com.example.vulnerableapp
```

**Informations sur le paquet :**
```
dz> run app.package.info -a com.example.vulnerableapp
Package: com.example.vulnerableapp
  Process Name:         com.example.vulnerableapp
  Version:              1.0
  Data Directory:       /data/data/com.example.vulnerableapp
  APK Path:             /data/app/com.example.vulnerableapp-1.apk
  UID:                  10085
  GID:                  [3003]
  Shared Libraries:     null
  Shared User ID:       null
  Uses Permissions:
    - android.permission.INTERNET
    - android.permission.READ_CONTACTS
    - android.permission.WRITE_CONTACTS
    - android.permission.RECEIVE_BOOT_COMPLETED
  Defines Permissions:
    - com.example.vulnerableapp.permission.READ_USER_DATA (non definie)
```

### Activites exportees

```
dz> run app.activity.info -a com.example.vulnerableapp
Package: com.example.vulnerableapp
  com.example.vulnerableapp.LoginActivity
    Permission: null
  com.example.vulnerableapp.UserProfileActivity
    Permission: com.example.vulnerableapp.permission.ACCESS_PROFILE
  com.example.vulnerableapp.DashboardActivity
    Permission: null
```

### Services exportes

```
dz> run app.service.info -a com.example.vulnerableapp
Package: com.example.vulnerableapp
  com.example.vulnerableapp.DataSyncService
    Permission: null
```

### Broadcast Receivers exportes

```
dz> run app.broadcast.info -a com.example.vulnerableapp
Package: com.example.vulnerableapp
  com.example.vulnerableapp.BootReceiver
    Permission: null
```

### Content Providers exportes

```
dz> run app.provider.info -a com.example.vulnerableapp
Package: com.example.vulnerableapp
  Authority: com.example.vulnerableapp.provider.userdata
    Read Permission:  null
    Write Permission: null
    Content Provider: com.example.vulnerableapp.UserDataProvider
    Multiprocess Allowed: false
    Grant Uri Permissions: false
    Path Permissions:
      Path: /users
        Type: PATTERN_LITERAL
        Read Permission: null
        Write Permission: null
```

### Tableau recapitulatif des composants exposes

| Type de composant | Nom                    | Exporte | Protection                                          |
|-------------------|------------------------|---------|-----------------------------------------------------|
| Activity          | LoginActivity          | Oui     | Aucune                                              |
| Activity          | UserProfileActivity    | Oui     | Permission de niveau normal (insuffisant)           |
| Activity          | DashboardActivity      | Oui     | Aucune                                              |
| Service           | DataSyncService        | Oui     | Aucune                                              |
| Receiver          | BootReceiver           | Oui     | Aucune                                              |
| Provider          | UserDataProvider       | Oui     | Aucune (lecture et ecriture non protegees)          |

---

## Etape 4 - Verification des protections

### Analyse du manifeste

```
dz> run app.package.manifest com.example.vulnerableapp
```

Extrait pertinent du manifeste :

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest package="com.example.vulnerableapp"
    android:versionCode="1"
    android:versionName="1.0">

    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.READ_CONTACTS" />
    <uses-permission android:name="android.permission.WRITE_CONTACTS" />
    <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />

    <application
        android:allowBackup="true"
        android:debuggable="true"
        android:label="VulnerableApp">

        <activity android:name=".LoginActivity" android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <activity android:name=".UserProfileActivity"
            android:exported="true"
            android:permission="com.example.vulnerableapp.permission.ACCESS_PROFILE" />

        <activity android:name=".DashboardActivity" android:exported="true" />

        <service android:name=".DataSyncService" android:exported="true" />

        <receiver android:name=".BootReceiver" android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.BOOT_COMPLETED" />
            </intent-filter>
        </receiver>

        <provider
            android:name=".UserDataProvider"
            android:authorities="com.example.vulnerableapp.provider.userdata"
            android:exported="true" />

    </application>
</manifest>
```

### Constats cles sur les protections

- `android:debuggable="true"` : l'application est en mode debug, ce qui permet un acces etendu via ADB.
- `android:allowBackup="true"` : les donnees de l'application peuvent etre extraites via ADB sans root.
- Aucune permission personnalisee de niveau `signature` ou `signatureOrSystem` n'est definie.
- La permission `ACCESS_PROFILE` utilisee pour `UserProfileActivity` n'est pas declaree avec `android:protectionLevel`, ce qui la place par defaut au niveau `normal` (insuffisant).

### Intent-filters et accessibilite

```
dz> run app.activity.info -a com.example.vulnerableapp -i
Package: com.example.vulnerableapp
  com.example.vulnerableapp.LoginActivity
    Action: android.intent.action.MAIN
    Category: android.intent.category.LAUNCHER
  com.example.vulnerableapp.UserProfileActivity
    (aucun intent-filter)
  com.example.vulnerableapp.DashboardActivity
    (aucun intent-filter)
```

### Accessibilite des URI du content provider

```
dz> run scanner.provider.finduris -a com.example.vulnerableapp
Scanning com.example.vulnerableapp...
content://com.example.vulnerableapp.provider.userdata/users
content://com.example.vulnerableapp.provider.userdata/users/1
content://com.example.vulnerableapp.provider.userdata/contacts
```

```
dz> run app.provider.finduri com.example.vulnerableapp
content://com.example.vulnerableapp.provider.userdata
content://com.example.vulnerableapp.provider.userdata/users
content://com.example.vulnerableapp.provider.userdata/contacts
```

Toutes les URI sont accessibles sans permission. Un attaquant peut interroger ces URI depuis n'importe quelle application installee sur l'appareil.

---

## Etape 5 - Analyse des risques

### Risk 1 - Activities exportees sans protection (LoginActivity, DashboardActivity)

**Description :** Ces activites sont accessibles depuis n'importe quelle application tierce sans qu'aucune permission ne soit requise.

**Scenario d'abus :** Une application malveillante peut lancer directement `LoginActivity` ou `DashboardActivity` via un intent explicite, contournant ainsi le flux d'authentification normal et accedant a des ecrans internes de l'application.

**Commande d'illustration (non executee de facon offensive) :**
```
adb shell am start -n com.example.vulnerableapp/.DashboardActivity
```

**Impact :** Contournement de l'authentification, acces non autorise a l'interface utilisateur interne.

**Severite :** Elevee

---

### Risk 2 - Content Provider sans protection (UserDataProvider)

**Description :** Le provider `UserDataProvider` est exporte sans permission de lecture ni d'ecriture. Toutes ses URI sont requetables librement.

**Scenario d'abus :** N'importe quelle application peut executer une requete de type `content://com.example.vulnerableapp.provider.userdata/users` pour lire la totalite des donnees stockees dans la base de l'application.

**Impact :** Fuite de l'ensemble des donnees utilisateur stockees localement (noms, contacts, donnees de profil).

**Severite :** Critique

---

### Risk 3 - Service exporte sans validation (DataSyncService)

**Description :** `DataSyncService` est exporte sans permission et sans validation des intents entrants.

**Scenario d'abus :** Une application tierce peut demarrer ce service pour declencher une synchronisation de donnees non autorisee, potentiellement vers un serveur controle par l'attaquant si le service ne valide pas la destination.

**Impact :** Execution de fonctionnalites privilegiees, risque de synchronisation de donnees non souhaitee.

**Severite :** Moyenne

---

### Risk 4 - Broadcast Receiver exporte sans validation (BootReceiver)

**Description :** `BootReceiver` est exporte et ne valide pas l'origine des intents qu'il recoit.

**Scenario d'abus :** Bien que le receiver ecoute `BOOT_COMPLETED`, l'absence de validation d'intent permet l'envoi d'intents malveillants simulant ce broadcast pour declencher le comportement du receiver en dehors du contexte prevu.

**Impact :** Declenchement non autorise d'actions au demarrage, possible persistence malveillante.

**Severite :** Faible

---

### Risk 5 - Permission de niveau insuffisant (UserProfileActivity)

**Description :** `UserProfileActivity` est protegee par `ACCESS_PROFILE`, une permission non declaree avec `android:protectionLevel`. Elle est donc de niveau `normal` par defaut, ce qui signifie que n'importe quelle application peut la demander et l'obtenir sans approbation utilisateur.

**Scenario d'abus :** Une application malveillante declare `uses-permission` pour `ACCESS_PROFILE`, l'obtient automatiquement et peut acceder a `UserProfileActivity`.

**Impact :** Acces aux donnees de profil utilisateur par des applications non autorisees.

**Severite :** Moyenne

---

## Etape 6 - Collecte de preuves

Les preuves ont ete organisees dans la structure suivante :

```
preuves/
  activities/
    exported_activities.txt
    activity_risks.md
  services/
    exported_services.txt
    service_risks.md
  receivers/
    exported_receivers.txt
    receiver_risks.md
  providers/
    exported_providers.txt
    provider_risks.md
  manifest/
    manifest_analysis.md
```

Chaque fichier contient :
- Le nom complet du composant
- L'etat d'exportation (oui/non)
- Les protections en place (permission, intent-filter, validation)
- Les risques identifies
- La reference OWASP MASVS correspondante

Aucune donnee utilisateur reelle n'a ete incluse dans la documentation. Les captures d'ecran ont ete examinee pour verifier l'absence d'informations sensibles avant inclusion dans le dossier de preuves.

---

## Section Triage - Priorisation des vulnerabilites

| ID | Composant            | Vulnerabilite                          | Confiance | Severite  | Impact                               | Recommandation                             | Statut      |
|----|----------------------|----------------------------------------|-----------|-----------|--------------------------------------|--------------------------------------------|-------------|
| V1 | LoginActivity        | Exportee sans protection               | Elevee    | Elevee    | Contournement d'authentification     | Definir exported=false                     | A corriger  |
| V2 | UserDataProvider     | URI accessibles sans permission        | Elevee    | Critique  | Fuite de donnees utilisateur         | Ajouter permission de lecture/ecriture     | A corriger  |
| V3 | DataSyncService      | Service exporte sans validation        | Moyenne   | Moyenne   | Execution de synchronisation non autorisee | Implementer validation d'intent      | A corriger  |
| V4 | BootReceiver         | Receiver exporte sans validation       | Elevee    | Faible    | Declenchement au demarrage           | Ajouter validation d'intent                | A surveiller|
| V5 | UserProfileActivity  | Protection par permission faible       | Elevee    | Moyenne   | Acces a des donnees utilisateur      | Utiliser permission de niveau signature    | A corriger  |

**Legende :**
- Confiance : degre de certitude de la decouverte (Faible, Moyenne, Elevee)
- Severite : gravite de la vulnerabilite (Faible, Moyenne, Elevee, Critique)
- Statut : A corriger / A surveiller / Accepte / Corrige

---

## Mapping OWASP MASVS

| ID | Vulnerabilite                          | Reference MASVS   | Description de l'exigence                                              |
|----|----------------------------------------|-------------------|------------------------------------------------------------------------|
| V1 | Activities exportees sans protection   | MSTG-PLATFORM-1   | L'application ne doit exposer que les composants strictement necessaires |
| V2 | Content Providers mal proteges         | MSTG-STORAGE-2    | Aucune donnee sensible ne doit etre stockee sans protection adequate    |
| V3 | Services exportes sans validation      | MSTG-PLATFORM-2   | Les entrees issues de sources externes doivent etre validees           |
| V4 | Broadcast Receivers sans validation    | MSTG-PLATFORM-3   | L'application doit valider les intents recus                           |
| V5 | Permissions insuffisantes              | MSTG-AUTH-1       | Les mecanismes d'authentification doivent etre robustes                |

---

## Remédiations detaillees

### Remediation V1 - Correction des activites exportees

**Fichier : AndroidManifest.xml**

```xml
<!-- Avant -->
<activity android:name=".DashboardActivity" android:exported="true" />

<!-- Apres : DashboardActivity n'a pas besoin d'etre accessible depuis l'exterieur -->
<activity android:name=".DashboardActivity" android:exported="false" />

<!-- LoginActivity conserve exported=true car elle est le point d'entree de l'application -->
<activity android:name=".LoginActivity" android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
</activity>
```

---

### Remediation V2 - Securisation du Content Provider

**Fichier : AndroidManifest.xml**

```xml
<!-- Avant -->
<provider
    android:name=".UserDataProvider"
    android:authorities="com.example.vulnerableapp.provider.userdata"
    android:exported="true" />

<!-- Apres - Option 1 : desactivation de l'export si le provider est interne -->
<provider
    android:name=".UserDataProvider"
    android:authorities="com.example.vulnerableapp.provider.userdata"
    android:exported="false" />

<!-- Apres - Option 2 : maintien de l'export avec protection par permission -->
<provider
    android:name=".UserDataProvider"
    android:authorities="com.example.vulnerableapp.provider.userdata"
    android:exported="true"
    android:readPermission="com.example.vulnerableapp.permission.READ_USER_DATA"
    android:writePermission="com.example.vulnerableapp.permission.WRITE_USER_DATA" />
```

**Fichier : UserDataProvider.java**

```java
@Override
public Cursor query(Uri uri, String[] projection, String selection,
                    String[] selectionArgs, String sortOrder) {
    // Validation des parametres de projection pour prevenir les injections
    if (!isValidProjection(projection)) {
        throw new SecurityException("Projection invalide");
    }

    // Verification de la permission au niveau du code (defense en profondeur)
    if (getContext().checkCallingPermission(
            "com.example.vulnerableapp.permission.READ_USER_DATA")
            != PackageManager.PERMISSION_GRANTED) {
        throw new SecurityException("Permission refusee");
    }

    // Traitement de la requete...
}
```

---

### Remediation V3 - Protection du Service exporte

**Fichier : AndroidManifest.xml**

```xml
<!-- Avant -->
<service android:name=".DataSyncService" android:exported="true" />

<!-- Apres - Option 1 : restriction a usage interne -->
<service android:name=".DataSyncService" android:exported="false" />

<!-- Apres - Option 2 : protection par permission si export necessaire -->
<service
    android:name=".DataSyncService"
    android:exported="true"
    android:permission="com.example.vulnerableapp.permission.DATA_SYNC" />
```

**Fichier : DataSyncService.java**

```java
@Override
public int onStartCommand(Intent intent, int flags, int startId) {
    if (intent == null || !isValidIntent(intent)) {
        stopSelf();
        return START_NOT_STICKY;
    }
    // Traitement...
    return START_STICKY;
}

private boolean isValidIntent(Intent intent) {
    String expectedAction = "com.example.vulnerableapp.action.SYNC";
    return expectedAction.equals(intent.getAction());
}
```

---

### Remediation V4 - Validation du Broadcast Receiver

**Fichier : AndroidManifest.xml**

```xml
<!-- Avant -->
<receiver android:name=".BootReceiver" android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.BOOT_COMPLETED" />
    </intent-filter>
</receiver>

<!-- Apres : ajout d'une permission systeme requise pour l'expediteur -->
<receiver
    android:name=".BootReceiver"
    android:exported="true"
    android:permission="android.permission.RECEIVE_BOOT_COMPLETED">
    <intent-filter>
        <action android:name="android.intent.action.BOOT_COMPLETED" />
    </intent-filter>
</receiver>
```

**Fichier : BootReceiver.java**

```java
@Override
public void onReceive(Context context, Intent intent) {
    if (intent == null) return;

    // Validation stricte de l'action attendue
    if (!android.intent.action.BOOT_COMPLETED.equals(intent.getAction())) {
        return;
    }

    // Traitement du demarrage...
}
```

---

### Remediation V5 - Renforcement des permissions

**Fichier : AndroidManifest.xml**

```xml
<!-- Declaration des permissions personnalisees avec niveau signature -->
<permission
    android:name="com.example.vulnerableapp.permission.READ_USER_DATA"
    android:protectionLevel="signature"
    android:label="Acces en lecture aux donnees utilisateur" />

<permission
    android:name="com.example.vulnerableapp.permission.WRITE_USER_DATA"
    android:protectionLevel="signature"
    android:label="Acces en ecriture aux donnees utilisateur" />

<permission
    android:name="com.example.vulnerableapp.permission.DATA_SYNC"
    android:protectionLevel="signature"
    android:label="Declenchement de la synchronisation" />

<permission
    android:name="com.example.vulnerableapp.permission.ACCESS_PROFILE"
    android:protectionLevel="signature"
    android:label="Acces au profil utilisateur" />
```

Le niveau `signature` garantit que seules les applications signees avec le meme certificat que l'application peuvent obtenir ces permissions, ce qui elimine le risque d'acces par des applications tierces.

---

## Corrections supplementaires recommandees

En dehors des cinq vulnerabilites identifiees dans le triage, deux configurations du manifeste meritent une correction immediate :

**Desactivation du mode debug en production :**
```xml
<!-- Avant -->
android:debuggable="true"

<!-- Apres -->
android:debuggable="false"
```

**Restriction de la sauvegarde ADB :**
```xml
<!-- Avant -->
android:allowBackup="true"

<!-- Apres -->
android:allowBackup="false"
```

---

## Recommandations prioritaires

1. Corriger immediatement la protection du `UserDataProvider` (V2, severite critique) en definissant des permissions de niveau `signature`.
2. Restreindre l'acces a `LoginActivity` et `DashboardActivity` (V1) en desactivant l'export pour `DashboardActivity`.
3. Proteger `UserProfileActivity` (V5) avec une permission de niveau `signature` correctement declaree.
4. Desactiver le flag `android:debuggable` avant toute mise en production.
5. Implementer une validation systematique des intents dans `DataSyncService` (V3) et `BootReceiver` (V4).

---

## Annexes

### Annexe A - Tableau de triage complet

Voir le fichier `triage.csv` joint.

### Annexe B - Captures d'ecran des preuves

Les captures sont organisees dans le dossier `preuves/` selon la structure documentee a l'etape 6.

### Annexe C - Mapping OWASP MASVS

| Reference MASVS   | Titre de l'exigence                                  | Vulnerabilites associees |
|-------------------|------------------------------------------------------|--------------------------|
| MSTG-PLATFORM-1   | Utilisation correcte de la plateforme Android        | V1                       |
| MSTG-PLATFORM-2   | Validation des entrees                               | V3                       |
| MSTG-PLATFORM-3   | Validation des intents                               | V4                       |
| MSTG-STORAGE-2    | Protection des donnees sensibles                     | V2                       |
| MSTG-AUTH-1       | Robustesse des mecanismes d'authentification         | V5                       |

---

*Rapport genere dans le cadre du Lab 9 - Analyse de surface d'attaque Android avec Drozer.*
*Audit defensif realise en environnement controle sur emulateur. Aucune donnee reelle n'a ete manipulee.*
