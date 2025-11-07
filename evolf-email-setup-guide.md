# Evolf Email Configuratie
## info@evolf.eu - Handmatige IMAP/SMTP Instellingen

Deze handleiding helpt je om het Evolf emailadres `info@evolf.eu` toe te voegen aan je email programma (Outlook, Thunderbird, Apple Mail, Gmail, etc.) via IMAP.

---

## Accountgegevens

Gebruik de volgende gegevens bij het instellen van je emailaccount:

| Veld | Waarde |
|------|--------|
| **E-mailadres** | `info@evolf.eu` |
| **Wachtwoord** | *Het wachtwoord dat je hebt ontvangen* |
| **Accounttype** | IMAP |

---

## Inkomende Server (IMAP)

Vul deze gegevens in bij de IMAP of "Inkomende server" instellingen:

| Veld | Waarde |
|------|--------|
| **Serveradres / Hostname** | `imap.mail.eu-west-1.awsapps.com` |
| **Poort** | `993` |
| **Beveiliging / Encryptie** | `SSL/TLS` of `SSL` |
| **Gebruikersnaam** | `info@evolf.eu` |
| **Wachtwoord** | *Je emailwachtwoord* |
| **Verificatie vereist** | Ja |

---

## Uitgaande Server (SMTP)

Vul deze gegevens in bij de SMTP of "Uitgaande server" instellingen:

| Veld | Waarde |
|------|--------|
| **Serveradres / Hostname** | `smtp.mail.eu-west-1.awsapps.com` |
| **Poort** | `465` (aanbevolen) of `587` |
| **Beveiliging / Encryptie** | `SSL/TLS` of `SSL` |
| **Gebruikersnaam** | `info@evolf.eu` |
| **Wachtwoord** | *Je emailwachtwoord (zelfde als IMAP)* |
| **Verificatie vereist** | Ja |
| **Authenticatie** | Ingeschakeld |

---

## Algemene Instructies

1. **Open je emailprogramma** en zoek de optie om een nieuw account toe te voegen
   - Dit staat vaak onder: Instellingen, Accounts, of Bestand → Account toevoegen

2. **Kies voor handmatige configuratie** of "IMAP/SMTP"
   - Als het programma vraagt of je POP3 of IMAP wilt gebruiken, kies **IMAP**

3. **Vul je accountgegevens in:**
   - E-mailadres: `info@evolf.eu`
   - Wachtwoord: *je ontvangen wachtwoord*
   - Je naam: *optioneel, dit verschijnt als afzender*

4. **Configureer de inkomende server (IMAP):**
   - Zoek naar velden zoals "Inkomende mail server", "IMAP server", of "Incoming mail"
   - Vul de bovenstaande IMAP gegevens in

5. **Configureer de uitgaande server (SMTP):**
   - Zoek naar velden zoals "Uitgaande mail server", "SMTP server", of "Outgoing mail"
   - Vul de bovenstaande SMTP gegevens in
   - **Belangrijk:** Zorg dat verificatie/authenticatie is ingeschakeld

6. **Controleer de beveiligingsinstellingen:**
   - IMAP poort 993 moet SSL/TLS gebruiken
   - SMTP poort 465 of 587 moet SSL/TLS gebruiken

7. **Test de verbinding** en sla de instellingen op

---

## Veelvoorkomende Problemen

### **Verificatie mislukt**
- Controleer of je het **volledige emailadres** als gebruikersnaam gebruikt (`info@evolf.eu`)
- Controleer of het wachtwoord correct is
- Zorg dat je de juiste serveradressen hebt ingevuld

### **Kan geen verbinding maken met server**
- Controleer je internetverbinding
- Controleer of poorten 993 (IMAP) en 465/587 (SMTP) niet geblokkeerd zijn door je firewall
- Zorg dat SSL/TLS encryptie is ingeschakeld

### **Kan geen emails versturen**
- Controleer of SMTP authenticatie is ingeschakeld
- Zorg dat je dezelfde gebruikersnaam en wachtwoord gebruikt voor SMTP als voor IMAP
- Probeer poort 587 in plaats van 465 als één van beide niet werkt

### **Certificaatfout**
- Accepteer het beveiligingscertificaat als hierom wordt gevraagd
- Controleer of de datum en tijd op je apparaat correct zijn ingesteld

---