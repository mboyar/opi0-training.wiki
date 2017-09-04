#### Temel Bağlantı Şekilleri

- TTL-USB bağlantımız (putty, minicom ...)
	- TTL-USB çeviriciyi https://linux-sunxi.org/Orange_Pi_Zero#Locating_the_UART linkindeki şekilde bağlayın ve USB tarafını host PC.ye takın. Host PC’de COMx indisini aygıt yöneticisinden öğrenin. Linux host kullanıyorsanız komut satırından `dmesg | grep ttyUSB` ile görebilirsiniz.
	- Windows host için putty (putty.org) uygulamasını indirin. Uygulamayı açıp Serial butonu seçin ve Speed kısmına 115200 değerini, Serial line boşluğuna ise COMx değerini girin ve Open butonuna tıklayın. Linux host’da da putty kullanılabilir ancak minicom uygulaması tavsiye edilir.
![](https://image.ibb.co/jDqGZF/Selection_019.png)

- İlk login ve kullanıcı oluşturma
	- Kull: root, Şifre:1234 ile login olun
	- İlk olarak 1234 şifresini tekrar girip root şifresini değitirmeniz istenecek
	- Ardında sudo kullanıcı tanımlaması başlar ve sistem sizden yeni kullanıcı ile login olmanızı tavsiye eder. Bunun için “exit” komutu ile logout olun ve yeni kull/pass ile açtığınız kullanıcıya login olun.
![](https://image.ibb.co/ebbUoa/2017_01_19_create_new_account_serial.png)

- Statik IP ile birebir ethernet bağlantısı ve SSH login
	- Opi ethernet girişine taktığınız kablonun diğer ucunu Host PC’ye takın.
	- Opi komut satırında `sudo ifconfig eth0 192.168.1.2 up` komutunu girin. 
	- Host PC ethernet IP.sini statik 192.168.1.3 olarak sabitleyin.
	- IP değerleri isteğe bağlıdır ancak Host ile Target aynı blokda olmalıdır.
	- SSH bağlantı için Host cihazda yeni bir putty ekranı açın ve SSH seçeneğini seçin Target IP değerini girin ve Open butonuna tıklayın. Linux host’da ise bir terminal açın ve `ssh <kullanıcı-adı>@<ip>` komutu ile login olun.
![]()

- Nmtui & route komutları ile wifi/ethernet bağlantısı 
	- Target Orange Pi’ye SSH ile bağlı olduğunuz  terminal ekranında `sudo nmtui` komutunu çalıştırın
	- Edit a connection -> (tab ile) Add -> Wi-Fi seçin
	- Gelen ekranda
		- Device: wlan0
		- SSID: “Wifi ssid ifadesi”
		- Security’yi tıklayıp şifreleme durumunu girin
		- Password girin
		- Ardından tab tuşları ile OK’e gelerek tıklayın
	- Bağlantınızı `sudo ping -I wlan0 www.google.com` ile kontrol edin
	- İleri bir konu olarak “sudo route” komutunu inceleyin
	- Kalıcı static ethernet ayarları için de nmtui uygulamasını deneyebilirsiniz.
	- Örneğin `sudo more /etc/NetworkManager/system-connections/Wi-Fi\ connection\ 1` ile kalıcı ayarlarınızı görebilirsiniz. Unutmayın, Linux’da herşey dosyadır…
![](https://image.ibb.co/b6TZ4F/nmtui_2017_09_02_23_17_59.png)

#### GPIO Erişimleri
- https://linux-sunxi.org/Orange_Pi_Zero#Expansion_Port Sayfasındaki pin tablosunu inceleyin.
![](https://image.ibb.co/d8ZxRv/Selection_036.jpg)

- Eğitim sırasında RGB ledlerimizi tablodaki işlemci numaralandırmasına göre GPIO6, GPIO11, GPIO12 çıkışlarına bağladık. DHT11 sensörü ise GPIO1 nolu girişe taktık.
- WiringPi kurulumu
	- https://github.com/zhaolei/WiringOP browserda girin ve açıklamayı okuyun ardından komut satırında sırasıyla:
	
			$> git clone https://github.com/zhaolei/WiringOP.git -b h3  
			$> cd WiringOP  
			$> chmod +x ./build  
			$> sudo ./build  

	- `gpio readall` ile 40 pinlik liste goreceksiniz. Zero pin sayısı 26’dır fakat sıralama olarak 40 pin atamaları ile uyumludur.
	- RGB LED için
		- 3 pini “gpio mode <wPi pinno> out” ile output olarak ayarlayın. wPi numaralandırmayı “gpio readall” kolondan öğrenebilirsiniz
		- `gpio write <wPi pinno> 1` ile high ve `gpio write <wPi pinno> 0` low set yapabilirsiniz
	- DHT11 için pini “gpio mode <wPi pinno> in” ile input olarak ayarlayın
	- `-g` parametresi ile wPi numaralandırması yerine işlemci numaralandırması kullanabilirsiniz
	- Diğer tüm detay için “man gpio” komutu ile dokümanı okuyabilir yada wiringpi.com sayfasını ziyaret edebilirsiniz
	- Örnek C projesi için tıklayın http://wiringpi.com/examples/blink/

#### IoT Lab
- Dweet.io servisi:
	- Target termianlinde “ git clone https://github.com/mboyar/opi0-training.git” ile kod repomuzu cihaza indirin
	- `cd opi0-training/dht-dweet` ile klasöre girin
	- `nano dht.sh` ile scripti aşağıdaki şablonda güncelleyin ve Ctrl-X Yes ile çıkın:
		- BASE_DIR="/home/<KULLANICI ADINIZ>/opi0-training/dht-dweet"
		- Curl satırlarında “https://dweet.io:443/dweet/for/<KULLANICI ADINIZ>-opi0-dht”
	- `sudo ./dht.sh` ile uygulamayı çalıştırın
		- `% Total    % Received % Xferd  Average Speed   Time    Time     Time  Current` içeren curl satırlarının geldiğini görmelisiniz
	- Eğer DHT11 sensörü  GPIO1 yani wPi0 dışında bir pine bağlamak isterseniz, ilgili pini input moda çektikten sonra
		- `nano dht.c` ile C kaynak dosyasını açın
		- `#define DHT_PIN 0` satırındaki wPi pinnoyu güncelleyin ve Ctrl-X Yes ile kaydedin.
		- `gcc dht.c -o dht -lwiringPi` ile derleyin
		- `sudo ./dht.sh` ile servis uygulamasını yeniden çalıştırın

![](https://image.ibb.co/f7n1mv/5_Zo_Im6o_E_400x400.png)


- Freeboard.io ayarları
	- Hesaplarımızı açalım
	- My Freeboards kısmında bir etiket adı girin ve Create New butonuna tıklayın
	- Oluşan etiket adına tıklayın
		- Datasources->Add ile Dweet.io kaynağını seçin ve Thing Name için <KULLANICI ADINIZ>-opi0-dht değerini girin
		- Add Pane ile + butonuna tıklayarak örneğin Gauge widget seçin ve datasource seçiminizi yapın
		- İyi eğlenceler

![](https://image.ibb.co/eLxHRv/5933884_v_4_s_400.png)


- Armbianmonitor ile Cihaz durumunu izleme
	- RPi-monitor kurulumu: `sudo armbianmonitor` ile listeyi okuyun ve ardından kurulum için `sudo armbianmonitor -r` ile kuruluma başlayın. Cihaz yaklaşık 5 dk sonra `http://<local IP>:8888` adresinden aynı lokal ağdaki bir bilgisayardan browser kullanarak erişebileceğiniz diagnostik bilgilerin görselleştirildiği bir web sayfa sunuyor olacak. 
	- `sudo armbianmonitor -u` komutu ile armhwinfo.log dosyasını özel bir web sayfasına http://sprunge.us/MhiN gibi unique bir link ile upload eder. Böylece cihazda karşılaşacağınız durumları başkaları ile rahatlıkla paylaşabilirsiniz.
