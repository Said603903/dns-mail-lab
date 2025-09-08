📨 DNS & Mail Server Lab (Bind9 + Postfix + Dovecot)

 Objectif
Mettre en place un environnement de messagerie complet dans un lab :
- DNS (Bind9) pour la résolution locale
- Postfix pour l’envoi (SMTP)
- Dovecot pour la réception (IMAP)
- Thunderbird/Outlook comme clients de test

 Technologies utilisées
- Ubuntu Server 22.04 (VM sous VMware)
- Bind9
- Postfix
- Dovecot
- Thunderbird / Outlook
- GitHub pour documentation et versioning

⚙️ Architecture
- Domaine : `lab.local`
- DNS : `192.168.30.10` (Bind9)
- Mail server : `mail.lab.local` → `192.168.30.10`
- Utilisateurs Linux : `user`, `user2`,... (boîtes aux lettres locales)

📂 Organisation du repo
- `dns/` → fichiers de configuration Bind9
- `mail/` → fichiers de configuration Postfix & Dovecot
- `tests/` → résultats de tests (dig, mail, screenshots clients)

## 🔑 Étapes principales
1. Configurer Bind9 (zone `lab.local` et zone inverse)
2. Installer Postfix (SMTP, port 25 & 587)
3. Installer Dovecot (IMAP, port 143)
4. Créer des utilisateurs Linux (ex: `user1`, `user2`)
5. Configurer Outlook/Thunderbird :
   - IMAP : `mail.lab.local:143`
   - SMTP : `mail.lab.local:587`
6. Tester :
   - `dig mail.lab.local`
   - Envoyer un mail de `user4` à `user2`
   - Vérifier la réception via Dovecot (IMAP)

✅ Résultats
- Résolution DNS fonctionnelle (`dig`, `nslookup`)
- Envoi de mails entre utilisateurs locaux (`user1 → user2`)
- Lecture via Thunderbird

📸 Screenshots
[Thunderbird Config](tests/screenshots/thunderbird-config.png)

Projet réalisé dans le cadre de mon apprentissage Systèmes & Réseaux.
