# Mycel

[English](README.md)

Mycel, yapay zekâ asistanının kullandığın araçlara MCP üzerinden tek bağlantıyla ulaşmasını sağlar. Örneğin bir araç büyük bir hesap tablosu döndürdüğünde asistan, Mycel ile yalnızca ihtiyacı olan satırları okuyabilir.

## Kullandığın uygulamaya Mycel’i kur

**Codex, Cursor veya Claude Code** · Bilgisayarında bir proje aç. Aşağıdaki metni **Codex sohbetine**, **Cursor’da Agent sohbetine** veya **Claude Code’un mesaj alanına** yapıştır. Bilgisayarında Node.js yoksa önce [Node.js LTS sürümünü yükle](https://nodejs.org/en/download).

```text
Bu uygulamaya mycel adında yerel bir MCP sunucusu ekle. Başlatma komutunu npx -y @speakquery/mycel serve olarak ayarla.
Mevcut araçlarımdan hangilerini Mycel üzerinden bağlayabileceğimi göster ve birini seçmeme izin ver.
```

**Claude Desktop** · [Mycel’in Claude Desktop eklentisini indir](https://github.com/SpeakQuery/mycel/releases/latest/download/mycel.mcpb). Dosyayı aç, **Install** düğmesine bas ve yeni bir Claude sohbetine **Mycel’i kur** yaz. Bulduğu araçları inceleyip istediğin değişiklikleri onayla.

**ChatGPT masaüstü uygulaması** · Yerel MCP ayarların açıksa **Settings → MCP servers → Add server** yolunu izle. Tür olarak **STDIO**, ad olarak `mycel`, komut olarak `npx` gir. `-y`, `@speakquery/mycel` ve `serve` argümanlarını bu sırayla, ayrı ayrı ekle. Bu yöntem [Node.js LTS](https://nodejs.org/en/download) kullanır. Kaydet ve yeniden başlat. Aynı bilgisayarda yerel Codex’e Mycel’i eklediysen ChatGPT bu ayarı paylaşır. [Windows ayarları ve başlatma yardımı](docs/getting-started.md#desktop-startup)

**Tarayıcıda ChatGPT** · Çalışma alanı yöneticinden Mycel sunucunuzun `/mcp` ile biten HTTPS adresini al. **Plugins → + → Add custom MCP server** bölümünde ad olarak `Mycel` yaz, **Server URL** alanına adresi gir, yöneticinin belirttiği şekilde oturum aç, ardından eklentiyi oluşturup yükle. Bu yol, çalışma alanın için hazırlanmış bir sunucu bağlantısı gerektirir. [OpenAI bağlantı rehberi](https://developers.openai.com/api/docs/guides/custom-mcp-server)

## Çalıştığını nasıl anlarım?

Uygulamada yeni bir sohbet açıp **“Mycel’e bağlı servislerimden birinin sunduğu bir aracı göster. Bu araç ne işe yarıyor?”** diye sor. Yalnızca Mycel’in kendi araçlarını görüyorsan ilk servisini bağla. [İlk aracını bağla veya örnek projeyi dene](docs/getting-started.md#connect-your-first-tool).

[![Asistanın Mycel üzerinden birden fazla araca ulaşmasını gösteren animasyon](media/demo-3d.gif)](https://mycel.speakquery.ai/#why)

[Proje sitesi](https://mycel.speakquery.ai/) · [Teknik rehber ve ölçümler](GUIDE.md) · [Yapılandırma](docs/configuration.md) · [Apache 2.0 lisansı](LICENSE)

Mycel — Powered by Speak Query
