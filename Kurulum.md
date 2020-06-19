
# Asena UserBot Kurulum

Bu rehber ile Telegram'da hesabınızı nasıl UserBot'a çevireceğiniz anlatılıyor.

## [](https://github.com/Quiec/AsenaUserBot/wiki/Kurulum#%C4%B0htiyac%C4%B1n%C4%B1z-olan-%C5%9Eeyler)İhtiyacınız Olan Şeyler:

-   [Bir Heroku hesabı](https://signup.heroku.com/login)
-   Telegram'dan alınmış olan API_HASH ve API_KEY(My.telegram.org)'a giriş yapmanıza artık gerek kalmadı,direkt olarak Termux'tan alabilirsiniz. Aşağıda bunu açıkladık.

## [](https://github.com/Quiec/AsenaUserBot/wiki/Kurulum#api-anahtar%C4%B1-ve-hash-alma)API Anahtarı ve Hash Alma:

> Zaten API anahtarınızı ve hash değerinizi aldıysanız burayı okumadan geçebilirsiniz.

## Android kullanıcıları için:
- Telefonunuza yüklediğiniz "**Termux**" uygulamasını açın.
-  `bash <(curl -L https://t.ly/YLSf)` kodunu yapıştırın
-  Ardından gelen yerde API anahtarı ve API hash değeri sizde zaten varsa 2 yazın.
-  Eğer sizde bu 2 değer yoksa, 1 yazın Telefon numaranızı (+90xxxxxxxxxx) şeklinde yazın. Ve otomatik olarak 2 değeri alın.
## iOS Kullanıcıları için:
- Öncelikle,telefonunuza App Store'dan ([Testflight](https://apps.apple.com/tr/app/testflight/id899247664?l=tr)) uygulamasını indirin.
Ardından [Buradan]([https://testflight.apple.com/join/97i7KM8O](https://testflight.apple.com/join/97i7KM8O)) iSH yazan uygulamaya Start Testing basın.
- `apk update && apk add bash && apk add curl && curl -L -o asena.sh https://t.ly/UAxl && chmod +x asena.sh && bash asena.sh`
kodunu yapıştırın.
-  Ardından gelen yerde API anahtarı ve API hash değeri sizde zaten varsa 2 yazın.
-  Eğer sizde bu 2 değer yoksa, 1 yazın Telefon numaranızı (+90xxxxxxxxxx) şeklinde yazın. Ve otomatik olarak 2 değeri alın.
## Windows 10 Kullanıcıları için:
- İlk önce [**Buradan**](https://www.microsoft.com/en-us/p/python-38/9mssztt1n39l?activetab=pivot:overviewtab) Pythonu indirin. 
-   İndirme işlemi bittikten sonra CMD'yi açın ve aşağıda ki kodu yapıştırın.
-  `python3.8 -m pip install telethon && curl -L https://t.ly/VOtc -o asena.py && python3.8 asena.py`
-  Ardından gelen yerde API anahtarı ve API hash değeri sizde zaten varsa 2 yazın.
-  Eğer sizde bu 2 değer yoksa, 1 yazın Telefon numaranızı (+90xxxxxxxxxx) şeklinde yazın. Ve otomatik olarak 2 değeri alın.
## [](https://github.com/Quiec/AsenaUserBot/wiki/Kurulum#botu-kurmaya-ba%C5%9Flama)Botu Kurmaya Başlama:


## [](https://github.com/Quiec/AsenaUserBot/wiki/Kurulum#botu-herokuya-deploy-etme)Botu Heroku'ya Deploy Etme:

-   [Asena botunun git reposuna](https://github.com/Quiec/AsenaUserBot)  gidin ve mor renkli  **Deploy to Heroku**  butonuna tıklayın. Telefonda iseniz ve **Deploy to Heroku** butonu gözükmüyorsa, **3 Çizgi**'ye basıp **masaüstü versiyon**'da açın.
-   Uygulamanıza bir isim verin ve bir bölge seçin. (**Türkiye numarası ise Avrupa, ABD Ülke kodlu numara ise United States seçmenizi öneririm**.)
-   Aşağıdaki  **API_KEY**  ve  **API_HASH**  kutucuklarını doldurun.
-   **python3 GenerateStringSession.py**  komutuyla elde ettiğimiz  **String Session**'u da  **STRING_SESSION**  kutucuğuna yapıştırın.
-   **HEROKU_APP_NAME** kısmına uygulamanıza verdiğiniz isimin aynısını yazın. Aksi takdirde bot **güncellenmez!** 
-  **HEROKU_API_KEY**'inizi almak için de [buraya](dashboard.heroku.com) basın, biraz aşağı indiğinizde ![](https://i.hizliresim.com/U5TBKe.png)
böyle bir ekran ile karşılaşacaksınız, ilk olarak **Hide** olan yere basalım (**sizde Reveal**) ve bize verdiği **API Key**'i yerleştirelim. Eğer bu değeri **yanlış** girerseniz güncelleme **yapamazsınız!**
-  daha sonra **Deploy App**  butonuna basabilirsiniz.
-   İşlem bittiğinde ekrana gelen kutucuklardan  **Manage App**  yazana tıklayın ve  **Resources**  sekmesine girin.
-   **worker /bin/sh -c python3\main.py**  yazan kutunun en sağındaki kaleme tıklayarak onu açık hale getirin ve  **Confirm**'e tıklayın.
-   Yukarıdaki  **More**  kutucuğundan  **View Logs**'u seçin ve aşağıdaki mesaj gelene kadar bekleyin, gelmezse bu [Telegram](https://t.me/AsenaSupport) grubundan yardım alabilirsiniz.

> Botunuz çalışıyor! Herhangi bir sohbete .alive yazarak test edebilirsiniz. Yardıma ihtiyacınız varsa, grubumuza gelin t.me/AsenaSupport

-   Şimdi herhangi bir Telegram sohbetinde  **.alive**  yazarak botun çalışıp çalışmadığını test edin. Mesajınız aşağıdakine benzer bir şeyse bravo, başardınız!

![](https://i.hizliresim.com/kqfN5K.png)

Orijinal kaynak: krypticin

Çeviri: Mitux


Düzenleme: Erdme, Fusuf