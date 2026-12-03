Zad. 1

Linie z log_attempts_total:

log_attempts_total{found="true"} 3.0
log_attempts_total{found="false"} 2.0

Wartości odczytane z panelu w Grafanie (Table view):
- found="true":  2026-12-03 13:51:30  4
- found="false": 2026-12-03 13:51:30  4

Etykietą licznika jest wyłącznie found, a nie hash_prefix, ze względów prywatności — metryki w Prometheusie i Grafanie są przeznaczone do monitoringu (często dostępnego szerzej niż logi), więc zapisywanie tam prefiksów skrótów sprawdzanych haseł ujawniałoby wrażliwe informacje o aktywności użytkowników. Drugim powodem jest kardynalność: found przyjmuje tylko 2 wartości (true i false). Po wykonaniu docker compose up -d --build log licznik w usłudze log resetuje się do zera (i pojawia się ponownie dopiero po pierwszych nowych próbach), ponieważ prometheus_client przechowuje wartości liczników wyłącznie w pamięci RAM procesu aplikacji, która znika po odtworzeniu kontenera.


Zad. 2

Zielone uruchomienie workflow z jobem build-log: 
(https://github.com/jakubstefanski/breach-checker/actions/runs/47110919894)

Wynik kroku Usługa log zapisała próbę z logu joba verify:
Run docker compose logs log | grep "'hash_prefix': '7c4a8'"
time="2026-12-03T13:02:00Z" level=warning msg="The \"GRAFANA_PASSWORD\" variable is not set. Defaulting to a blank string."
log-1  | log: {'time': '2026-12-03T13:02:00+00:00', 'hash_prefix': '7c4a8', 'found': True}


Backend traktuje usługę log jako pomocniczą i celowo wyłapuje błędy komunikacji w send_to_log, więc sama poprawna odpowiedź z /api/check nie wykryłaby awarii usługi log ani błędnego połączenia z nią. Sprawdzenie logu kontenera log w teście dymnym jest zatem konieczne, aby potwierdzić, że żądanie faktycznie dotarło do log i próba została zapisana.



Zad. 3

PS C:\Users\Jakub\metody_lab\breach-checker> curl.exe -sS -X POST -H "Content-Type: application/json" -d '{\"hash\":\"bc45408273d7e1914b741c3407b0b559764f7876\"}' http://localhost:8080/api/check
{
  "found": false
}

PS C:\Users\Jakub\metody_lab\breach-checker> docker compose exec redis redis-cli TTL bc45408273d7e1914b741c3407b0b559764f7876
(integer) 274

PS C:\Users\Jakub\metody_lab\breach-checker> docker compose exec redis redis-cli DEL bc45408273d7e1914b741c3407b0b559764f7876
(integer) 1

PS C:\Users\Jakub\metody_lab\breach-checker> curl.exe -sS -X POST -H "Content-Type: application/json" -d '{\"hash\":\"bc45408273d7e1914b741c3407b0b559764f7876\"}' http://localhost:8080/api/check
{
  "found": true
}

backend-1  | check: hash=bc454... cache=miss
backend-1  | 172.18.0.9 - - [03/Dec/2026 13:04:49] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454... cache=hit
backend-1  | 172.18.0.9 - - [03/Dec/2026 13:05:06] "POST /check HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [03/Dec/2026 13:05:17] "GET /health HTTP/1.1" 200 -
backend-1  | check: hash=bc454... cache=miss
backend-1  | 172.18.0.9 - - [03/Dec/2026 13:05:32] "POST /check HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [03/Dec/2026 13:05:48] "GET /health HTTP/1.1" 200 -
backend-1  | check: hash=bc454... cache=niedostępny
backend-1  | 172.18.0.9 - - [03/Dec/2026 13:05:51] "POST /check HTTP/1.1" 200 -


Backend nadal odpowiadał false, ponieważ przy pierwszym zapytaniu (cache=miss) funkcja find_cached zapisała wynik negatywny ("0") w Redisie z czasem życia CACHE_TTL = 300 s, więc po dopisaniu skrótu bezpośrednio do PostgreSQL kolejne żądanie trafiło w Redisie (cache=hit) i zwróciło nieaktualną wartość bez pytania bazy. Można temu zapobiec na dwa sposoby: stosować unieważnianie cache (usuwać lub aktualizować klucz w Redisie przy zmianie danych w bazie) albo znacznie skrócić CACHE_TTL (ewentualnie nie zapisywać w cache wyników negatywnych false). Gdyby w find_cached nie było bloku except redis.RedisError, zatrzymanie Redisa spowodowałoby nieprzechwycony wyjątek połączenia i zwracanie błędu HTTP 500 przez endpoint /api/check, czyli awaria opcjonalnego cache'a unieruchomiłaby całą usługę mimo sprawnej bazy danych.
