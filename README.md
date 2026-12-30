# OpenUltron-TR

OpenUltron projesinin bağımsız Türkçe uyarlaması. Windows üzerinde çalışan kişisel yapay zekâ asistanı için ilk deneysel Türkçe geliştirme sürümüdür.

## Özellikler

- Türkçe konuşma tanıma: çok dilli Whisper tiny/base.
- Türkçe yanıtlar ve Ahmet Neural sesi (çevrimiçi).
- Ana ekran ve temel ayarların Türkçeleştirilmesi; bazı gelişmiş menüler İngilizce kalabilir.
- Yerel Ollama desteği: varsayılan DeepSeek-R1-8B-4K, ekran okuma için Qwen3.5.
- Orijinal OpenUltron tasarımının ve işlevlerinin korunması.

## Windows kurulumu

1. Python, Git, uv, Node.js/npm ve Ollama kurulu olmalıdır.
2. [Sürümler](https://github.com/ozkankaya26-cyber/OpenUltron-TR/releases) sayfasından **OpenUltron-TR-v0.1.0-alpha-source.zip** dosyasını indirip ayrı bir klasöre çıkarın.
3. Ollama'da seçili modelleri hazırlayın. Özel DeepSeek profili yoksa `ollama pull deepseek-r1:8b` ile modeli indirin ve `ollama cp deepseek-r1:8b deepseek-r1-8b-4k:latest` ile takma adını oluşturun (bu takma ad tek başına 4K bağlam ayarı oluşturmaz). Görsel model için `ollama pull qwen3.5:latest` komutunu kullanabilirsiniz.
4. `Kurulum TR.cmd` dosyasını çalıştırın.
5. Eski Ultron'u kapatıp `Start Ultron TR.cmd` dosyasını çalıştırın.

İlk çalıştırmada Whisper modeli indirilebilir. Ahmet Neural sesi internet gerektirir; Windows Türkçe çevrimdışı ses desteği ayrıca gerekir. API 8010, arayüz 5183 portlarını kullanır. Orijinal kişisel ayarlar yeni sürüme aktarılmaz.

Orijinal kaynak sürümünü kullananlar ayrıca küçük `OpenUltron_TR_Kurulum.zip` yama paketinden yararlanabilir.

## Sürüm durumu

**v0.1.0-alpha** — kaynak ve Python sözdizimi doğrulandı; gerçek Windows mikrofon testi, kapsamlı arayüz derlemesi ve tüm gelişmiş özelliklerin Türkçeleştirilmesi henüz tamamlanmadı. Model ağırlıkları ve kullanıcı kimlik bilgileri bu pakete dahil değildir.

## Atıf ve lisans

Türkçe uyarlama, [OpenUltron](https://github.com/codeWithNitish01/OpenUltron) projesine dayanır; orijinal proje Nitish ve katkıda bulunanlara aittir. OpenUltron, [OpenJarvis](https://github.com/open-jarvis/OpenJarvis) üzerine geliştirilmiştir. Bu çalışma bağımsız bir topluluk uyarlamasıdır; orijinal geliştiricilerle resmî bağlantı iddiasında bulunmaz.

Apache License 2.0. [LICENSE](LICENSE) ve [NOTICE](NOTICE) dosyaları korunur. Üçüncü taraf bileşenlerin lisansları ilgili kaynak ve bildirimlerde belirtilmiştir.
