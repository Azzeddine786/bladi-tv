# SNRT EPG - status of the last run

- Run at: `2026-12-20T05:13:32Z` (schedule)
- Result: **OK - data published**
- Time zone: Africa/Casablanca, UTC offset now `+00:00` (tz database: pypi-tzdata 2026f)

| Channel | Extraction | Decision | Programmes | Day tabs | Unknown end | Notes |
|---|---|---|---|---|---|---|
| Al Aoula | error | kept_previous | 0 | 0 | 0 | ConnectionError: HTTPSConnectionPool(host='www.snrt.ma', port=443): Max retries exceeded with url: /fr/programmes/alaoula (Caused by ReadTimeoutError("HTTPSConnectionPool(host='www.snrt.ma', port=443): Read timed out. (read timeout=30)")) |
| Arryadia | error | error | 0 | 0 | 0 | page structure not recognised: cannot map 97 entries onto 6 day tabs |
| Tamazight | ok | published | 81 | 10 | 4 |  |
| Athaqafia | ok | published | 184 | 10 | 10 |  |
| Al Maghribia | error | error | 0 | 0 | 0 | page structure not recognised: cannot map 88 entries onto 10 day tabs |
| Assadissa | ok | published | 511 | 10 | 1 |  |
| Aflam TV | no_source | no_source | 0 | 0 | 0 | Not listed in the channel switcher or grille menu of snrt.ma (2026-12-13): no official schedule found. |
| Laâyoune TV | ok | published | 58 | 10 | 10 |  |

## Warnings
### Tamazight
- day panes inferred from the clock: the page structure offers no per-day container
- ven 11/12: entry 'fin des émissions' has no usable time ('1970-01-01 03:00:00'); not a programme
- sam 12/12: entry 'fin des émissions' has no usable time ('1970-01-01 03:00:00'); not a programme
- dim 13/12: entry 'fin des émissions' has no usable time ('1970-01-01 03:00:00'); not a programme
- lun 14/12: entry 'fin des émissions' has no usable time ('1970-01-01 03:00:00'); not a programme
- mar 15/12: entry 'fin des émissions' has no usable time ('1970-01-01 03:00:00'); not a programme
- mer 16/12: entry 'fin des émissions' has no usable time ('1970-01-01 03:00:00'); not a programme
- jeu 17/12: entry 'fin des émissions' has no usable time ('1970-01-01 03:00:00'); not a programme
- ven 18/12: entry 'fin des émissions' has no usable time ('1970-01-01 03:00:00'); not a programme
- sam 19/12: entry 'fin des émissions' has no usable time ('1970-01-01 03:00:00'); not a programme
### Athaqafia
- day panes inferred from the clock: the page structure offers no per-day container
### Assadissa
- day panes inferred from the clock: the page structure offers no per-day container
### Laâyoune TV
- day panes inferred from the clock: the page structure offers no per-day container
