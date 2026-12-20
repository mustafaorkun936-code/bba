BBA - iPhone IPA olusturma (Mac gerekmez)

1) GitHub'da bos bir depo ac, bu klasorun icindekileri yukle (www, ios, package.json, package-lock.json, capacitor.config.json, .github).
2) Depoda Actions sekmesi > "BBA IPA olustur" > Run workflow.
3) 5-10 dk sonra biten calismanin altindaki "BBA-ipa" dosyasini indir; icinde BBA.ipa var.
4) IPA imzasizdir. iPhone'a AltStore, Sideloadly veya (destekleyen cihazlarda) TrollStore ile yuklenir.
   Apple Developer hesabinla imzalarsan TestFlight/App Store'a da gider.
Uygulamayi degistirmek icin www/index.html dosyasini guncelle, tekrar calistir.
