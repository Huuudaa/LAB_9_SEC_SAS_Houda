# Analyse du manifeste AndroidManifest.xml

## Informations generales

**Package :** com.example.vulnerableapp
**Version :** 1.0 (versionCode=1)
**Plateforme cible :** Android API 29

---

## Permissions declarees par l'application

| Permission                                  | Niveau    | Justification                                     |
|---------------------------------------------|-----------|---------------------------------------------------|
| android.permission.INTERNET                 | Dangerous | Acces reseau - requis pour la synchronisation     |
| android.permission.READ_CONTACTS            | Dangerous | Lecture des contacts systeme                      |
| android.permission.WRITE_CONTACTS           | Dangerous | Ecriture des contacts systeme                     |
| android.permission.RECEIVE_BOOT_COMPLETED   | Normal    | Reception du broadcast de demarrage               |

**Observations :**
- Les permissions READ_CONTACTS et WRITE_CONTACTS sont des permissions dangereuses. Leur utilisation doit etre justifiee et minimisee.
- Aucune permission personnalisee n'est declaree avec un niveau de protection adequat.

---

## Flags de configuration globale

| Flag                      | Valeur  | Risque                                                              |
|---------------------------|---------|---------------------------------------------------------------------|
| android:debuggable        | true    | Eleve - Permet un acces etendu via ADB, y compris en production     |
| android:allowBackup       | true    | Moyen - Permet l'extraction des donnees locales sans root via ADB   |

Ces deux flags doivent etre corriges avant toute mise en production ou distribution de l'application.

---

## Composants et leur configuration

### Activites

| Composant              | exported | permission                              | intent-filter         |
|------------------------|----------|-----------------------------------------|-----------------------|
| LoginActivity          | true     | Aucune                                  | MAIN / LAUNCHER       |
| UserProfileActivity    | true     | ACCESS_PROFILE (niveau normal)          | Aucun                 |
| DashboardActivity      | true     | Aucune                                  | Aucun                 |

### Services

| Composant              | exported | permission |
|------------------------|----------|------------|
| DataSyncService        | true     | Aucune     |

### Broadcast Receivers

| Composant              | exported | permission | Intent-filter              |
|------------------------|----------|------------|----------------------------|
| BootReceiver           | true     | Aucune     | BOOT_COMPLETED             |

### Content Providers

| Composant              | exported | readPermission | writePermission | Autorite                                         |
|------------------------|----------|----------------|-----------------|--------------------------------------------------|
| UserDataProvider       | true     | Aucune         | Aucune          | com.example.vulnerableapp.provider.userdata      |

---

## Synthese des failles de configuration du manifeste

1. Absence de permissions personnalisees de niveau signature pour proteger les composants sensibles.
2. Trois composants exportes sans aucune permission (LoginActivity, DashboardActivity, DataSyncService).
3. Content provider exporte sans restriction de lecture ni d'ecriture.
4. Flag debuggable actif - critique avant mise en production.
5. Flag allowBackup actif - risque de fuite de donnees locales.
6. Permission ACCESS_PROFILE non declaree avec protectionLevel adequat.

---

## Commande utilisee

```
dz> run app.package.manifest com.example.vulnerableapp
```
