# ![](https://image.ibb.co/gsYJYa/orange_pi_logo_400x4003.png)
![](https://image.ibb.co/nNz3zF/OPi_Zero_Small.jpg)

- Orange Pi nedir? Bir micro bilgisayar. HDMI ve USB arayüzlerine taklılı klavye, fare, monitör üçlüsü ile mütavazi ama bir o kadar maharetli bir masaüstü. Aynı zamanda do-it-yourself DIY kendin-yap maker projeleri için bir İsviçre çakısı…

- Herşey apaçık bizi bekliyor:
  * Forum.armbian.com
  * linux-sunxi.org/Orange_Pi_Zero
  * Modelleri karşılaştıralım
  * [linuxgizmos.com/2017-survey-of-98-hacker-friendly-sbcs/](https://goo.gl/7ppkDu)

- Sistem Kurulumu
  - Kavramlar:  
    **Host:** Kullandığınız bilgisayar işletim sistemi için kullanılır.   
    **Guest:** Kullandığınız bilgisayardaki sanal makinede koşan işletim sistemini ifade eder.  
    **Target:** Orange Pi gibi uygulama geliştirdiğiniz hedef cihazı anlatır.  

  - İmaj dosyasını hazırlayalım  
      https://dl.armbian.com/orangepizero/ linkinden indirdiğiniz örneğin Debian_jessie_default.7z dosyasını host makinenizde açın ve çıkan `.img` uzantılı dosyayı Disk Imager uygulamanıza gösterin. SD kartımızı hazırlayalım FAT formatlı 4GB ve üstü boş bir sdkartı host makinenize takın ve Disk Imager uygulamanıza gösterin.

  - Armbian Linux imajlarımızı yakalım  
    - Windows host ile yapmak için aşağıdaki uygulamaları kullanabilirsiniz  
      * Win32DiskImager (http://opi.web.tr/down/araclar/Win32DiskImager-0.9.5-install.zip)  
      * Etcher.io  
    - Linux host komut satırında  :
      - `$ sudo dd if=/dev/sdX of=Armbian….img bs=4M`
  