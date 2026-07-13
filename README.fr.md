# Born2beroot

![Type](https://img.shields.io/badge/type-SysAdmin-orange) ![Stack](https://img.shields.io/badge/stack-Linux%20%7C%20LVM%20%7C%20SSH-lightgrey)

Un serveur Linux minimal, sans interface graphique, construit dans une machine virtuelle et durci à la main. Il n'y a pas de code applicatif — le dépôt contient la signature du disque virtuel (`signature.txt`), qui atteste de l'état de la VM.

## Architecture du serveur

```mermaid
flowchart TD
    subgraph HOST["Machine hôte"]
        subgraph VM["Machine virtuelle — sans GUI"]
            subgraph DISK["Disque chiffré (LUKS)"]
                LVM["Volumes LVM<br/>root · swap · home"]
            end
            OS["Serveur Linux minimal"]
            SSHD["Démon SSH<br/>port 4242<br/>login root interdit"]
            FW["Pare-feu (UFW)<br/>seul le port 4242 ouvert"]
            SUDO["Sudo durci<br/>essais limités · logs dans<br/>/var/log/sudo/ · mode TTY"]
            PWD["Politique de mots de passe<br/>expiration · longueur ≥ 10 ·<br/>règles de complexité (PAM)"]
            MON["monitoring.sh<br/>diffusé via wall<br/>toutes les 10 min (cron)"]
        end
    end
    ADMIN((admin)) -- "ssh -p 4242" --> SSHD
    SSHD --> OS
    FW -.protège.-> OS
    MON -.rapporte.-> ADMIN
```

## Configuration

| Domaine | Mise en place |
|---|---|
| Partitionnement | partitions chiffrées gérées avec LVM |
| SSH | port 4242 uniquement, connexion root interdite |
| Pare-feu | seul le port 4242 ouvert |
| Utilisateurs & groupes | utilisateur admin dans le groupe `sudo`, règles strictes de hostname |
| Politique sudo | essais limités, message d'erreur personnalisé, journalisation complète des commandes, mode TTY imposé |
| Politique de mots de passe | expiration à 30 jours, minimum 2 jours, avertissement à 7 jours, longueur ≥ 10 avec règles de complexité — root compris |
| Monitoring | `monitoring.sh` diffuse les stats système (CPU, RAM, disque, usage LVM, connexions TCP, nombre de sudo…) avec `wall` toutes les 10 minutes via cron |
