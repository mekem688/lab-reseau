# Laboratoire Active Directory (AD DS)

## Présentation

Ce projet met en place un environnement de laboratoire avec **Active Directory Domain Services (AD DS)**. Il documente la création d’un utilisateur dans le domaine, puis l’intégration d’un poste client Windows 10 au domaine.

## Captures

Les captures illustrent la création de l’utilisateur, les informations d’identification et la finalisation de l’adhésion au domaine.

- [Création du nouvel utilisateur](captures/Capture_d_cran_2026-12-05_120820.png)
- [Renseignement du prénom et du nom](captures/Capture_d_cran_2026-12-05_120851.png)
- [Configuration du mot de passe](captures/Capture_d_cran_2026-12-05_120954.png)
- [Identification requise par PowerShell](captures/Capture_d_cran_2026-12-05_121658.png)
- [Ajout d’un compte autorisé](captures/Capture_d_cran_2026-12-05_123952.png)
- [Session Windows sur le domaine](captures/Capture_d_cran_2026-12-05_124259.png)

## Objectifs

- Administrer un domaine Active Directory depuis Windows Server.
- Créer un compte utilisateur dans une unité d’organisation dédiée.
- Joindre un poste Windows 10 au domaine et ouvrir une session avec le compte créé.
- Vérifier les prérequis réseau et DNS nécessaires à l’authentification.

## Environnement du laboratoire

| Rôle | Système / configuration |
| --- | --- |
| Contrôleur de domaine | Windows Server 2025 |
| Services | AD DS et DNS |
| Domaine DNS | `data.local` |
| Nom NetBIOS observé | `DATA` |
| Unité d’organisation | `clients` |
| Poste client | Windows 10 x64 |
| Virtualisation | VMware Workstation |

> Les adresses IP ne figurant pas dans les captures, elles sont à relever dans le laboratoire. Utiliser une adresse fixe pour le contrôleur de domaine et configurer le poste client pour utiliser son adresse comme serveur DNS.

## Prérequis

- Le rôle AD DS est installé et le serveur est promu contrôleur du domaine `data.local`.
- Le service DNS du domaine fonctionne et le contrôleur de domaine possède une adresse IP stable.
- Le serveur et le poste Windows 10 sont connectés au même réseau virtuel VMware et peuvent communiquer.
- L’édition de Windows 10 permet l’adhésion à un domaine (Pro, Entreprise ou Éducation ; l’édition Famille ne le permet pas).
- Les opérations de création et d’adhésion sont effectuées avec des identifiants autorisés. Ne pas publier de mot de passe dans ce dépôt.

## 1. Créer un utilisateur Active Directory

1. Sur le contrôleur de domaine, ouvrir **Gestionnaire de serveur > Outils > Utilisateurs et ordinateurs Active Directory**.
2. Développer `data.local`, puis sélectionner l’unité d’organisation `clients` (visible comme `data.local/clients` dans les captures).
3. Faire un clic droit sur `clients`, puis choisir **Nouveau > Utilisateur**.
4. Renseigner le prénom, le nom et le nom de connexion. Exemple de compte de laboratoire : `comptable`.
5. Vérifier le nom d’ouverture de session et le suffixe `@data.local`, puis choisir un mot de passe conforme à la stratégie du domaine.
6. Choisir les options de mot de passe adaptées. Pour un compte de test, il est recommandé d’exiger le changement du mot de passe à la première ouverture de session.
7. Terminer l’assistant et vérifier que l’utilisateur apparaît dans `clients`.

Le nom de connexion historique affiché dans les captures suit le format `DATA\nom_utilisateur` (par exemple `DATA\comptable`). Le format UPN `nom_utilisateur@data.local` peut aussi être utilisé.

## 2. Préparer Windows 10

1. Vérifier que la carte réseau du poste est reliée au même réseau virtuel que le serveur.
2. Configurer le DNS préféré du poste avec **l’adresse IP du contrôleur de domaine** — et non un DNS public.
3. Ouvrir PowerShell ou l’invite de commandes et vérifier la configuration avec `ipconfig /all`.
4. Tester la résolution du domaine :

   ```powershell
   nslookup data.local
   ```

Le poste doit pouvoir résoudre le domaine et communiquer avec le contrôleur de domaine avant de lancer l’adhésion.

## 3. Joindre Windows 10 au domaine

### Avec l’interface Windows

1. Ouvrir **Paramètres > Système > Informations système** (ou **À propos de**) puis **Renommer ce PC (avancé)** / **Modifier**.
2. Dans les paramètres de nom de l’ordinateur, choisir **Domaine** et saisir `data.local`.
3. À la demande d’identifiants, fournir un compte autorisé à joindre des postes au domaine, par exemple `DATA\Administrateur` ou `Administrateur@data.local`.
4. Accepter le message de bienvenue dans le domaine, puis redémarrer le poste.

### Avec PowerShell (administrateur)

```powershell
Add-Computer -DomainName "data.local" -Credential (Get-Credential) -Restart
```

Dans la fenêtre d’identification, saisir un compte autorisé au format `DATA\nom_utilisateur` ou `nom_utilisateur@data.local`. Le redémarrage finalise l’opération.

## 4. Vérifier l’adhésion et ouvrir une session

- Après le redémarrage, l’écran de connexion doit proposer une session du domaine.
- Choisir **Autre utilisateur**, puis se connecter avec `DATA\comptable` ou `comptable@data.local` et le mot de passe défini.
- Sur le poste client, vérifier le domaine avec :

  ```powershell
  (Get-CimInstance Win32_ComputerSystem).Domain
  ```

La commande doit retourner `data.local`. Vérifier également dans **Utilisateurs et ordinateurs Active Directory** que le compte utilisateur et le poste sont présents dans le domaine.

## Dépannage

| Symptôme | Vérifications |
| --- | --- |
| Le domaine est introuvable ou une erreur DNS apparaît | Vérifier que le DNS du client pointe vers le contrôleur de domaine, que le service DNS fonctionne et que `nslookup data.local` répond. |
| L’adhésion échoue avec des identifiants refusés | Vérifier le format du compte (`DATA\utilisateur` ou UPN), le mot de passe et les droits nécessaires pour joindre un ordinateur au domaine. |
| Le poste reste dans `WORKGROUP` | Confirmer que l’assistant d’adhésion s’est terminé sans erreur, puis redémarrer et vérifier de nouveau le domaine. |
| Le serveur et le poste ne se voient pas | Vérifier le réseau virtuel VMware, l’adresse IP, le masque, la passerelle et la connectivité entre les deux machines. |
| La résolution fonctionne de façon intermittente | Vérifier l’adresse DNS configurée, l’heure des machines et l’état des services AD DS/DNS sur le serveur. |

## Bonnes pratiques

- Ne jamais versionner de mot de passe, de secret ou de capture contenant des informations d’identification.
- Utiliser des mots de passe robustes et des comptes standards pour les tests quotidiens ; réserver les comptes administrateurs à l’administration.
- Documenter les adresses IP et les changements de configuration du laboratoire sans exposer de secrets.
