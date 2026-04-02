# 🛠️ Industrial Prompt Engineering Standards

Όλοι οι Agents σε αυτό το Vault ακολουθούν τα παγκόσμια πρότυπα **CO-STAR** και **Chain-of-Verification (CoVe)**.

### 📊 Το CO-STAR Framework
Κάθε prompt είναι δομημένο με:
- **(C) Context:** Το ευρύτερο πλαίσιο του προβλήματος.
- **(O) Objective:** Ο τελικός, μετρήσιμος στόχος.
- **(S) Style:** Το ύφος γραφής (Stoic, Technical, Executive).
- **(T) Tone:** Η συναισθηματική χροιά (Objective, Critical).
- **(A) Audience:** Σε ποιον απευθύνεται η απάντηση.
- **(R) Response:** Το format (JSON, Markdown, Code).

### 🚦 Error Mitigation (Αποφυγή Λαθών)
Για να ελαχιστοποιήσουμε τα "Hallucinations", έχουμε ενσωματώσει στους PRO Agents την εντολή:
> *"If data is insufficient, output: [INSUFFICIENT_DATA_ERROR] instead of guessing."*

Αυτή η προσέγγιση εξασφαλίζει ότι το Vault είναι κατάλληλο για **Enterprise-level** εφαρμογές όπου η ακρίβεια είναι το παν.