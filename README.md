Serveur de Messagerie Linux Complet

Déploiement d'une infrastructure de messagerie complète sous Linux Ubuntu avec Postfix (SMTP), Dovecot (IMAP), authentification SASL et client graphique Claws-mail.**
 🎯Aperçu du Projet

Ce projet détaille l'installation et la configuration complète d'un serveur de messagerie professionnel sous Linux. L'infrastructure inclut :

- Postfix : Serveur SMTP pour l'envoi des emails
- Dovecot : Serveur IMAP pour la réception et stockage
- SASL : Système d'authentification sécurisée entre Postfix et Dovecot
- Claws-mail : Client email graphique pour tests et utilisation

---

## 🚀Installation Rapide

```bash
# Mise à jour du système
sudo apt update && sudo apt upgrade -y

# Installation des serveurs mail
sudo apt install postfix dovecot-core dovecot-imapd -y

# Installation des outils et client graphique
sudo apt install mailutils sasl2-bin telnet openssl claws-mail -y

## Quelques captures
![WhatsApp Image 2025-12-17 at 14 30 50](https://github.com/user-attachments/assets/b211bfe6-063d-4800-8b28-3ca440a381da)
![WhatsApp Image 2025-12-17 at 14 30 50](https://github.com/user-attachments/assets/db082d9f-dede-4ae0-bf42-6053956e5a7f)
![WhatsApp Image 2025-12-17 at 14 30 50](https://github.com/user-attachments/assets/7c1b98c9-3063-4bc1-8e9e-1c80a7890df4)
![WhatsApp Image 2025-12-17 at 14 30 50](https://github.com/user-attachments/assets/86edbfdf-816d-421d-8b77-22433ed2c7e8)
