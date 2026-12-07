# German Find Anything search

German uses the same language framework as [Dutch search](dutch-search.md). Translation, Ollama, language selection and the environment variables work the same way. To enable offline German search, add this to `config.yaml` and restart Keystone.

```yaml
search:
  language: de
  translation:
    enabled: true
    backend: dictionary
```

| Example | What Keystone searches for |
| --- | --- |
| `rotes Auto`, `weißer Transporter` | Red car, white van |
| `Person mit blauer Jacke`, `Frau mit Hut` | Person wearing a blue jacket, woman wearing a hat |
| `Paketbote stellt ein Paket ab` | Delivery person dropping off a package |
| `Person, die zur Haustür läuft` | Person walking to the front door |
| `Fuchs im Garten letzte Nacht` | Fox in the garden, from 18:00 yesterday through 06:00 today, up to the current time |
| `schwarze Katze gestern` | Black cat, during yesterday in the controller's timezone |
| `rotes Auto gestern zwischen 14 und 16 Uhr` | Red car, yesterday between 14:00 and 16:00 |
| `Hund zwischen 7 und 9 Uhr abends` | Dog, today between 19:00 and 21:00 |
| `Transporter am 03.12.2026`, `Transporter gestern um halb vier` | Van on 3 December 2026, or within five minutes of 03:30 yesterday |

Other supported expressions include `heute`, `vorgestern`, `heute Morgen`, `heute Abend`, `gestern früh`, `diese Woche`, `letztes Wochenende`, `in den letzten zwei Stunden`, `vor drei Tagen`, `seit 3 Stunden`, `letzten Montag`, `Montagabend`, `von Montag bis Mittwoch`, `am 2. Dezember` and `im November`. Dates are day first and accept `.`, `-` or `/` as separators. Date ranges such as `vom 2. bis 5. Oktober` are supported as well.

Only a number followed by `Uhr`, with minutes, with `halb` or with a part of the day such as `abends` is a clock time. So `14.30 Uhr` is never read as a date, `von 2 bis 5 Oktober` stays a date range, and a bare `um 3` is left in the search text.

A part of the day applies to a 12-hour clock: `gestern Abend um 8 Uhr` selects 19:55–20:05 yesterday, `heute Abend zwischen 7 und 9 Uhr` selects 19:00–21:00, and `nachts zwischen 11 und 2 Uhr` the most recent night from 23:00 to 02:00. A leading zero (`08:00`) or an hour after 12 makes the time explicit. A clock that contradicts its part of the day, as in `heute Morgen um 20 Uhr` or `heute Abend um 08:00`, returns a query error, as in Dutch search.

Calendar cutoffs use controller-local days, like the Dutch ones. `vor 2. März` and `bis 2. März` end at the start of March 2, `seit` or `ab 2. März` start at the start of that day, and `nach 2. März` starts at the following midnight. `seit gestern` and `seit Montag` run up to now, and `bis vor 3 Tagen` ends at the start of the day three days ago. `vor 3 Tagen` on its own is that single day.

- The dictionary covers common camera objects, colours with their adjective endings, clothing, animals, actions and separable verbs. Spellings without umlauts or ß, such as `weisser` or `Strasse`, work as well. Verbs at the end of a relative clause move next to the subject before translation.
- German capitalises every noun, so a capitalised phrase containing a known camera term is treated as a description, not as a name. Configured vehicle nicknames and quoted text stay unchanged, as in `rotes Auto "Schwarze Katze"`.
- `language: auto` checks Dutch first and German second. Words that also read as English, such as `Auto`, `kind`, `die` or `Hut`, are not enough on their own to select German. For consistently German searches, use `language: de`.
