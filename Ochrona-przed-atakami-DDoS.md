# Ochrona przed atakami DDoS

W artykule zakładamy, że wszystkie elementy rozwiązania działają na pojedynczym urządzeniu sieciowym (router oparty o dowolną dystrybucję linuksa), ale nic nie stoi na przeszkodzie, żeby każdy z elementów rozwiązania funkcjonował na różnych urządzeniach.

## Flow Exporter

Jako element odpowiadający za eksport informacji o przepływach sieciowych wykorzystamy rozszerzenie netfiltra o nazwie **ipt_NETFLOW** [strona domowa projektu ipt-netflow](https://sourceforge.net/projects/ipt-netflow/). Oczywiście możliwe jest wykorzystanie innych rozwiązań, np. Cisco (**NetFlow**), Juniper (**sFlow**), itd.

1. Najnowszą wersję pobierzemy [spod adresu](https://sourceforge.net/projects/ipt-netflow/files/latest/download). W kolejnych punktach zakładamy, że plik o nazwie **ipt-netflow-2.2.tgz** został pobrany do katalogu **/usr/src**.
2. Rozpakowujemy archiwum z kodem źródłowym:
 
 ```bash
 tar xf ipt-netflow-2.2.tgz
 ```
3. Kompilujemy i instalujemy rozszerzenie:

 ```bash
 cd ipt-netflow-2.2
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

Jako element odpowiadający za kolekcjonowanie i jednoczesne agregowanie informacji o przepływach sieciowych użyjemy oprogramowania [pmacct](http://www.pmacct.net).

1. Najnowszą wersję pobierzemy [spod adresu](http://www.pmacct.net/#downloads). W kolejnych punktach zakładamy, że plik o nazwie **pmacct-1.5.3.tar.gz** został pobrany do katalogu **/usr/src**.
2. Rozpakowujemy archiwum z kodem źródłowym:
 
 ```bash
 tar xf pmacct-1.5.3.tar.gz
 ```
3. Kompilujemy i instalujemy oprogramowanie:
 
 ```bash
 cd pmacct-1.5.3
 ./configure --disable-debug
 make install
 ```
 [Więcej informacji](https://github.com/pmacct/pmacct/blob/master/INSTALL) na temat instalacji oprogramowania pmacct.
4. Przygotowujemy plik konfiguracyjny daemona **nfacctd**, który będzie odpowiadał za:
 * przyjmowanie strumienia informacji o przepływach sieciowych w oparciu o protokół NetFlow,
 * agregowanie informacji o przepływach do poziomu docelowych i źródłowych adresów IP używanych w sieci lokalnej.
 Przykładowy plik konfiguracyjny:
 ```
 debug: false
 daemonize: true
 plugin_buffer_size: 16384
 nfacctd_port: 2055
 aggregate[inbound]: dst_host
 aggregate[outbound]: src_host
 aggregate_filter[inbound]: dst net 192.168.0.0/16 or dst net 172.16.0.0/12 or dst net 10.0.0.0/8
 aggregate_filter[outbound]: src net 192.168.0.0/16 or src net 172.16.0.0/12 or src net 10.0.0.0/8
 plugins: memory[inbound], memory[outbound]
 imt_path[inbound]: /tmp/pmacct_inbound.pipe
 imt_path[outbound]: /tmp/pmacct_outbound.pipe
 ```
 
5. Uruchamiamy daemona nfacctd poniższym poleceniem (zakładamy, że plik konfiguracyjny z punktu 4 został zapisany pod nazwą **/etc/nfacctd.conf**):
 ```bash
 nfacctd -f /etc/nfacctd.conf
 ```

6. Weryfikujemy poprawność konfiguracji NetFlow exportera i NetFlow collectora poniższymi poleceniami:
 ```bash
 # wyświetlenie liczników ruchu (pakiety i bajty danych) dla ruchu przychodzącego z internetu
 # agregacja do adresów IP z sieci lokalnej, pierwsze 10 generujące największy ruch
 pmacct -p /tmp/pmacct_inbound.pipe -O csv -s -T bytes,10 -E ' '
 # wyświetlenie liczników ruchu (pakiety i bajty danych) dla ruchu wychodzącego do internetu
 # agregacja do adresów IP z sieci lokalnej, pierwsze 10 generujące największy ruch
 pmacct -p /tmp/pmacct_outbound.pipe -O csv -s -T bytes,10 -E ' '
 ```
 Jeśli w terminalu wyświetlają się informacje podobne do poniższych oznacza to, że konfiguracja wykonana do tego momentu jest poprawna:
 ```
 DST_IP PACKETS BYTES
 10.0.0.2 4231279 6778268330
 10.0.0.3 33109 47048445
 10.0.0.4 16339 37389454
 10.0.0.5 5143 336621
 10.0.0.6 2652 180527
 10.0.0.7 2224 146959
 10.0.0.8 2245 146031
 10.0.0.9 1922 127714
 10.0.0.10 1311 82786
 10.0.0.11 1151 74642
 ```
 ```
 SRC_IP PACKETS BYTES
 10.0.0.2 141640 80048208
 10.0.0.3 53334 76081686
 10.0.0.4 77174 50209557
 10.0.0.5 22598 31600002
 10.0.0.6 29754 13851976
 10.0.0.7 15003 11163122
 10.0.0.8 251047 10469478
 10.0.0.9 180369 7857653
 10.0.0.10 145947 7407269
 10.0.0.11 93194 7102384
 ```