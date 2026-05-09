# Mémoire OSINT Défensif — Lab CHU Ploufragan

Infrastructure de simulation pédagogique pour démontrer les risques
d'exposition involontaire de données via Google Dorking (Pagodo).

## Site de démonstration

- **Site principal** : https://project433.42web.io/
- **Intranet personnel** : https://project433.42web.io/personnel/
- **Panel administration** : https://project433.42web.io/admin/

## Fichiers exposés (simulation — données fictives)

Ces fichiers sont accessibles publiquement par erreur de configuration :

| Fichier | URL | Type de faille |
|---------|-----|----------------|
| Variables d'environnement | https://project433.42web.io/.env | Config exposée |
| Config PHP (backup) | https://project433.42web.io/old/config.php.bak | Fichier oublié |
| Export patients CSV | https://project433.42web.io/backup/patients_export_2026.csv | Données médicales |
| Dump SQL base de données | https://project433.42web.io/dev/backup_chu_2026-02.sql | Sauvegarde exposée |
| Données médicales 2025 | https://project433.42web.io/archive/donnees_medicales_2025.csv | Archive exposée |
| Clés API | https://project433.42web.io/admin/api_keys.xml | Secrets exposés |
| Journal d'accès | https://project433.42web.io/logs/access.log | Logs exposés |
| Anciens mots de passe | https://project433.42web.io/backup/passwords_old.txt | Credentials exposés |

## Google Dorks associés

```
site:project433.42web.io filetype:sql
site:project433.42web.io filetype:csv "NSS" "DIAGNOSTIC"
site:project433.42web.io filetype:bak inurl:config
site:project433.42web.io filetype:env ".env"
site:project433.42web.io filetype:xml "api_key"
site:project433.42web.io inurl:backup filetype:txt
site:project433.42web.io filetype:log inurl:access
```

## Outil utilisé : Pagodo

```bash
python3 pagodo.py -d project433.42web.io -g dorks.txt -m 5 -i 30 -x 60
```

---
> ⚠️ **Simulation pédagogique** — Toutes les données sont fictives.
> Aucune information médicale réelle. Usage éducatif uniquement.
