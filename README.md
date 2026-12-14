# Forex Intraday Scanner — MVP

Versione iniziale PWA per iPhone.

## Cosa fa
- Legge candele Forex M5 da Twelve Data.
- Ricostruisce M15 e H1 sul dispositivo.
- Applica un filtro tecnico sperimentale EMA20/EMA50, RSI, MACD e ATR.
- Mostra BUY / SELL / ATTENDI, ingresso indicativo, SL e TP (target 2R).
- Copia la proposta per l'inserimento manuale in MetaTrader 5.

## Limiti importanti
- Non invia ordini a MT5.
- Non garantisce segnali profittevoli.
- Il conto può essere impostato in EUR (predefinito) o USD. Per calcolare il lotto, inserire per ogni segnale il valore monetario di 1 pip per 1 lotto standard, nella valuta del conto, ricavato dalle specifiche del simbolo in Vantage/MT5. La formula usa rischio = saldo × 1% e arrotonda il volume per difetto a step di 0,01; verificare sempre volume minimo/step e tick value del simbolo prima dell'invio.
- La scansione automatica funziona solo mentre la pagina resta aperta e visibile; iOS sospende le attività in background.
- La chiave Twelve Data viene mantenuta solo in sessionStorage durante la sessione del browser. Le richieste API partono direttamente dall'iPhone. Non condividere la chiave o il sito pubblico con altri: una chiave usata nel browser non è un segreto server-side.
- Le soglie e la strategia sono un prototipo da validare con backtest e conto demo.

## Pubblicazione
Caricare tutti i file in un repository GitHub e attivare GitHub Pages su HTTPS. Aprire il link in Safari su iPhone > Condividi > Aggiungi alla schermata Home.
