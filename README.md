# Bilişim Kulübü Web Sunucusu

* **Hazırlayan:** Ali Sardarlı
* **Port:** 8553

## Yapılan Adımlar
* **Adım 0:** GitHub üzerinde `bsat-kulup-sunucu` deposu açıldı, SSH anahtarı eklenerek Ubuntu ortamına klonlandı ve `kanitlar/` klasörü oluşturuldu.
* **Adım 1:** `free`, `df`, `nproc` ve `ip` komutları kullanılarak sistemin bellek, kök disk, işlemci çekirdeği ve ağ bilgileri kaydedildi.
* **Adım 2:** `kulup` grubu oluşturuldu, kullanıcı gruba eklendi ve `/srv/kulup` dizini `drwxrwxr-x` (775) yetkileriyle yapılandırıldı.
* **Adım 3:** Nginx web sunucusu kuruldu; dinleme portu `8553` ve kök dizini `/srv/kulup` olacak şekilde ayarlanıp etkinleştirildi.
* **Adım 4:** `duyurular.txt` dosyasından HTML sayfası üreten `duyuru.sh` betiği tamamlandı ve `cron` zamanlayıcısı ile 5 dakikada bir çalışmaya ayarlandı.
* **Adım 5:** `ss` komutuyla `8553` portunun dinlendiği, `curl -I` ve tarayıcı testiyle sayfanın `200 OK` yanıtı döndüğü doğrulandı.
* **Adım 6:** `journalctl` üzerinden Nginx servis günlükleri ve `/var/log/nginx/access.log` dosyasından son erişim kayıtları incelenerek dosyalandı.
* **Adım 7:** `/srv/kulup` dizini `tar` ve `gzip` kullanılarak `~/yedek` klasörüne `kulup-YYYY-AA-GG.tar.gz` adıyla yedeklendi ve içeriği listelendi.

## Yapay Zekâ Kullanımı
Bu ödevde yapay zekâdan; WSL üzerinde Nginx ve cron yapılandırma sözdiziminin doğrulanması, Bash betiğindeki satır sayma ve tarih atama komutlarının kontrolü ve terminal çıktılarının yorumlanması amacıyla faydalanılmıştır.
