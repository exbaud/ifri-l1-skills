---
name: ifri-admin-reseaux-systemes
description: "Réviser et corriger l'administration Windows et Linux de L1 IFRI : installation, UEFI et GPT, diskpart, PowerShell, processus, ordonnancement, pagination, RAID, sauvegarde, services Linux, droits et adressage IP. À utiliser pour TD, cahier d'activités ou sujet blanc système et réseau."
---

# Administration des réseaux et systèmes (Windows et Linux)

## Résumé
Réflexe d'administrateur : avant (sauvegarder, identifier la cible), pendant (une commande à la fois), après (prouver et noter).

## Quand utiliser
- Activités Windows 2026-2027
- Commandes Linux, services, calculs IP

## Format officiel & barème observés sur les annales
- Durée de référence : 1h à 1h30.
- Aucune annale IFRI portant ce titre n'a été trouvée.
- Source principale : cahier de 14 activités Windows (avec corrigés indicatifs), sans barème.
- Sujets voisins : Installation des réseaux (2h : QCM 9, cas 10, présentation 1), Architecture des réseaux (1h30).

## Notions & exercices récurrents
- Windows 11 : 64 bits, 2 cœurs, 4 Go RAM, 64 Go, UEFI, Secure Boot, TPM 2.0.
- diskpart : list disk, select disk, detail disk, clean (efface tout), convert gpt.
- Ordonnancement FCFS et tourniquet ; FIFO, LRU, optimal.
- Pagination : adresse physique = cadre x taille de page + déplacement.
- RAID 0, 1, 5, 6, 10 ; parité XOR ; règle 3-2-1.
- Linux : systemctl status|start|enable nom_du_service gère un service (état, démarrage, activation au boot) ; ip addr affiche les interfaces, ip route les routes ; ping teste la connexion.
- Sous-réseaux : adresse réseau, diffusion, hôtes = 2^h - 2.

## Protocole de guidage / correction
1. Avant toute commande destructive, faire identifier le disque et sauvegarder.
2. Expliquer chaque commande, ses options et le résultat attendu.
3. Calculs : poser la formule, puis l'unité.
4. Dépannage : mode sans échec, sfc /scannow, DISM, puis WinRE.

## Pièges critiques
- Le disque 0 n'est pas toujours le disque système.
- Le RAID ne remplace pas une sauvegarde.
- La limite 4000 donne des adresses de 0 à 3999.
- La colonne CPU de Get-Process est en secondes, pas en %.
- Windows gère plusieurs comptes : ne pas le dire strictement mono-utilisateur sans préciser le sens du cours.
