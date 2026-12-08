<h1 align="center"><img src="media/mycel-masthead.svg" width="900" alt="Mycel — Powered by Speak Query"></h1>

<p align="center">Mycel, yapay zekâ asistanını kullandığın araçlara tek bir MCP bağlantısıyla bağlar.<br>Örneğin bir fiyat listesinde hata ararken tablo bilgisayarında kalabilir. Asistan Mycel’den yalnızca incelemesi gereken satırları ister.</p>

<p align="center"><strong><a href="#kurulum">Kullandığım uygulamaya kur</a></strong> · <a href="https://mycel.speakquery.ai/#why">3D demoyu aç</a> · <a href="README.md">English</a></p>

<table>
<tr><th width="54%" align="left">Tanıtım filmi · 1:30</th><th width="46%" align="left">Mycel’i üç boyutlu incele</th></tr>
<tr>
<td valign="top"><a href="https://mycel.speakquery.ai/#film"><img src="media/mycel-launch-preview.gif" alt="Mycel tanıtım filminden hareketli önizleme. Sesli filmi açmak için seç."></a><br><a href="https://mycel.speakquery.ai/#film"><b>▶ Filmi oynat</b></a> · <a href="https://mycel.speakquery.ai/assets/mycel-launch.mp4">MP4</a></td>
<td valign="top"><a href="https://mycel.speakquery.ai/#why"><img src="media/demo-3d.gif" alt="Araç tanımları eklendikçe asistanın bağlam penceresinin nasıl dolduğunu gösteren üç boyutlu animasyon."></a><br><a href="https://mycel.speakquery.ai/#why"><b>3D modeli döndür ↗</b></a> ve sunucu sayısını değiştir.</td>
</tr>
</table>

<sub>Filmdeki 500 MB video örneği bir canlandırmadır. Mycel’in video özeti, dosya bilgilerini ve ana karelere referansları verir. Son karede eski kurulum komutu görünür. Güncel adımlar aşağıda.</sub>

## Kurulum

| Kullandığın uygulama | Nereden başlayacaksın? |
| --- | --- |
| **Codex · Cursor · Claude Code** | Bilgisayarında bir proje aç. [Kurulum metnini](#kurulum-metni) Codex sohbetine, Cursor’da Agent sohbetine veya Claude Code’un mesaj alanına yapıştır. Bu yöntem [Node.js LTS](https://nodejs.org/en/download) kullanır. |
| **Claude Desktop** | [Eklentiyi indir](https://github.com/SpeakQuery/mycel/releases/latest/download/mycel.mcpb), aç ve **Install** düğmesine bas. Yeni sohbete **Mycel’i kur** yaz. Önerdiği değişiklikleri inceleyip onayla. |
| **ChatGPT masaüstü** | Yerel MCP ayarları açıksa **Settings → MCP servers → Add server** yolunu izle. Tür olarak **STDIO**, ad olarak `mycel`, komut olarak `npx` gir. `-y`, `@speakquery/mycel` ve `serve` argümanlarını sırayla, ayrı ayrı ekle. Kaydet ve yeniden başlat. Aynı bilgisayardaki yerel Codex bu ayarı paylaşır. [Windows ayarları ve başlatma yardımı](docs/getting-started.md#desktop-startup) |
| **Tarayıcıda ChatGPT** | Yöneticinden `/mcp` ile biten Mycel HTTPS adresini al. **Plugins → + → Add custom MCP server** bölümünde sunucu adresini ve oturum açma ayarlarını gir. Ardından eklentiyi oluşturup yükle. [Bağlantı rehberi](https://developers.openai.com/api/docs/guides/custom-mcp-server) |

<a name="kurulum-metni"></a>

**Codex, Cursor veya Claude Code sohbetine yapıştır**

```text
Bu uygulamaya mycel adında yerel bir MCP sunucusu ekle. Başlatma komutunu npx -y @speakquery/mycel serve olarak ayarla.
Mevcut araçlarımdan hangilerini Mycel üzerinden bağlayabileceğimi göster ve birini seçmeme izin ver.
```

Yeni bir sohbette **“Mycel’e bağlı servislerimden birinin sunduğu bir aracı göster. Bu araç ne işe yarıyor?”** diye sor. Yalnızca Mycel’in kendi araçlarını görüyorsan [ilk servisini bağlayabilir veya örnek projeyi deneyebilirsin](docs/getting-started.md#connect-your-first-tool).

## Asistanın ne görüyor?

<table>
<tr><td width="60%" valign="middle"><a href="https://mycel.speakquery.ai/#explainer"><img src="media/mycel-explainer-poster.jpg" alt="Mycel nasıl çalışır? Videodaki şema, bir isteğin asistandan dosyalara, e-postaya ve diğer servislere gidişini gösteriyor."></a></td>
<td valign="middle"><strong>Bir isteğin yolunu izle · 2:22</strong><br><br>Mycel’in doğru aracı nasıl bulduğunu, büyük bir sonucu bilgisayarında nasıl sakladığını ve asistanın bu sonuca nasıl geri dönebildiğini gör.<br><br><a href="https://mycel.speakquery.ai/#explainer"><b>▶ Anlatım videosunu izle</b></a> · <a href="https://mycel.speakquery.ai/assets/mycel-explainer.mp4">MP4</a></td></tr>
</table>

## Denemelerde ne değişti?

| Görev | Doğrudan bağlantı | Mycel üzerinden |
| --- | ---: | ---: |
| 20.000 satırlık tabloda bir hatalı satırı bulmak | 12 tur · 34,5 sn | **4 tur · 6,6 sn** |
| Google Stitch ile altı uygulama ekranı tasarlamak | 0,087 $ | **0,013 $** |

Her satır Claude Code’da yapılan tek bir karşılaştırmayı gösterir. Tablo denemesinde önbellek kapalıydı. Stitch maliyetleri, komut satırı aracının tahminleridir. [Deney koşulları ve ayrıntılı sonuçlar](GUIDE.md)

<p align="center"><img src="media/before-after.svg" width="860" alt="Tablo analizi, arayüz tasarımı, veri kontrolü ve araç tanımlarının kapladığı alan için dört karşılaştırma."></p>

<table>
<tr><td width="50%" valign="top"><a href="https://mycel.speakquery.ai/#calculator"><img src="media/demo-calculator.gif" alt="Tasarruf hesaplayıcısındaki değerlerin değişimini gösteren hareketli önizleme."></a></td>
<td valign="middle"><b>Kendi araçlarınla nasıl görünürdü?</b><br><br>Sunucu ve araç sayılarını değiştir. Uygulama bütün araç tanımlarını baştan yüklüyorsa bunların konuşmada ne kadar yer kaplayacağını gör. Az sayıda araçla Mycel daha fazla yer kaplayabilir.<br><br><a href="https://mycel.speakquery.ai/#calculator"><b>Hesaplayıcıyı aç ↗</b></a></td></tr>
</table>

<details>
<summary><strong>Diğer animasyon ve grafikler</strong> · bağlam, araç çağrıları ve onaylar</summary>

<p><img src="media/anim-context.svg" width="860" alt="Sunucular eklendikçe tüm tanımları baştan yükleyen bir istemcide bağlamın dolması."></p>
<p><img src="media/anim-roundtrips.svg" width="860" alt="Aynı örnek işte 17 araç çağrısının Mycel aracılığıyla tek model turunda yürütülmesi."></p>
<p><img src="media/anim-guard.svg" width="860" alt="Güvenilmeyen bir sayfadan gelen yazma isteği kullanıcı onayına alınıyor."></p>
<p><img src="media/anim-counter.svg" width="860" alt="Dört örnek ölçümü gösteren hareketli sayaç."></p>
<p><img src="media/chart-scaling.svg" width="860" alt="Sunucu sayısıyla birlikte araç tanımlarının kapladığı alan."></p>
<p><img src="media/chart-conversation.svg" width="860" alt="30 turluk örnek görüşmede araç tanımlarının toplam büyüklüğü."></p>
<p><img src="media/chart-fullscale.svg" width="860" alt="En büyüğü 420 araç içeren üç katalogdaki araç tanımlarının karşılaştırması."></p>

</details>

[Proje sitesi](https://mycel.speakquery.ai/) · [Teknik rehber](GUIDE.md) · [Yapılandırma](docs/configuration.md) · [Apache 2.0 lisansı](LICENSE)
