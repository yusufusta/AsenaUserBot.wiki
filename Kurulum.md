
# Asena UserBot Otomatik Kurulum

Bu rehber Telegram'da hesabınızı daha yararlı ve daha eğlenceli hale getirecek olan **Asena UserBot**'un kurulum rehberidir.

## [](https://github.com/Quiec/AsenaUserBot/wiki/Kurulum#%C4%B0htiyac%C4%B1n%C4%B1z-olan-%C5%9Eeyler)[](https://github.com/Quiec/AsenaUserBot/wiki/Kurulum#%C4%B0htiyac%C4%B1n%C4%B1z-olan-%C5%9Eeyler)İhtiyacınız Olan Şeyler:

-   [Bir Heroku hesabı](https://signup.heroku.com/login)
-    [Bir HEROKU_API_KEYi](https://dashboard.heroku.com/account)
## HEROKU_API_KEY nasıl alınır?
- Öncelikle [buraya](https://dashboard.heroku.com/account) basınız, biraz aşağıya indiğinizde ![enter image description here](https://camo.githubusercontent.com/7a6a3efa4eee9eda0c1b256cacde33d80c197f2f/68747470733a2f2f692e68697a6c69726573696d2e636f6d2f553554424b652e706e67)
Böyle bir ekran ile karşılaşacaksınız. Ben de **Hide** yazıyor fakat siz aynı yerde bulunan **Reveal** yazan yere basacaksınız.
## [](https://github.com/Quiec/AsenaUserBot/wiki/Kurulum#android-kullan%C4%B1c%C4%B1lar%C4%B1-i%C3%A7in)Android kullanıcıları için:

-   Telefonunuza  "**[Termux](https://play.google.com/store/apps/details?id=com.termux)**" uygulamasını yükleyin.
- Daha sonra uygulama inince açılan yere `bash <(curl -L https://kutt.it/88I5KA)`  kodunu yapıştırın.
- Daha sonra gelen yerde **HEROKU_API_KEY**'imizi yazalım.
-   Ardından gelen yerde 1 yazın, daha sonra size **API anahtarı** ve **API hash** verecek. Bunlarla pek işimiz yok.
- Daha sonra otomatik olarak **STRING_SESSION**'umuzu da alacağız.
- Artık tamamdır. 5-10 dk gibi bir süre beklediğimizde **otomatik deploy** yapılacaktır.

## [](https://github.com/Quiec/AsenaUserBot/wiki/Kurulum#ios-kullan%C4%B1c%C4%B1lar%C4%B1-i%C3%A7in)iOS Kullanıcıları için:

-   Öncelikle,telefonunuza App Store'dan ([**Testflight**](https://apps.apple.com/tr/app/testflight/id899247664?l=tr)) uygulamasını indirin. Ardından  [**Buradan**](https://testflight.apple.com/join/97i7KM8O)  iSH yazan uygulamaya **Start Testing** basın.
-   `apk update && apk add bash && apk add curl && curl -L -o asena_installer.sh https://t.ly/vATX && chmod +x asena_installer.sh && bash asena_installer.sh`  kodunu yapıştırın.
- Daha sonra gelen yerde **HEROKU_API_KEY'imizi** yazalım.
-   Ardından gelen yerde 1 yazın, daha sonra size **API anahtarı** ve **API hash** verecek. Bunlarla pek işimiz yok.
- Daha sonra otomatik olarak **STRING_SESSION**'umuzu da alacağız.
- Artık tamamdır. 5-10 dk gibi bir süre beklediğimizde **otomatik deploy** yapılacaktır.


> Botunuz çalışıyor! Herhangi bir sohbete .alive yazarak test edebilirsiniz. Yardıma ihtiyacınız varsa, grubumuza gelin t.me/AsenaSupport

-   Şimdi herhangi bir Telegram sohbetinde  **.alive**  yazarak botun çalışıp çalışmadığını test edin. Mesajınız aşağıdakine benzer bir şeyse bravo, başardınız!

![](https://camo.githubusercontent.com/009618fe8a7008a61da9480c3bd752630a227ffb/68747470733a2f2f692e68697a6c69726573696d2e636f6d2f6b71664e354b2e706e67)

### [](https://github.com/Quiec/AsenaUserBot/wiki/Kurulum#erdme-ve-fusuf-taraf%C4%B1ndan-haz%C4%B1rlanm%C4%B1%C5%9Ft%C4%B1r)Bu rehber,@Erdme ve @Fusuf tarafından hazırlanmıştır.
