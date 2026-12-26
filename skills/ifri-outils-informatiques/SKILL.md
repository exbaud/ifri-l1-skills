---
name: ifri-outils-informatiques
description: "Réviser l'épreuve Outils de base en informatique de L1 IFRI : système d'exploitation, BIOS et UEFI, MBR et GPT, systèmes de fichiers, virtualisation, distributions GNU/Linux, commandes, droits et SSH. À utiliser pour les QCM et questions courtes de culture système."
---

# Outils de base en informatique

## Résumé
Réponses courtes et QCM : la précision du vocabulaire compte.

## Quand utiliser
- Questions de cours sur OS et Linux
- QCM de commandes et de droits

## Format officiel & barème observés sur les annales
- Durée de référence : 1h (examen final 2023-2024 : 2h ; initiation Linux 2021 : 2h).
- 2023-2024 sur 20 : 8 questions courtes (5 pts, 0,5 à 1 pt) puis 30 QCM à 0,5 pt.
- Aucun support ; consigne de réponses brèves.

## Notions & exercices récurrents
- OS, noyau, shell ; GNU et Linux ; distributions.
- BIOS, POST, MBR (limite 2 To) et GPT.
- Virtualisation, hyperviseur (KVM, VirtualBox ; VNC n'en est pas un).
- pwd affiche le dossier courant, ls liste, cp copie, mv déplace ou renomme, man affiche l'aide, uname affiche le système.
- chmod change les droits (octal ou symbolique) ; -R agit sur tout le dossier ; chown change propriétaire et groupe.
- |, >, >>, <, grep, find, head, tail.

## Protocole de guidage / correction
1. Pour un QCM, justifier la bonne réponse et écarter les autres.
2. Expliquer chaque commande et chaque option.
3. Droits : r=4, w=2, x=1, dans l'ordre propriétaire, groupe, autres.
4. Finir par un mini-quiz sur les erreurs.

## Pièges critiques
- chmod -r n'est pas récursif (c'est -R).
- >> ajoute, > écrase.
- Un lien symbolique casse si la cible est supprimée ; un lien dur non.
- umask retire des droits, il n'en donne pas.
