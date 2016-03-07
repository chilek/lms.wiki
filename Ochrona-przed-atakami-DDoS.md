# Ochrona przed atakami DDoS

W artykule zakładamy, że wszystkie elementy rozwiązania działają na pojedynczym urządzeniu sieciowym (router oparty o dowolną dystrybucję linuksa), ale nic nie stoi na przeszkodzie, żeby każdy z elementów rozwiązania funkcjonował na różnych urządzeniach.

## Flow Exporter

Jako element odpowiadający za eksport informacji o przepływach sieciowych wykorzystamy rozszerzenie netfiltra o nazwie **ipt_NETFLOW** [strona domowa projektu ipt-netflow](https://sourceforge.net/projects/ipt-netflow/). Oczywiście możliwe jest wykorzystanie innych rozwiązań sprzętowych, np. Cisco (**NetFlow**), Juniper (**sFlow**), itd.

1. Najnowszą wersję pobierzemy spod adresu [wskazującego najnowszą wersję oprogramowania](https://sourceforge.net/projects/ipt-netflow/files/latest/download). W kolejnych punktach zakładamy, że plik o nazwie **ipt-netflow-2.2.tgz** zostało pobrany do katalogu **/usr/src**.
2. Rozpakowujemy archiwum z kodem źródłowym:
 
 ```bash
 tar xf ipt-netflow-2.2.tgz
 ```
3. Kompilujemy i instalujemy rozszerzenie:

 ```bash
 ./configure --disable-snmp-agent
 make all install
 ```
 [Więcej informacji](https://github.com/aabc/ipt-netflow/blob/master/README#L67) na temat instalacji pakietu ipt-netflow.
4. Ładujemy moduł jądra:

 ```bash
 modprobe ipt_NETFLOW destination=127.0.0.1:2055 protocol=9 refresh_rate=1 active_timeout=1
 ```
 Zakładamy, że informacje o przepływach będą wysyłane do Flow Collectora zlokalizowanego pod adresem **127.0.0.1** port **2055**, używanym protokołem będzie **NetFlow** w wersji **9**, zaś uaktualnienia informacji o przepływach sieciowych będą wysyłane co 1 sekundę.
5. Dodajemy regułę netfiltra aktywującą zbieranie informacji o przepływach sieciowych:
 
 ```bash
 iptables -t raw -A PREROUTING -j NETFLOW
 ```

## Flow Collector


