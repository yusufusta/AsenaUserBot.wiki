## PM_AUTO_BAN ve PM_AUTO_BAN_LIMIT

> ***PM_AUTO_BAN sizin daha önce mesajlaşmadığınız/onaylamadığınız biri mesaj attığında botun otomatik olarak cevap vermesini sağlar. Daha detaylı bilgi için <.asena pmpermit>***

 - *Öncelikle [**Heroku**](https://dashboard.heroku.com) hesabımıza **girelim***
 - ***Botumuzun** kurulu olduğu uygulamayı **seçelim***![](https://i.hizliresim.com/jTFiKO.png)
 - ***Settings** yazan yere basıyoruz (**Üstten 7.bölme**)* ![](https://i.hizliresim.com/77TLoa.png)
 - ***Reveal Config Vars** yazan yere **tıklayalım***![](https://i.hizliresim.com/CMMXPF.png)
 - ***PM_AUTO_BAN** yazan yerin karşısına **True** yazarsak işlem **tamamdır***
*Ayriyetten size **kaç mesaj** atıldıktan sonra otomatik olarak **spama** düşmesini ve botun **engellemesini** istiyorsanız **PM_AUTO_BAN_LIMIT** yazan yerin karşısına bu değeri yazarak **ayarlayabilirsiniz***.
![](https://i.hizliresim.com/G36dvP.png)

## BOTLOG ve BOTLOG_CHATID

> ***BOTLOG_CHATID ayarladığınız zaman .filter komutuna medya(GIF,ses,fotoğraf,video vb.) ekleyebilirsiniz.***
> 
> ***Ayrıca BOTLOG açtığınız zaman siz afk iken size kaç mesaj gelmiş? Kaç kişi sizi etiketlemiş? Bunları BOTLOG grubuna yönlendirir***

- *Öncelikle [**Heroku**](https://dashboard.heroku.com) hesabımıza **girelim***
 - ***Botumuzun** kurulu olduğu uygulamayı **seçelim***![](https://i.hizliresim.com/jTFiKO.png)
 - ***Settings** yazan yere basıyoruz (**Üstten 7.bölme**)* ![](https://i.hizliresim.com/77TLoa.png)
 - ***Reveal Config Vars** yazan yere **tıklayalım***![](https://i.hizliresim.com/CMMXPF.png)
 - *Burada ki **BOTLOG** yazan yeri **True** yapıyoruz.*
![](https://i.hizliresim.com/a0G1Lt.png) *Ayriyetten **BOTLOG_CHATID** yazan yere ise Telegram'dan herhangi bir boş grup oluşturalım ve **MissRose_Bot** **(Rose)** alalım. **/id** yazalım ve bize verdiği **Grup ID'sini başında - olacak şekilde BOTLOG_CHATID yazan yerin karşısına yapıştıralım.***

## BOT_TOKEN ve BOT_USERNAME (BotFather)

> ***.yardım komutunu çalıştırır. Komutu yazdığınızda hangi modülün ne işe yaradığını öğrenebilirsiniz.***

 

 - **Bunun bir videosu zaten mevcut, videoyu izlerseniz daha iyi anlarsınız.**

   ***[Buraya tıklayarak videoya gidebilirsiniz.](https://www.youtube.com/watch?v=Tve153eIt1k)***

## LYDIA_API_KEY

> ***Lydia, otomatik konuşma botu olarakta tanımlayabiliriz. <.asena lydia> yazarak daha detaylı bilgi alabilirsiniz.***

- *CoffeeHouse sitesine [**buraya**](https://accounts.intellivoid.net/auth/login?auth=application&redirect=http%3A%2F%2Fcoffeehouse.intellivoid.net%2F%3Fredirect%3Ddashboard&application_id=APP9f2dcfac7cbd013e046c76dce52f79f2f2e963dbc65064608cdabd1a84f26213f2b2b4bd&request_token=4bd0404634a719fc04211c0fbae5b9d9603d990f1b687d46468ab44bdc69efb38c94012f) tıklayarak **girelim***.
- *Ardından hesabınız zaten varsa **giriş** yapın, yok ise **yeni** bir hesap oluşturun.*
- ***Personal use free** yazan yerin altında ki **GET LICENSE** yazan yere basalım.*![](https://i.hizliresim.com/yyVdTo.png)
- *Bu ekranda yalnızca **CONFIRM PURCHASE** yazan yere basalım başka bir şey yazmamıza,doldurmamıza gerek yok.*![ASENA](https://i.hizliresim.com/m135QQ.png)
- *Daha sonra böyle bir ekran ile **karşılaşacaksınız**. Buraya aboneliği onaylamamız için **şifrenizi** girin.*![ASENA](https://i.hizliresim.com/HAZz2q.png)
- *Bize verdiği **API Key**'imizi kopyalayalım.*
 ![ASENA](https://i.hizliresim.com/06DsXf.png)
 - *Daha sonra [**Heroku**](https://dashboard.heroku.com) hesabımıza **girelim***
 - ***Botumuzun** kurulu olduğu uygulamayı **seçelim***![ASENA](https://i.hizliresim.com/jTFiKO.png)
 - ***Settings** yazan yere basıyoruz (**Üstten 7.bölme**)* ![ASENA](https://i.hizliresim.com/77TLoa.png)
 - ***Reveal Config Vars** yazan yere **tıklayalım***![ASENA](https://i.hizliresim.com/CMMXPF.png)
 - *En altta **KEY ve Value** yazan yerler var burada **KEY** kısmına **LYDIA_API_KEY** yazalım. **Value** kısmına ise aldığımız **API Key**'i yapıştıralım.*
 ![ASENA](https://i.hizliresim.com/woVW4M.png)
## REM_BG_API_KEY

> ***Remove BackGround API Key ile herhangi bir medyanın arka planını kaldırabilirsiniz. Fotoğrafı yanıtlayarak .rbg yazmanız yeterlidir.***

- *Öncelikle **[remove.bg](https://accounts.kaleido.ai/users/sign_in)** sitesine girelim*
- *Kayıt işlemlerini **tamamladıktan** sonra bizi anasayfaya atıyor. **Anasayfada** üst kısımda **Tools & API** kısmı var, buraya **basalım**.*
![ASENA](https://i.hizliresim.com/DkdPwz.png)
- *Karşımıza böyle bir ekran çıkıyor, **API Integration**'un altında ki **API Docs** yazan yere **tıklayalım**. Ardından **Get API Key**'e **tıklayalım**.*
![ASENA](https://i.hizliresim.com/DdijTa.png)
-  *Burada ise **Show** yazan yere tıklayalım ve bize verdiği **API Key**'i **kopyalayalım.***
![ASENA](https://i.hizliresim.com/C1hxFG.png)
- *Daha sonra [**Heroku**](https://dashboard.heroku.com) hesabımıza **girelim***
 - ***Botumuzun** kurulu olduğu uygulamayı **seçelim***![ASENA](https://i.hizliresim.com/jTFiKO.png)
 - ***Settings** yazan yere basıyoruz (**Üstten 7.bölme**)* ![ASENA](https://i.hizliresim.com/77TLoa.png)
 - ***Reveal Config Vars** yazan yere **tıklayalım***![ASENA](https://i.hizliresim.com/CMMXPF.png)
- *En altta **KEY ve Value** yazan yerler var burada **KEY** kısmına **REM_BG_API_KEY** yazalım. **Value** kısmına ise aldığımız **API Key**'i yapıştıralım.*
 ![ASENA](https://i.hizliresim.com/woVW4M.png)

## OCR_SPACE_API_KEY

> ***OCR Space API Key ile herhangi bir fotoğrafta yazan yazıyı metine dönüştürün. Fotoğrafı yanıtlayarak .ocr yazmanız yeterlidir.***

 - *Öncelikle [**buraya tıklayarak**](https://us11.list-manage.com/subscribe?u=ce17e59f5b68a2fd3542801fd&id=252aee70a1) hesap oluşturalım.*
 - "*How do you plan to use the **OCR API**?" yazan yerin altına "**Telegram**" **yazalım.***
 - *Ardından e-postamıza gelen doğrulama linkiyle e-postamızı doğrulayalım.*
 - *Daha sonra zaten otomatik olarak **e-postamıza OCR API Key**'imizi gönderecekler.* 
- *Daha sonra [**Heroku**](https://dashboard.heroku.com) hesabımıza **girelim***
 - ***Botumuzun** kurulu olduğu uygulamayı **seçelim***![ASENA](https://i.hizliresim.com/jTFiKO.png)
 - ***Settings** yazan yere basıyoruz (**Üstten 7.bölme**)* ![ASENA](https://i.hizliresim.com/77TLoa.png)
 - ***Reveal Config Vars** yazan yere **tıklayalım***![ASENA](https://i.hizliresim.com/CMMXPF.png)
- *En altta **KEY ve Value** yazan yerler var burada **KEY** kısmına **OCR_SPACE_API_KEY** yazalım. **Value** kısmına ise aldığımız **API Key**'i yapıştıralım.*
 ![ASENA](https://i.hizliresim.com/woVW4M.png)

## AUTO_PP

> ***AUTO_PP değişkenini tanımladığımızda otomatik olarak her 1 dakika da bir profil fotoğrafımız değişecek ve altında şuan ki saat yazacaktır. Tüm işlemler bittikten sonra .autopp yazmanız yeterlidir.***

 - *Herhangi bir **resim yükleme** sitesine girelim, ben **hizliresim**'i tercih ediyorum.*
 - ***Hizliresim**'e fotoğrafımızı yükledikten sonra bize verdiği sonu **.jpg/.png** ile biten linki **kopyalıyoruz** (örnek : https://i.hizliresim.com/C1hxFG.png)*
- *Daha sonra [**Heroku**](https://dashboard.heroku.com) hesabımıza **girelim***
 - ***Botumuzun** kurulu olduğu uygulamayı **seçelim***![ASENA](https://i.hizliresim.com/jTFiKO.png)
 - ***Settings** yazan yere basıyoruz (**Üstten 7.bölme**)* ![ASENA](https://i.hizliresim.com/77TLoa.png)
 - ***Reveal Config Vars** yazan yere **tıklayalım***![ASENA](https://i.hizliresim.com/CMMXPF.png)
- *En altta **KEY ve Value** yazan yerler var burada **KEY** kısmına **AUTO_PP** yazalım. **Value** kısmına ise aldığımız **Fotoğraf linki**ni yapıştıralım.*
 ![ASENA](https://i.hizliresim.com/woVW4M.png)

## GENIUS

> ***AsenaUserBot'a şarkı söyletir. <.singer Şarkıcı - Şarkı ismi>, 
> AsenaUserBot'a şarkı sözleri aratır. .lyrics <Şarkıcı - Şarkı ismi>*** 

 - *Öncelikle, buraya tıklayarak [**GENIUS**](https://genius.com/api-clients#) sitesini açalım ve **kaydolalım**.*
 - Kayıt olduktan sonra böyle bir ekran gelecek gelmez ise [**tıklayın**](https://genius.com/api-clients#)![ASENA](https://i.hizliresim.com/K35rOD.png)
*Bu ekranda **New API Client**e tıklıyoruz.*
 - *Daha sonra böyle bir ekrana gelecek, **APP NAME** kısmına asenauserbot yazalım. Geri kalan yerlere **https://example.com** linkini girelim.*![ASENA](https://i.hizliresim.com/MjtVpY.png)
- *Onayladıktan sonra böyle bir ekran gelecek, bu ekranda **Generate Access Token**'e tıklayalım ve bize verdiği **Token**'i kopyalayalım.*
![ASENA](https://i.hizliresim.com/94QFEL.png)
- *Daha sonra [**Heroku**](https://dashboard.heroku.com) hesabımıza **girelim***
 - ***Botumuzun** kurulu olduğu uygulamayı **seçelim***![ASENA](https://i.hizliresim.com/jTFiKO.png)
 - ***Settings** yazan yere basıyoruz (**Üstten 7.bölme**)* ![ASENA](https://i.hizliresim.com/77TLoa.png)
 - ***Reveal Config Vars** yazan yere **tıklayalım***![ASENA](https://i.hizliresim.com/CMMXPF.png)
- *En altta **KEY ve Value** yazan yerler var burada **KEY** kısmına **GENIUS** yazalım. **Value** kısmına ise aldığımız **Token**i yapıştıralım.*
 ![ASENA](https://i.hizliresim.com/woVW4M.png)

## OPEN_WEATHER_MAP_APPID // WEATHER_DEFCITY

> ***.weather komutu için gerekli olan API Key'dir. Kullanımı .weather şehir daha detaylı bilgi için <.asena weather>***

 - ***Open Weather Map** sitesine [**buraya tıklayarak**](https://openweathermap.org/) giriniz.*
 - *Sağ üstte **API** Yazan yere tıkladığımızda böyle bir ekran geliyor. **Current Weather Data** yazan yerin altında ki **Subscribe** butonuna basalım ve abone olalım.* ![ASENA](https://i.hizliresim.com/Y57Yrh.png)
 - ***Free** yazanın altında ki **Get API Key** yazan yere basıyoruz ve siteye kayıt oluyoruz, kayıt işlemi bittikten sonra e-postanızı onayladığınızda **tokeniniz** otomatik olarak e-postanıza **gönderiliyor**.*![ASENA](https://i.hizliresim.com/aOXcv7.png)
 - *Daha sonra [**Heroku**](https://dashboard.heroku.com) hesabımıza **girelim***
 - ***Botumuzun** kurulu olduğu uygulamayı **seçelim***![ASENA](https://i.hizliresim.com/jTFiKO.png)
 - ***Settings** yazan yere basıyoruz (**Üstten 7.bölme**)* ![ASENA](https://i.hizliresim.com/77TLoa.png)
 - ***Reveal Config Vars** yazan yere **tıklayalım***![ASENA](https://i.hizliresim.com/CMMXPF.png)
- *En altta **KEY ve Value** yazan yerler var burada **KEY** kısmına **OPEN_WEATHER_MAP_APPID** yazalım. **Value** kısmına ise aldığımız **Token**i yapıştıralım.*
- *Ardından yeniden en aşşağı gelerek **KEY** kısmına **WEATHER_DEFCITY**, **Value** kısmına **Yaşadığınız Şehir(İlçe olmasın)** yazıyoruz.*
 ![ASENA](https://i.hizliresim.com/woVW4M.png)

## YOUTUBE_API_KEY

> ***.yt <YouTube'de aratmak istediğiniz şey> yazdığınız zaman otomatik olarak size o videoları/şarkıları vb. listeler.***

 - *Bunun için yapmamız gereken şeyler çok basit, [**öncelikle buraya**](https://console.developers.google.com/) tıklayarak **Google Developers**'a girelim.*
 - ***YENI PROJE** yazan yere tıklayarak kendimize bir **Proje** oluşturalım. Proje ismini istediğiniz bir şey yapabilirsiniz.*![ASENA](https://i.hizliresim.com/LwVl8X.png)
 - *Ardından oluşturduğumuz **proje**yi seçelim.*![ASENA](https://i.hizliresim.com/tLmljJ.png)
 - *Böyle bir ekran ile karşılaşacağız, burada yazan **API Kitaplığına** basarak gidelim.*![ASENA](https://i.hizliresim.com/s8iWc4.png)
 - *Arama kısmına **YouTube Data API v3** yazalım ve altta çıkan sonuca tıklayalım. Sayfa açıldığında **etkinleştir**e basalım.*![ASENA](https://i.hizliresim.com/HRtspV.png)
 - *Daha sonra böyle bir ekran gelecek burada **Kimlik Bilgileri Oluştur**'a tıklayalım.*![ASENA](https://i.hizliresim.com/Y1pCpx.png)
 - *Gelen yeri aşağıdakiler gibi dolduralım ve **Hangi kimlik bilgilerine ihtiyacım var?** yazan yere tıklayalım. Zaten otomatikman bize **kimlik bilgisini** verecek, kopyalayalım bu **API Key**'i* ![ASENA](https://i.hizliresim.com/tLj7cH.png)
 -  - *Daha sonra [**Heroku**](https://dashboard.heroku.com) hesabımıza **girelim***
 - ***Botumuzun** kurulu olduğu uygulamayı **seçelim***![ASENA](https://i.hizliresim.com/jTFiKO.png)
 - ***Settings** yazan yere basıyoruz (**Üstten 7.bölme**)* ![ASENA](https://i.hizliresim.com/77TLoa.png)
 - ***Reveal Config Vars** yazan yere **tıklayalım***![ASENA](https://i.hizliresim.com/CMMXPF.png)
- *En altta **KEY ve Value** yazan yerler var burada **KEY** kısmına **YOUTUBE_API_KEY** yazalım. **Value** kısmına ise aldığımız **API Key**i yapıştıralım.*
![ASENA](https://i.hizliresim.com/woVW4M.png)

## SPOTIFY BIYOGRAFI ICIN KEY ALMA (ŞU ANLIK SADECE PC'DE OLUYOR)


**Chrome:**

İlk olarak [burdan](https://chrome.google.com/webstore/detail/editthiscookie/fngmhnnpilhplaeedifhccceomclgfbg?hl=tr) EditThisCookie'yi indirin.

Eklenti yüklendikten sonra open.spotify.com'a girin.

Giriş yapılı değilse giriş yapın.

Ardından, yukarıdaki Kurabiye ikonuna tıklayın.

![](https://telegra.ph/file/8b0971e94d49b29e8c236.png)

Cookiesler gelecektir, geldikten sonra SP_DC ve SP_KEY'i kopyalayın.

![](https://telegra.ph/file/39a6101f5a5fb16cabfca.png)

![](https://telegra.ph/file/d3f617a777af65df9dd56.png)
 -  Daha sonra [**Heroku**](https://dashboard.heroku.com) hesabımıza **girelim***
 - ***Botumuzun** kurulu olduğu uygulamayı **seçelim***![ASENA](https://i.hizliresim.com/jTFiKO.png)
 - ***Settings** yazan yere basıyoruz (**Üstten 7.bölme**)* ![ASENA](https://i.hizliresim.com/77TLoa.png)
 - ***Reveal Config Vars** yazan yere **tıklayalım***![ASENA](https://i.hizliresim.com/CMMXPF.png)
- *En altta **KEY ve Value** yazan yerler var burada **KEY** kısmına **sp_key** yazalım. **Value** kısmına ise aldığımız **SPOTIFY_KEY**i yapıştıralım.*
- *Tekrardan en alta inelim bu sefer **KEY** kısmına **sp_dc** yazalım. **Value** kısmına ise aldığımız **SPOTIFY_DC**'yi yazalım.*
![ASENA](https://i.hizliresim.com/woVW4M.png)

***Bu rehber, [@Erdme](https://github.com/Erdme) ve [@Fusuf](https://github.com/Quiec) tarafından AsenaUserBot için yazılmıştır. Çalmadan önce fikirlerini sorun derim :))***
