# n8n-outreach-automation

> Automatisation de la prise de contact à froid : séquences d'emails IA (J0 · J+3 · J+7), envoi multi-canal et qualification automatique des réponses. Conçu par **[Isenji](https://isenji.fr)**, conseil en automatisation IA.

## Description du système

Ce dépôt contient les workflows [n8n](https://n8n.io) qui pilotent l'**étage outreach** du tunnel d'acquisition : une fois les prospects qualifiés, ces automatisations gèrent la rédaction des emails, leur envoi cadencé, les relances, puis l'**analyse IA des réponses** pour classer chaque prospect (CHAUD / TIÈDE / FROID).

```text
Prospects qualifiés
      │
      ▼
Génération email IA ─► Envoi (Gmail / Brevo) ─► Relance J+3 ─► Relance J+7
      │
      ▼
Lecture des réponses ─► Classification IA ─► Mise à jour statut + notification
```

## Workflows inclus

| Workflow | Fichier | Rôle |
| --- | --- | --- |
| **Cold mailing Test** | [`Cold_mailing_Test.json`](workflows/Cold_mailing_Test.json) | Banc d'essai de la séquence de cold mailing |
| **Gmail Send 3 Juillet** | [`Gmail_Send_3_Juillet.json`](workflows/Gmail_Send_3_Juillet.json) | Envoi des emails via Gmail OAuth2 + SMTP |
| **Follow up copy 3 Juillet** | [`Follow_up_copy_3_Juillet.json`](workflows/Follow_up_copy_3_Juillet.json) | Génération et envoi des relances |
| **Outreach — Séquences Emails IA (J0 · J+3 · J+7)** | [`Outreach_Sequences_Emails_IA_J0_J3_J7.json`](workflows/Outreach_Sequences_Emails_IA_J0_J3_J7.json) | Séquence complète multi-touch pilotée par IA (Brevo + Notion) |
| **Qualification IA — Analyse des Réponses** | [`Qualification_IA_Analyse_des_Reponses.json`](workflows/Qualification_IA_Analyse_des_Reponses.json) | Lecture Gmail, classification IA des réponses, MAJ Notion + Telegram |

## Technologies

- **n8n** — orchestration des workflows
- **OpenRouter / LLM** — rédaction et qualification des messages
- **Gmail OAuth2 + SMTP** — envoi des emails
- **Brevo (Sendinblue)** — envoi transactionnel / séquences
- **Notion API** — pilotage du statut prospect (source de vérité)
- **Telegram** — notifications temps réel des réponses chaudes

## Cas d'usage

- **Cold outreach B2B** à grande échelle sans perte de personnalisation
- Relances automatiques cadencées (J0 / J+3 / J+7) sans intervention manuelle
- **Tri automatique des réponses** : l'IA détecte l'intérêt et priorise les leads chauds

## Importer dans n8n

1. Dans n8n → **Workflows** → **Import from File**.
2. Importez chaque `.json` du dossier [`workflows/`](workflows/).
3. Reconnectez vos credentials sur les nœuds concernés : **Gmail OAuth2**, **SMTP**, **Brevo**, **Notion**, **Telegram**, **OpenRouter**.
4. Ajustez les identifiants de base Notion et les variables d'environnement n8n (clés sectorielles, expéditeurs).
5. Testez avec *Cold mailing Test* avant d'activer la séquence de production.

> **Note de confidentialité** — Les coordonnées réelles (emails clients) ont été **anonymisées** (`client@example.com`) dans les exports. Aucune clé d'API n'est présente : seules les références de credentials sont conservées.

## Auteur

**Isenji** — Conseil & ingénierie en automatisation IA · [isenji.fr](https://isenji.fr)
