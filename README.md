# Orologio iOS (progetto Xcode)

Questo è un wrapper iOS nativo basato su WKWebView: include il sito originale nella cartella `Orologio/Web` e richiede a iOS di nascondere la status bar e gli overlay di sistema.

## Per provarlo
1. Serve un Mac con Xcode installato.
2. Apri `Orologio.xcodeproj`.
3. Collega l'iPhone 11 via cavo o Wi-Fi e abilita Developer Mode se richiesto.
4. In Signing & Capabilities seleziona il tuo Team Apple e usa un Bundle Identifier univoco.
5. Seleziona iPhone 11 come destinazione e premi Run.

La compilazione, la firma e l'installazione richiedono Xcode e un Mac. Questo ZIP non è un IPA già installabile e non è una pubblicazione App Store.

## Nota sulla modalità a schermo intero
L'app è un'app iOS nativa che ospita la pagina in WKWebView. La richiesta di nascondere status bar e overlay è impostata nel progetto. La conferma finale va fatta sul dispositivo reale; iOS mantiene comunque i propri gesti di sistema e può mostrare temporaneamente elementi di sistema in alcune interazioni.
