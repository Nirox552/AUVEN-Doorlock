# doorlock

Script de portes verrouillables pour FiveM avec menu d'administration en jeu, stockage SQL et détection automatique du framework.
Advanced doorlock for FiveM with in-game admin menu, SQL storage and automatic framework detection.

**Qbox, ESX, QBCore** ou standalone. Aucune porte à configurer dans un fichier : tout se fait en jeu.

---

## Français

### Prérequis
- [oxmysql](https://github.com/overextended/oxmysql)
- OneSync activé
- Optionnel : ox_inventory, ox_lib, ox_target ou qb-target

### Installation
1. Mets le dossier `doorlock` dans `resources/`.
2. Dans `server.cfg`, lance-le **après** oxmysql et ton framework :

```cfg
ensure oxmysql
ensure es_extended   # ou qb-core / qbx_core
ensure ox_inventory  # optionnel
ensure doorlock

# Permission pour gérer les portes (en plus des groupes admin du framework)
add_ace group.admin doorlock.admin allow
```

3. Les tables `doorlock_doors` et `doorlock_logs` sont créées automatiquement au premier démarrage (le fichier `install.sql` est fourni si tu préfères le faire à la main).
4. Règle `Config.Locale` (`fr` ou `en`) dans `config.lua`.

### Utilisation
- `/doorlock` ouvre le menu (admins uniquement).
- **Nouvelle porte** : choisis *Porte simple* ou *Double porte*, puis **Viser en jeu** (vise le battant, `E` pour choisir). Pour une double porte, le script demande les 2 battants l'un après l'autre.
- Le **point d'interaction est automatique** : centre de la porte, ou milieu des 2 battants. Le bouton *Voir la zone* l'affiche en jeu.
- Accès par **job + grade**, **gang**, **item** (clé, badge), **code** (digicode), ou plusieurs à la fois. Les admins passent toujours, sauf sur les portes à code (`Config.AdminBypassCodedDoors`).
- **Horaires d'ouverture** : la porte s'ouvre et se ferme toute seule (heure du serveur).
- **Sonnette** (`G`) : prévient les joueurs qui ont accès. **Crochetage** (`H`) : avec chance de réussite, casse du crochet et alerte police.
- **Reverrouillage automatique** après un délai.
- **Historique** : onglet dans le menu, stocké en base (`Config.LogRetentionDays` pour le nettoyage). Webhook Discord en option.
- **Dupliquer** une porte pour copier ses réglages, **Tout verrouiller** en un clic, **Me téléporter** à une porte.
- **Interaction** : touches par défaut, ou `ox_target` / `qb-target` avec `Config.Interaction`.
- **Notifications** : choisies automatiquement selon le framework (`Config.Notify`).

### Migration depuis la version 1 (JSON)
Si `data/doors.json` existe et que la table est vide, les portes sont importées automatiquement au démarrage.

### Exports et événements (pour tes autres scripts)
```lua
exports.doorlock:SetDoorLocked(1, true)
exports.doorlock:SetDoorLockedByName('Commissariat, entrée', false)
exports.doorlock:GetDoorState(1)     -- true = verrouillée, false = ouverte, nil = inconnue
exports.doorlock:GetDoors()

AddEventHandler('doorlock:server:stateChanged', function(id, name, locked, src) end)
```

### Ajouter une langue
Copie `locales/en.lua` en `locales/xx.lua`, traduis, change `Config.Locale = 'xx'`.

### Sécurité
Tout est validé côté serveur : permissions, distance à la porte (OneSync), anti brute-force sur les codes, durée du crochetage, limite de fréquence des actions admin. Le code, les jobs et les items ne sont jamais envoyés aux joueurs, seulement aux admins dans le menu.

---

## English

**Requirements:** oxmysql, OneSync. Optional: ox_inventory, ox_lib, ox_target / qb-target.

**Install:** drop `doorlock` in `resources/`, then in `server.cfg`:

```cfg
ensure oxmysql
ensure es_extended   # or qb-core / qbx_core
ensure doorlock
add_ace group.admin doorlock.admin allow
```

Tables are created automatically on first start (`install.sql` is included for manual setup). Set `Config.Locale = 'en'` in `config.lua`.

**Use:** `/doorlock` opens the admin menu. Pick *Single* or *Double door*, aim at the door(s) in game, set who can open it (job / gang / item / code), and optional doorbell, lockpicking, opening hours and auto relock. The interaction point is computed automatically from the door. A History tab shows every action stored in SQL.

**Developers:** see the exports and the `doorlock:server:stateChanged` event above.
