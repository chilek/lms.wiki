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

 # wyświetlenie liczników ruchu (pakiety i bajty danych) dla ruchu wychodzącego do internetu
 # agregacja do adresów IP z sieci lokalnej, pierwsze 10 generujące największy ruch
 pmacct -p /tmp/pmacct_outbound.pipe -O csv -s -T bytes,10 -E ' '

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
 Jeśli w terminalu wyświetlają się informacje podobne do powyższych, oznacza to, że konfiguracja wykonana do tego momentu jest poprawna.

## Skrypty wykrywające ataki

Skrypty tutaj opisywane umożliwiają automatyzację blokady ruchu kierowanego do atakowanego IP (**ddos-detect.sh**) oraz tymczasowe zamaskowanie atakowanego adresu IP poprzez NAT adresem ze zbioru zapasowych adresów IP (**dynamic-nat.sh**).

1. Skrypt **ddos-detect.sh** uruchomiony np. w sesji screen monitoruje stany liczników **nfacctd** i jeśli któryś z liczników przekracza zdefiniowane progi to:
 - dodaje atakowany adres IP jako prefiks o długości 32 bitów do rozgłaszanych przez bgp sieci IP z właściwościami określonymi route-mapą określoną zmienną konfiguracyjną **BLACKHOLE_ROUTE_MAP** (zakładamy wykorzystanie w tym celu lokalnej instalacji daemona bgpd **quagga**, jednak nie powinno być problemu ze zintegrowaniem rozwiązania z daemonem bgpd **bird**, jak również z dowolnym daemonem bgpd działających na innym urządzeniu niż opisywany skrypt),
 - dodaje atakowany adres IP do ipset o nazwie **blackhole** (dzięki temu ruch wchodzący w skład ataku nie obciąża procesora w atakowanym routerze),
 - wysyła powiadomienie o ataku na wskazane adresy email (korzystając z bramki mail2sms lub skryptu **sendsms** z pakietu **smstools** można również skonfigurować powiadamianie sms-ami),
 - poprzez opcjonalne uruchomienie skryptu **dynamic-nat.sh** maskuje atakowany adres IP, dzięki czemu abonent korzystający z atakowanego IP nadal może korzystać z dostępu do internetu.
 
 ```bash
 #!/bin/bash
 
 # (c) 2016 by Tomasz Chiliński <tomasz.chilinski@chilan.com>
 
 PATH="/bin:/sbin:/usr/bin:/usr/sbin"
 
 if [ $# -ne 1 ]; then
 	echo "$0: Syntax error!"
 	exit 1
 fi
 
 if [ ! -f "$1" ]; then
 	echo "$0: File $1 does not exist!"
 	exit 2
 fi
 
 CONFIG_FILE="$1"
 CWD="`dirname $(readlink -f $0)`"
 
 ionice -c 3 -p $$
 renice -n 19 -p $$
 
 while (true); do
 	. ${CONFIG_FILE}
 
 	export NAT_FILE NORMAL_NAT_FILE DYNAMIC_NAT_FILE DYNAMIC_NAT_ADDRESSES
 
 	if [ -s ${TIMESTAMP_FILE} ]; then
 		last_timestamp=$(cat ${TIMESTAMP_FILE})
 	else
 		last_timestamp=0
 	fi
 
 	timestamp=$(date +%s)
 	echo ${timestamp} >${TIMESTAMP_FILE}
 
 	time_interval="$((${timestamp}-${last_timestamp}))"
 	if [ ${time_interval} -gt 60 -o ${time_interval} -eq 0 ]; then
 		continue
 	fi
 
 	pmacct -p ${PMACCT_PIPE} -O csv -s -T bytes,10 -e -E' ' |grep "^[0-9]" \
 		|while read ip packets bytes; do
 			bitrate="$((${bytes}*8/${time_interval}))"
 			pps="$((${packets}/${time_interval}))"
 			if (( $bitrate > ${THROUGHPUT_THRESHOLD} && $pps > ${PACKET_THRESHOLD} )); then
 				if echo $ip |grep -q "^10\.168\."; then
 					regexp=$(echo $ip |sed 's/\./\\./g')
 					ip=`grep " $regexp " /etc/local.d/pub_ip.sh |sed -e 's/.\+--to-source\s\+\(.\+\)$/\1/g'`
 					if [ -z "$ip" ]; then
 						continue
 					fi
 				fi
 				ipset -q test blackhole $ip || {
 					echo "$ip: $(($bitrate/1024)) Kibit/s" >>${LOG_FILE}
 					ipset add blackhole $ip timeout $((900+$RANDOM/50))
 				}
 			fi
 		done
 
 	QUAGGA_IP_LIST="$(vtysh -c "show running-config" |grep "network.\+${BGP_BLACKHOLE_ROUTE_MAP}" |awk '{print $2;}' |cut -d"/" -f1 |sort)"
 	LINUX_IP_LIST="$(ipset list blackhole |grep "^[0-9]" |awk '{print $1;}' |sort)"
 
 	diff --unchanged-line-format "" --old-line-format "%L" --new-line-format "" \
 		<(echo ${QUAGGA_IP_LIST} |tr ' ' '\n') <(echo ${LINUX_IP_LIST} |tr ' ' '\n') \
 		|grep -v "^$" |while read ip; do
 			vtysh -c "conf t" -c "router bgp ${OUR_ASN}" -c "no network ${ip}/32"
 			echo "${ip} has been removed from blackhole." >>${LOG_FILE}
 			if [ -x ${CWD}/dynamic-nat.sh ]; then
 				${CWD}/dynamic-nat.sh del ${ip}
 			fi
 		done
 
 	diff --suppress-common-lines --unchanged-line-format "" --old-line-format "" --new-line-format "%L" \
 		<(echo ${QUAGGA_IP_LIST} |tr ' ' '\n') <(echo ${LINUX_IP_LIST} |tr ' ' '\n') \
 		|grep -v "^$" |while read ip; do
 			vtysh -c "conf t" -c "router bgp ${OUR_ASN}" -c "network ${ip}/32 route-map ${BGP_BLACKHOLE_ROUTE_MAP}"
 			echo "${ip} has been added to blackhole." >>${LOG_FILE}
 			if [ -x ${CWD}/dynamic-nat.sh ]; then
 				${CWD}/dynamic-nat.sh add ${ip}
 			fi
 		done
 
 	if [ -s ${LOG_FILE} ]; then
 		mail -s "[Firma] DDoS attack" ${MAILTO} <${LOG_FILE}
 	fi
 
 	rm -f ${LOG_FILE}
 
 	sleep 5
 done
 ```
 Skrypt wymaga przy uruchomieniu podania parametru stanowiącego nazwę pliku zawierającego jego ustawienia konfiguracyjne. Przykładowy plik konfiguracyjny przedstawiamy poniżej (można go zapisać np. pod nazwą **/etc/sysconfig/ddos**):
 
 ```bash
 LOG_FILE="/tmp/ddos-detect-pmacct.log"
 TIMESTAMP_FILE="/tmp/ddos-detect-timestamp"
 NAT_FILE="/tmp/ddos-nat"
 NORMAL_NAT_FILE="/tmp/ddos-normal-nat"
 DYNAMIC_NAT_FILE="/tmp/ddos-dynamic-nat"

 # ataki DDoS wykrywamy w tej konfiguracji dla ruchu przychodzącego z internetu
 PMACCT_PIPE="/tmp/pmacct_inbound.pipe"
 # nasz numer systemu autonomicznego (ASN)
 OUR_ASN="200000"
 # nazwa route-map'y znakującej prefiksy bgp communities wskazujące blackholing prefiksu
 BGP_BLACKHOLE_ROUTE_MAP="FIRMA-BLACKHOLE"
 # adresy email na które wysyłane są powiadomienia
 MAILTO="-c admin@firma.pl,0048666666666@firma.pl, biuro@firma.pl"
 # próg przepustowości w kbit/s przypadający na każdy adres IP określający poziom ruchu,
 # który jest traktowany jako atak DDoS (w przykładzie 100 Mbit/s)
 THROUGHPUT_THRESHOLD="100000000"
 # próg liczby pakietów na sekundę przypadający na każdy adres IP,
 # który jest traktowany jako atak DDoS (w przykładzie 10 pakietów na sekundę)
 PACKET_THRESHOLD="10000"
 # zapasowe adresy IP używane do maskowania atakowanych IP
 DYNAMIC_NAT_ADDRESSES="
 	1.1.1.1
 	1.1.1.2
 	1.1.1.3
 	1.1.1.4
 	1.1.1.5
 	1.1.1.6
 	1.1.1.7
 	1.1.1.8
 	1.1.1.9
 "
 ```
2. Skrypt **dynamic-nat.sh** odpowiadający za maskowanie poprzez NAT atakowanych adresów IP. Skrypt powoduje, żeabonent korzystający z dostępu do internetu na atakowanym IP uzyskuje tymczasowy adres ze zbioru adresów zapasowych IP i nadal może korzystać z dostępu do internetu.
 
 ```bash
 #!/bin/bash
 
 # (c) 2016 by Tomasz Chiliński <tomasz.chilinski@chilan.com>
 
 PATH="/bin:/sbin:/usr/bin:/usr/sbin"
 LOCK_FILE="/tmp/dynamic-nat.lock"
 
 if (( $# != 2 )); then
 	echo "$0: Syntax error!"
 	exit 1
 fi
 
 if echo $1 |grep -qv "^\(add\|del\)$" 2>/dev/null; then
 	echo "$0: Bad command $1!"
 	exit 2
 fi
 
 if echo $2 |grep -qv "^\([0-9]\{1,3\}\.\)\{3\}[0-9]\{1,3\}$" 2>/dev/null; then
 	echo "$0: Bad ip address syntax: $2!"
 	exit 3
 fi
 
 COMMAND="$1"
 IP="$2"
 
 function find_first_free() {
 	local ip
 	for ip in ${DYNAMIC_NAT_ADDRESSES}; do
 		if [ ! -s ${DYNAMIC_NAT_FILE} ] || grep -qv "\s${ip}$" ${DYNAMIC_NAT_FILE} 2>/dev/null; then
 			echo ${ip}
 			break;
 		fi
 	done
 }
 
 (
 	if flock 200; then
 		iptables-save -t nat |grep "^-A\s\+SNAT_" >${NAT_FILE}
 		gawk '/^-A[[:blank:]]+SNAT_(PUB|PRIV)/ { print $4, $8;}' ${NAT_FILE} >${NORMAL_NAT_FILE}
 		gawk '/^-A[[:blank:]]+SNAT_BLACKHOLE/ { print $4, $8;}' ${NAT_FILE} >${DYNAMIC_NAT_FILE}
 
 		if grep -q "\s${IP}$" ${NORMAL_NAT_FILE} 2>/dev/null; then
 			PRIV_IP="$(grep ${IP} ${NORMAL_NAT_FILE} |cut -d" " -f1)"
 			case "${COMMAND}" in
 				"add")
 					if [ ! -s ${DYNAMIC_NAT_FILE} ] || ! grep -q "^${PRIV_IP}\s" ${DYNAMIC_NAT_FILE} 2>/dev/null; then
 						FREE_IP=$(find_first_free $IP)
 						if [ ${FREE_IP} ]; then
 							iptables -t nat -A SNAT_BLACKHOLE -s ${PRIV_IP} -j SNAT --to source ${FREE_IP}
 						fi
 					fi
 					;;
 				"del")
 					if [ -s ${DYNAMIC_NAT_FILE} ] && grep -q "^${PRIV_IP}\s" ${DYNAMIC_NAT_FILE} 2>/dev/null; then
 						DYNAMIC_IP=$(grep "^${PRIV_IP}\s" ${DYNAMIC_NAT_FILE} |cut -d" " -f2)
 						iptables -t nat -D SNAT_BLACKHOLE -s ${PRIV_IP} -j SNAT --to-source ${DYNAMIC_IP}
 					fi
 					;;
 			esac
 		fi
 
 		rm -f ${NAT_FILE} ${NORMAL_NAT_FILE} ${DYNAMIC_NAT_FILE}
 	fi
 ) 200>${LOCK_FILE}
 ```
 Skrypt korzysta z ustawień konfiguracyjnych z tego samego pliku, który został wskazany dla **ddos-detect.sh**.

## Wdrożenie "pod klucz"

Możliwe jest wdrożenie rozwiązania "pod klucz". Koszt wszystkich prac (niezależnie od dystrybucji systemu czy rozwiązań sprzętowych) to 1000 zł netto (cena promocyjna dla uczestników projektu LMS Plus!). Porównując koszt takiego rozwiązania z rozwiązaniem **WanGuard**, gdzie płacimy za masę niepotrzebnych rzeczy i do tego rocznie (ok. 2000 zł), pozwala to zaoszczędzić operatorowi znaczne środki finansowe. W przypadku wdrożeń **WanGuard** należy pamiętać również o tym, że ten system nie skonfiguruje się samoistnie!