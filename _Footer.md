Moduły projektu:

Sensors : pobieranie informacji z sensorów za pomocą pluginu AWARE

- http://www.awareframework.com/ 

http://www.awareframework.com/creating-a-standalone-application/

Sensory do wykorzystania:
- lokalizacja
- pogoda (tylko jeśli mamy lokalizację)
- zużycie baterii
- ekran
- wifi
- aplikacje

Z czego możemy skorzystać przy pomocy AWARE?

GUI:
- narysować poszególne ekrany (główny ekran, ustawienia, wykresy, pomoc)
- główny ekran :
 - włączenie sensorów (toggle)
 - włączenie uczenia?
 - wyświetlenie wyników uczenia?

Baza danych/ IO
- jak zapisujemy dane z sensorów i dane na temat uczenia? ile ważą?
- czy robimy to w bazie danych na serwerze

Konfiguracja:
- z jakich sensorów korzystamy?
- z jakim odświeżaniem
- ustawienia filtracji
- konfiguracja profili (jak. np. Profile Scheduler)
- zapis danych
- kasowanie profili

Logika:
- wczytanie i spreparowanie danych z sensorów, żeby pasowały do algorytmu uczącego
- service, który będzie uczył się profili z danych z sensorów
 - jak? co jest tutaj zmienną decyzyjną? -> profil
 - jak wskażemy mu przykłady uczące? musimy otagować jakieś początkowe dane, czy np. aplikacja będzie odpytywać użytkownika o profil co jakiś czas?

Statystyki:
- wykresy zużycia sensorów
- wizualizacja konfiguracji profilów