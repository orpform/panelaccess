# FOSSR ORP-F1 | Portale statico GitHub Pages

## Contenuto
- `index.html`: sei sezioni del modulo, campi e allegati.
- `style.css`: interfaccia responsive e regole di stampa del form.
- `app.js`: controlli, ricevuta PDF A4 multipagina, numero pratica e invio dati Web3Forms.

## Prima di pubblicare
1. Registrare e verificare **orp@fossr.eu** come destinatario su https://web3forms.com/ e ottenere la Access Key.
2. In `index.html` sostituire `WEB3FORMS_ACCESS_KEY` con la chiave effettiva.
3. Caricare i quattro file nella radice del repository GitHub.
4. Aprire **Settings > Pages > Build and deployment > Deploy from a branch**, selezionare `main` e `/ (root)`, quindi salvare.
5. Provare il modulo con dati di test e controllare la ricezione della mail.

## Limiti importanti
- Il PDF viene scaricato **solo dopo** una risposta di successo da Web3Forms. Non viene inviato come allegato.
- I file PDF caricati sono validati nel browser e **non inviati** a Web3Forms: la mail contiene soltanto i loro nomi. Conservare e trasmettere gli allegati mediante un canale autorizzato. Non dichiarare la pratica completa finché gli allegati richiesti non sono stati acquisiti.
- `ORP-F1-AAAA-NNN` è un **identificativo locale casuale**, non un progressivo annuale garantito: possono verificarsi duplicati. Un progressivo ufficiale richiede un backend/database.
- Gli stati T1-T5 nel PDF sono informativi e non sono aggiornati da un workflow reale.
- Il form segue i campi ricostruiti dalla conversazione, **non verificati riga per riga sul documento originale**. Prima dell'uso istituzionale confrontare etichette, informative e dichiarazioni con il DOCX ufficiale.
- Per trattare dati personali, verificare privacy, base giuridica, responsabili del trattamento e condizioni del servizio prima della pubblicazione.

## Dominio personalizzato
In GitHub Pages impostare **Custom domain** e configurare il CNAME nel pannello DNS del provider. Verificare HTTPS prima di distribuire il link.

## Logo e bande istituzionali
- `logo-fossr-orp.png` è il logo fornito, visualizzato sopra il form e inserito nel PDF se disponibile.
- Sotto il form sono presenti una banda sfumata arancio-azzurro-blu e una banda blu uniforme.
- Colori: `#eb670a`, `#2070ab`, `#87c3ef`, `#515151`.
- Caricare **anche il file PNG** insieme ai quattro file del progetto su GitHub Pages.
