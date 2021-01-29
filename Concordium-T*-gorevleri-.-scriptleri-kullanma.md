
T* gorevlerini manual yapmak istemeyen ve script ile yapacak olan arkadaslar icin scriptler su sekilde. 
------------------------------------------------------------------------------------------------------------

# T1
https://github.com/EmreNOP/Testnet4-Challenges/blob/master/challenge-OT4-T1/conc-OT4-T1-2.sh
# T2
https://github.com/EmreNOP/Testnet4-Challenges/blob/master/challenge-OT4-T2/conc-OT4-T2.sh
# T3
https://github.com/EmreNOP/Testnet4-Challenges/blob/master/challenge-OT4-T3/conc-OT4-T3.sh

# T4 
https://github.com/EmreNOP/conc-NOP/blob/main/T4_1.sh
developed by @depasty#7902


Kurulumlar ve calistirma = 
------------------------------------
Scripleri daha once download etti iseniz ve hata aliyorsaniz arada tekrar linklerden download etmenizi oneririm. Cunku hata alan arkadaslarin donuslerine gore github versiyonlarini guncelliyorum. 

Tum scriptleri linklerin sonlarinda gordugunuz sekilde concordium-software klasoru icerisine koyun. Bunu ister vi/pico/nano gibi bir editor ile yapin ister download edip winscp gibi bir tool ile yapin bu size kalmis. Fakat scriptleri cron icerisine direkt yazmayacaksiniz. Detay ini cron kisminda tekrar yazacagim.

Ayni isim ile scripleri ilgili klasor e attiginizi var sayarak;

`chmod +x T3.sh`
komutunu calistirin. bu script i calisitirma yetkisi verecektir.

expect uygulamasini kurma
------------------------------------
Bu Linux dagitimindan dagitimina farklilik gosterebilir fakat genellikle ubuntu kullanildigini dusunerek;
`apt-get update`
`apt-get install expect`

komutlarini calistirin. 

Scriptlerin icerisinde degistirmeniz gereken yerler su sekilde;
------------------------------------------------------------------------

`#Below should be address not account name !!`
`receiver="2zPYx1RuqLgjK8kb9GfecksHU1KRMi1aKfCGUZhpaky8kcM4rD" #Account3`
`#Below should be address not account name !!`
`sender="4h9CqipNJigtTKwox3CAjSNo3jU6hKSoCmrrWGccynkZ2FhqMm" #Account 2`
`pass="123456\n"`
`pass2="123456\n"`

Sender = Sizin gonderim yapacaginiz adres.
receiver = gtu lari gondereceginiz hedef adres. 
Pass = tx yapmak icin belirlediginiz password ler. (Mumkun oldugu kadar ozel karakter icermeyen parolalar tercih edin.*/~!@#$ gibi msl icermesin)

sender ve receiver i gunceller iken adreslerinizi kullanin. Account name leri kullanmayin.

Path i guncelleme
-----------------
`#Update conc part with your username`
`cd /home/conc/Documents/concordium-software`

seklinde bir satir goreceksiniz. Bu satir cron ile calistirir iken hata almamasi ve log lari dogru path e yazabilmesi icin gerekli.
Burada gordugunuz "conc" kismi sizin kullanici adiniz. Bu concordium da olabilir. Sizin sisteminizde ne ise bu sekilde degistirin. Script in calismasi icin path in dogru olmasi lazim.




Scriptleri cron a ekleme =
------------------------------------------------------------------------
Her script icerisinde 
`#*/10 12,14,16,18,20,22,23 * * * /home/conc/Documents/concordium-software/T3.sh`

sekilde satir goreceksiniz. (ornek satir) # ile baslayan tum satirlar aciklama satirlaridir. Bu satiri # haric cron icerisinde yazmalisiniz. 
Onerim root kullanicisin cron u nu kullanmamaniz. Mumkun oldugu kadar concordium u calistirdiginiz kullanicinin cron una yazin.
Bunun icin mevcut kullanicida iken;

`crontab -e`

komutunu calistirmaniz ve cron satirini buraya yazmaniz. 
Cron "dakina saat gun ay yil kullanici komut/script" seklinde yazilir. Kullanicilarin kendi cron larina yazdigimiz icin biz cron satirlarinda kullanici adi belirtmeyecegiz ve satiri su sekilde guncelleyecegiz:

`*/10 12,14,16,18,20,22,23 * * * /home/conc/Documents/concordium-software/T3.sh`

`* * * 3 tane *` dan once gordugunuz kisim dakika ve calisacagi saatleri belirtir. Burayi kendinize gore duzenleyin. Ben diger 3 script ile cakismamasi icin (cakismasini beklemiyorum fakat ayni zaman araligi icerisinde cok fazla TX oldugu zaman hata alabildiginden) 3 u icinde fakli zaman araliklari belirledim. Bu size kalmis istediginiz gibi degistirin. 

`/home/conc/Documents/concordium-software/T3.sh`
Burada gordugunuz "conc" kismi sizin kullanici adiniz. Bu concordium da olabilir. Sizin sisteminizde ne ise bu sekilde degistirin. Script in calismasi icin path in dogru olmasi lazim. en sonda gordgunuz ise T3.sh daha once kopyaladiginiz yada yazdiginiz script. Baska isim ile yazdi iseniz burayida guncelleyin.





Hatalar cikar ise;
------------------------------------------------------------------------
Her script icinde alttaki gibi bir satir goreceksiniz. Scriptler calistigi zaman ciktilari bu log dosyalarina yazacak. Buradan nerede hata alinmis gorebilirsiniz. Her scriptte farkli tek tek bakin. Bu dosya script ile ayni dizinde yani concordium-software klasor u icerisinde olusacak. 

`/usr/bin/expect << EOF  >> T3.log`

`cat T3.log `
`yada`
`tail -f T3.log `

gibi icerigine bakabilirsiniz.


Ek notlar
------------------------------
Kanit olarak log dosyasi saglamayacagiz. Su an icin istenmedi. 
Adreslerimizi verecegiz sadece. Bu yuzden uretilen loglar sadece hata ayiklamak ve takip etmek icin.

------------------------------
Script leri manual calistirir iseniz;
RUN 2021-01-30 - 1
RUN 2021-01-30 - 2
RUN 2021-01-30 - 3
RUN 2021-01-30 - 4

sekilde ciktilar verecektir. Bu cok onemli degil. Asil loglar yukarida belittigim sekilde. 
Script hata vermemis calismis demektir. (genede T3.log gib dosyalarida kontrol edin)

------------------------------------
`mspawn ./concordium-client --grpc-ip 127.0.0.01 --grpc-port 10000 account decrypt --amount 1 --sender 3ptMy1QsYJs4VCrFCuGk7uUJejcuRLvW27tpwEBbjRwKyC6H7N --no-confirm`
`[91mError: Key directory for account '3ptMy1QsYJs4VCrFCuGk7uUJejcuRLvW27tpwEBbjRwKyC6H7N' not found.`
       `Did you forget to add the account (using 'config account add')?`

Bu hatayi goruyor iseniz
mobil wallet tan export ettiginiz dosyayi tekrar import edin.
import ederken `--name` paremetresini kullanmayin. Kullanmadiginiz zaman tum accountlari import etmis olacaksiniz ve bu hatayi almayacaksiniz. 

------------------------------------
`Service cron status `

ile cron un durumuna bakabilirsiniz bir hata gormemeniz lazim.

------------------------------------
`"/tmp/crontab.OaY0nD/crontab":30: bad minute`
`errors in crontab file, can't install.`
`Do you want to retry the same edit? (y/n)`

tarzi bir cikti aliyorsaniz. Cron a yazdiginiz satir hatalidir tekrar kontrol edin.

------------------------------------
`send: spawn id exp3 not open`
    `while executing`
`"send 123456\n"`

Eger bu sekilde bir hata aliyorsaniz scriptleri ustteki linklerden guncelleyin. Hala aliyor iseniz; belirttigim log dosyalarina bakin. Daha fazla detay bulacaksiniz. 
------------------------------------
Alttaki uyariyi goruyorsaniz T1 icerisinde onay beklemeden tx yaptigimiz icin. 100 talep edilmesine ragmen 121 tx yapioruz. Bazilarinin fail olmasi ihtimaline karsi. Gormezden gelebilirsiniz.
[0m[93mWarning: There is a pending transaction with nonce 1, but last committed one has 0.
         This transaction will have nonce 2 and might hang if the pending transaction fails.
