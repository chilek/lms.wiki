## Warunki uczestnictwa w projekcie LMS Plus

Każdy uczestnik za opłatą miesięczną w wysokości 200 zł netto uzyskuje dostęp do prywatnego repozytorium git bazującego na publicznym repozytorium LMS-a. Przystąpienie do projektu jest możliwe na co najmniej rok. Po roku uczestnik może wycofać się z projektu za miesięcznym wypowiedzeniem.

## Korzyści uczestnika projektu

Uczestnik uzyskuje dostęp do specjalnej gałęzi stabilnej LMS oraz utrzymywanych na bieżąco dodatków do publicznie dostępnej gałęzi LMS (lista wszystkich obecnie dostępnych dodatków jest dostępna poniżej i aktualizowana na bieżąco).
Wszystkie dodatki przechowywane są w odrębnych gałęziach systemu kontroli wersji git. Dzięki temu możliwe jest
sprawne zarządzanie dodatkami udostępnianymi w ramach projektu poprzez wykonywanie półautomatycznych synchronizacji zachodzących zmian w kodzie. Dokumentację systemu git znajdziemy pod adresem [https://git-scm.com/doc](https://git-scm.com/doc). Uczestnicy projektu są traktowani przez opiekuna projektu LMS Plus priorytetowo i uzyskują odpowiedzi na pytania techniczne w pierwszej kolejności przed resztą społeczności internetowej. Nasze rozwiązania oparte są na kilkunastu latach doświadczeń w programowaniu w środowisku sieciowym (m.in. uczestnictwo w projektach Kadu oraz LMS). Gwarantujemy zadowolenie i najwyższą technicznie
jakość obsługi.

## Dołączenie do projektu LMS Plus

Zapraszamy do dołączenia do projektu LMS Plus - można to zrobić wysyłając maila na adres [biuro@chilan.com](mailto:biuro@chilan.com?subject=projekt LMS Plus) o następującej treści:
 1. Dane firmy do wystawianych faktur.
 2. Adres email na który będą automatycznie wysyłane faktury.
 3. Adres email do zapisania na listę mailingową LMS Plus.
 4. Nazwa konta w systemie github.com (konto trzeba utworzyć samodzielnie).

[Regulamin projektu LMS Plus](https://www.chilan.com/lms-plus/lms-plus-regulamin.pdf)

## Dostęp do repozytorium projektu LMS Plus

 1. [Przygotować parę kluczy ssh umożliwiających dostęp do repozytorium](https://help.github.com/articles/generating-ssh-keys/).
 2. Dla wygody warto dopisać informacje o dostępie ssh do github w lokalnym pliku **~/.ssh/config**:

 ```
 Host github.com
        User git
        Hostname github.com
        PreferredAuthentications publickey
        IdentityFile /katalog_domowy_użytkownika/.ssh/nazwa_pliku_z_kluczem_prywatnym
 ```
 3. Wykonać lokalną kopię repozytorium dla gałęzi master w lokalnym katalogu lms:

 ```bash
 git clone git@github.com:chilek/lms-plus.git lms
 ```

## Spis gałęzi repozytorium projektu LMS Plus

**Uwaga: linki poniżej są dostępne wyłącznie dla uczestników projektu!**

[gałąź główna (klon publicznie dostępnej gałęzi master)](https://github.com/chilek/lms-plus/tree/master)

[gałąź stabilna](https://github.com/chilek/lms-plus/tree/stable)

[wtyczka: obsługa gpon urządzeń firmy ZTE](https://github.com/chilek/lms-plus/tree/gpon-zte)

![Informacje o końcówce](https://www.chilan.com/lms-plus/screenshots/gpon-zte - informacje onu.png)
![Lista końcówek](https://www.chilan.com/lms-plus/screenshots/gpon-zte - lista onu.png)
![model końcówki](https://www.chilan.com/lms-plus/screenshots/gpon-zte - model onu.png)
![nowa końcówka](https://www.chilan.com/lms-plus/screenshots/gpon-zte - nowe onu.png)

[wtyczka: obsługa gpon urządzeń firmy Dasan](https://github.com/chilek/lms-plus/tree/gpon-dasan)

[wtyczka: obsługa platformy VoIP Hiperus C5](https://github.com/chilek/lms-plus/tree/hiperus)

[wtyczka: obsługa platformy IPTV Jambox](https://github.com/chilek/lms-plus/tree/jambox)

![Konfiguracja](https://www.chilan.com/lms-plus/screenshots/jambox - konfiguracja.png)
![Lista STB](https://www.chilan.com/lms-plus/screenshots/jambox - lista stb.png)
![Pakiety TV](https://www.chilan.com/lms-plus/screenshots/jambox - pakiety.png)
![Zdarzenia billingowe](https://www.chilan.com/lms-plus/screenshots/jambox - zdarzenia billingowe.png)

[wtyczka: obsługa platformy Nettelekom (w przygotowaniu)](https://github.com/chilek/lms-plus/tree/nettelekom)

[kreator umów oparty o schematy promocyjne](https://github.com/chilek/lms-plus/tree/contract-promo)

![Formularz](https://www.chilan.com/lms-plus/screenshots/umowy-promocyjne-formularz.png)
![Konfiguracja](https://www.chilan.com/lms-plus/screenshots/umowy-promocyjne-konfiguracja.png)

[raporty WWPE do UKE](https://github.com/chilek/lms-plus/tree/uke)

[wtyczka: obsługa magazynu](https://github.com/chilek/lms-plus/tree/stock)

[wtyczka: integracja z systemem PLICBD2](https://github.com/chilek/lms-plus/tree/plicbd)

![Informacje o sprawie](https://www.chilan.com/lms-plus/screenshots/plicbd2 - informacje o sprawie.png)
![Konfiguracja](https://www.chilan.com/lms-plus/screenshots/plicbd2 - konfiguracja.png)
![Lista spraw](https://www.chilan.com/lms-plus/screenshots/plicbd2 - lista spraw.png)
![Nowa sprawa](https://www.chilan.com/lms-plus/screenshots/plicbd2 - nowa sprawa.png)
![Zmiana numeru rutingowego](https://www.chilan.com/lms-plus/screenshots/plicbd2 - zmiana numeru rutingowego.png)
![Zwrot numeru](https://www.chilan.com/lms-plus/screenshots/plicbd2 - zwrot numeru.png)

[wtyczka: integracja ze speedtest.pl](https://github.com/chilek/lms-plus/tree/speedtest)

![Informacje o komputerze](https://www.chilan.com/lms-plus/screenshots/speedtest - informacje o komputerze.png)
![Panel abonencki](https://www.chilan.com/lms-plus/screenshots/speedtest - panel abonencki.png)

[wtyczka: statystyki w oparciu o pakiet narzędziowy RRDTOOL](https://github.com/chilek/lms-plus/tree/rrdstats)

![Okno powitalne](https://www.chilan.com/lms-plus/screenshots/rrdstats - okno powitalne.png)
![Statystyki komputera](https://www.chilan.com/lms-plus/screenshots/rrdstats - statystyki komputera.png)
![Wybrany komputer - ostatnia godzina](https://www.chilan.com/lms-plus/screenshots/rrdstats - wybrany komputer - ostatnia godzina.png)
![Wybrany komputer - ostatnie 6 godzin](https://www.chilan.com/lms-plus/screenshots/rrdstats - wybrany komputer - ostatnie 6 godzin.png)
![Zbiorcze - ostatnia godzina](https://www.chilan.com/lms-plus/screenshots/rrdstats - zbiorcze - ostatnia godzina.png)

[wtyczka: integracja telewizji Evio](https://github.com/chilek/lms-plus/tree/evio)

[dodatkowe skrypty integracyjne](https://github.com/chilek/lms-plus/tree/backend-scripts)

Uwaga! Dziennik/archiwum transakcji został już zintegrowany z publicznie dostępną gałęzią LMS.