# PricePedia

Prezzi, previsioni e analisi di materie prime, semilavorati e commodity,
direttamente nella tua chat. Il plugin collega l'assistente al server MCP di
[PricePedia](https://www.pricepedia.it/) e aggiunge una skill che spiega come
usarne gli strumenti.

## Installazione

Cerca **PricePedia** nella directory dei plugin di Claude o di ChatGPT e
installalo. In Claude Code puoi installarlo anche direttamente da GitHub:

```
/plugin install pricepedia --marketplace tecnici-studiabo/pricepedia-claude-plugin
```

## Cosa puoi chiedere

- Com'è andato il prezzo del rame negli ultimi 12 mesi?
- Quali sono le ultime notizie sul mercato del petrolio?
- Quali prezzi hanno risentito delle sanzioni alla Russia?

## Strumenti

- `search_products`: cerca i prodotti per nome, codice o codice doganale.
- `get_series`: legge la serie storica di un prodotto.
- `get_metadata`: legge le date di aggiornamento dei dataset.
- `search_magazine`, `get_article`: cercano e leggono gli articoli del Magazine.
- `get_favorites`: legge i prodotti preferiti dell'utente.

## Configurazione

Non serve installare nulla: il plugin si collega a
`https://www.pricepedia.it/pricepedia/mcp`. Il Magazine e le serie free sono
consultabili senza account. Per le banche dati del tuo abbonamento collega il
tuo account PricePedia quando l'assistente te lo chiede (accesso OAuth in sola
lettura).

## Privacy

Informativa privacy: https://www.studiabo.it/PrivacyPlugin.html

## Licenza

GPL-3.0, vedi [LICENSE](LICENSE). Sviluppato da Studiabo SRL.
