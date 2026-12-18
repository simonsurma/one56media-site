# Panel zamówień reklamy one56 media - wgranie

Cel: https://www.one56media.com/zamowienie/

## Pliki w paczce

- `zamowienie/index.html` - samodzielny panel zamówień reklamy (fonty i ikony w środku, zero zapytań zewnętrznych).
- `index.html` - strona główna z linkiem "Zamów reklamę" w menu i w stopce (link prowadzi do `zamowienie/`).

## Wgranie do repo `simonsurma/one56media-site`

1. W repo utwórz folder `zamowienie` i wgraj do niego plik `index.html` z paczki (ścieżka: `zamowienie/index.html`).
2. Wgraj (podmień) `index.html` w katalogu głównym repo na plik z paczki.
3. Zacommituj zmiany (np. "Panel zamówień reklamy - /zamowienie").
4. Po chwili GitHub Pages opublikuje zmiany pod https://www.one56media.com/zamowienie/. Linki "Zamów reklamę" w menu i stopce strony głównej prowadzą do `zamowienie/` (względny link, działa też pod adresem github.io).

## Uwagi

- Panel działa też lokalnie po otwarciu `zamowienie/index.html` (linki `../index.html` zakładają strukturę folderów jak w repo).
- Wysyłka bez backendu: po kliknięciu "Wyślij zamówienie" pokazuje się pełna treść zamówienia + "Wyślij na WhatsApp" (+48 792 030 878), "Kopiuj treść" i "Otwórz w programie pocztowym" (info@one56media.com).
- W kodzie (początek skryptu) jest slot `CFG.endpoint`: pusty = tryb ręczny jak wyżej; po wpisaniu adresu URL zamówienia idą automatycznie (POST JSON), a ekran z treścią zostaje jako kopia.
- Linki do polityki prywatności i regulaminu prowadzą do `../index.html#/polityka` i `../index.html#/regulamin`.
- Cennik banerów: 1 szt. 29 zł netto, paczka 5 szt. 129 zł netto, od 5 szt. 22 zł/szt. netto. Kalkulator dla klienta liczy najniższą cenę (dla 5 szt. 110 zł).
- Numer zamówienia: `ZAM-RRRRMMDD-XXXX` (data + skrót). UTM z adresu strony trafia do treści zamówienia.
- Ukryte pole (honeypot) i zgoda RODO z walidacją są w formularzu.
