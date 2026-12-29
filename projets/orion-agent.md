![ORION-AGENT Agent personnel auto-hébergé avec mémoire et validation des actions. Python · Linux](../assets/riso-orion-agent.webp)

# Orion-agent

Agent personnel en Python conçu pour fonctionner en continu sur un serveur Linux. Le projet associe mémoire, suivi des tâches et validation des actions.

## Fonctionnement

1. **Contexte** · L’agent rapproche la demande des informations déjà mémorisées.
2. **Préparation** · Il propose une action et en précise les paramètres.
3. **Validation** · Un composant séparé contrôle les autorisations. L’utilisateur confirme les opérations qui nécessitent son accord.

## Exemple d’usage

Pour préparer une réponse à un message, l’agent peut retrouver le contexte de l’échange et rédiger un brouillon. L’utilisateur peut alors vérifier le destinataire et le contenu avant de confirmer l’envoi.

**Environnement** · Python 3.12+, Debian ou Ubuntu.

---

Code source privé · [Retour au profil](https://github.com/noan-hbt)
