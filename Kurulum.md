# Kurulum

1. [Releases](https://github.com/mbrksntrk/dolibarr-tdhp-mizan/releases) sayfasından `module_tdhpmizan-x.y.z.zip` dosyasını indirin. Kurulum → Modüller → **Harici modül yükle** ile yükleyin ya da klasörü `htdocs/custom/tdhpmizan/` altına kopyalayın.
2. Kurulum → Modüller → **TDHP Mizan** modülünü etkinleştirin. Modül, **Muhasebe (çift kayıt)** modülünü gerektirir.
3. Menüde Muhasebe → **TDHP Mizan** görünür. Bu sayfayı yöneticiler ve *Muhasebe hareketlerini oku* yetkisi olan kullanıcılar açabilir.
4. ⚙ Ayarlar sayfasından borç ve alacak bakiyelerinin ekrandaki renklerini değiştirebilirsiniz.

## Hesap planı ağacı

Mizan, hesapları `Üst hesap` (`account_parent`) alanına göre toplar. Ağacın kökü 3 haneli ana hesaplardır (100, 102, 120…). Her alt hesabın üst hesabı tanımlı olmalıdır; örneğin `102.10.001` → `102.10` → `102`. Üst hesabı boş bırakılan bir hesabın hareketleri hiçbir ana hesabın toplamına girmez.

## 1.0.x sürümünden yükseltme

1.1.0 sürümünde modül numarası 194096 olarak değişti. Dosyaları güncelledikten sonra modülü bir kez kapatıp yeniden açın. Renk ayarlarınız korunur.
