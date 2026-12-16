MOJE GODZINY — PWA, wersja 0.1

Instalacja na iPhonie:
1. Rozpakuj ZIP na komputerze.
2. Utwórz repozytorium publiczne w GitHub (np. moje-godziny). Umieść wszystkie pliki aplikacji w katalogu głównym repozytorium, a nie w dodatkowym podfolderze. Nie umieszczaj tam swoich kopii JSON ani CSV.
3. W repozytorium otwórz Settings > Pages, wybierz Deploy from a branch, main i /(root), następnie Save.
4. Gdy GitHub Pages udostępni adres HTTPS, otwórz go w Safari na iPhonie. W menu udostępniania wybierz Dodaj do ekranu początkowego (jeśli pojawi się opcja otwierania jako aplikacja internetowa, włącz ją).
5. Uruchom aplikację z ikony przy połączeniu z internetem, aby pobrała pliki. Potem sprawdź, czy działa w trybie samolotowym.

Test na komputerze: w katalogu aplikacji uruchom `python -m http.server 8000`, a w przeglądarce otwórz http://localhost:8000. Samo otwarcie index.html z dysku nie umożliwi pełnej obsługi PWA/offline.

Dane: aplikacja nie wysyła wpisów do serwera. Dane przechowuje localStorage dla danego adresu aplikacji. Kopię JSON należy regularnie zapisywać w Plikach/iCloud Drive. Zmiana adresu, wyczyszczenie danych witryny lub odinstalowanie może oznaczać utratę danych. Publiczne repozytorium zawiera kod i domyślne wartości profilu, nie wpisy zapisane na telefonie. Jeśli nie chcesz ujawniać domyślnych zarobków, zmień w app.js wartość salary:7500 przed publikacją, a na telefonie ustaw swoją stawkę.

Kalkulacja: pełna miesięczna podstawa brutto + nadgodziny (domyślnie po 8 h w dni robocze x1.5, weekendy i święta x2). Stawkę godzinową wyznacza podstawa / norma godzin miesiąca. Norma automatyczna uwzględnia polskie święta, także sobotnie, i można ją nadpisać. Wolne płatne nie obniża podstawy; nieobecność niepłatna jest potrącana w uproszczony sposób. Brak wpisów nie zmniejsza prognozy pełnej podstawy. Netto to przybliżenie bez PIT i PPK, bez uwzględnienia limitu ulgi dla młodych. Zmiany profilu przeliczają również stare miesiące. Jeden wpis na dzień, nie ma jeszcze automatycznego naliczania dodatków nocnych ani złożonych zasad rozliczeń. Aplikacja nie stanowi oficjalnej listy płac.

Testy: sprawdzono składnię JavaScript, kalkulację godzin, nadgodzin i normy oraz walidację danych. Środowisko testowe zablokowało uruchomienie przeglądarki z lokalnym adresem, dlatego instalacja na iOS i tryb offline wymagają praktycznego sprawdzenia.
