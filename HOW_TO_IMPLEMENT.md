# Secure Code Analyzer kurulum ve uygulama rehberi

## 1. Ollama ve Python

Python 3.10 veya üstü ve çalışan bir Ollama sunucusu gerekir. Python uygulaması ek paket istemez. İlk model indirmesinde internet gerekir.

```sh
ollama pull nomic-embed-text:v1.5
ollama pull qwen2.5-coder:3b
ollama list
```

Ollama kurulu fakat çalışmıyorsa ayrı bir terminalde `ollama serve` çalıştırın. Araç varsayılan olarak `http://127.0.0.1:11434` adresine bağlanır ve isteklerinde CPU kullanımını seçer. Farklı bir adres için PowerShell’de `$env:OLLAMA_HOST = "http://127.0.0.1:11434"`, Bash’te `export OLLAMA_HOST=http://127.0.0.1:11434` kullanın. Değeri çalışan Ollama sunucusunun adresine göre güncelleyin.

Ubuntu veya WSL içinde Python ve Ollama aynı ortamda çalışıyorsa yerel adresi kullanın. Ollama Windows’ta, Python WSL’de çalışıyorsa WSL içinden erişilebilen Ollama adresini girin. Bu komut satırı aracı Ollama API’sine doğrudan bağlanır.

### Ollama Docker içinde çalışıyorsa (Open WebUI kurulumu)

Modelleri Ollama’nın çalıştığı konteynerin içine indirin. Konteyner adını `docker ps` ile öğrenin. Aşağıda adın `ollama` olduğu varsayılmıştır.

```sh
docker ps
docker exec -it ollama ollama pull nomic-embed-text:v1.5
docker exec -it ollama ollama pull qwen2.5-coder:3b
docker exec -it ollama ollama list
```

`rag.py` konteynerin dışında, ana makinede çalışır ve Ollama’ya `11434` portundan bağlanır. Bu portun konteyner başlatılırken dışarı açılmış olması gerekir (`-p 11434:11434`). Bağlantıyı `curl http://127.0.0.1:11434/api/tags` ile kontrol edin. Model listesi dönüyorsa ek ayar gerekmez. Sonraki adımlar normal kurulumla aynıdır. İndirilen modeller Open WebUI’nin model listesinde de görünür.

## 2. Bilgi tabanını vektörleştirin

ZIP’i açın ve `rag.py` dosyasını içeren dizine geçin. Aşağıdaki komutlarda Ubuntu/WSL için `python3`, Windows için `py -3` kullanın.

```sh
python3 rag.py index
```

Beklenen ileti `956 CWE kaydı indekslendi.` Nomic modeli, `data/cwe.json` içindeki CWE başlık ve açıklamalarını 24 kayıtlık gruplar hâlinde embedding vektörlerine dönüştürür. Yerel indeks `.rag/index.json` içine yazılır. İlk oluşturma CPU’ya göre zaman alabilir. Katalog değişirse indeksi yeniden oluşturun.

Analiz sırasında kaynak metni aynı modelle sorgu vektörüne çeviririz. Vektör benzerliğini CWE başlık terimleri ve elle seçilmiş dil ve kütüphane terimleriyle birleştiririz. İlgili teknik terim bulunursa önceki uzman kayıtlarına ilk üçte en fazla iki yer ayrılır. Diğer yerler geniş katalogdan doldurulur. Qwen, terimle desteklenen uzman referanslarını görür. Bu tür bir referans bulunamazsa geniş katalogdaki ilk aday, kaynak kod ve dil adıyla birlikte Qwen’e gönderilir.

Katalog MITRE CWE 5.0’ın 984 zayıflığından 956’sını içerir. Kullanımdan kaldırılmış 28 zayıflık ve gezinme görünümleri indeks kapsamı dışındadır. Resmî XML ZIP’inden kataloğu yeniden üretmek için `python3 tools/import_cwe.py <CWE-XML-ZIP>` çalıştırın. Kaynak sürümü ve kullanım koşulları `data/` dizinindedir.

Bazı açık kaynak desenleri, her iki modda da modele odak sorusu ekler. Örneğin sertifika doğrulamasını kapatan bir seçenek varsa modelden bunun davranışını kaynak üzerinden kontrol etmesi istenir. Odak sorusu kendi başına bir bulgu üretmez.

## 3. Üç dilde analiz çalıştırın

| Dil | Komut | Sorunlu örnekte beklenen |
|---|---|---|
| Python | `python3 rag.py analyze examples/positive.py` | `bulgu_var`, CWE-78 |
| JavaScript | `python3 rag.py analyze examples/multilingual/js_2_positive.js` | `bulgu_var`, CWE-89 |
| Java | `python3 rag.py analyze examples/multilingual/jv_1_positive.java` | `bulgu_var`, CWE-89 |

Güvenli eşler `examples/negative.py`, `examples/multilingual/js_2_negative.js` ve `examples/multilingual/jv_1_negative.java` dosyalarıdır. Beklenen durum `bulgu_yok`. Kaynaklar UTF-8 metin olarak okunur. Java ya da JavaScript çalışma ortamı gerekmez. Bir analiz girdisi 2.800 karaktere kadar olabilir.

Dosya uzantısı dili belirler. Python, JavaScript ve Java ana kapsamdır. TypeScript, Go ve C# için küçük örnek denemeleri vardır. Rust, PHP, Ruby, Kotlin, C ve C++ uzantıları da modele dil adıyla aktarılır. Bu uzantılar deneysel kapsamda değerlendirilir. Bilinmeyen uzantıda araç açıklayıcı bir hata verir.

## 4. Sonucu okuyun

- `dil` ve `deneysel_dil` analiz kapsamını gösterir.
- `getirilen_cwe` aramada bulunan, `modele_verilen_cwe` ise Qwen’e gerçekten aktarılan kayıtları listeler.
- Her bulguda CWE, satır, kaynak alıntısı, somut davranışa ilişkin gerekçe ve düzeltme önerisi bulunur. Alıntı kaynakta tek bir farklı satırda bulunuyorsa satır düzeltilir. Doğrulanamayan alıntı bulgu olarak sunulmaz.
- `kaynak` alanı bulgunun modelden, doğrudan kaynak deseninden veya ikisinden geldiğini gösterir. Statik denetimler açık TLS ayarı, doğrudan nesne açma veya güvenlik belirtecinde genel amaçlı rastgelelik gibi sınırlı desenleri kapsar ve iki modda da aynıdır. Model hatası sırasında eldeki statik kanıt gösterilirse `inceleme` belirsiz kalır ve `model_hatasi` doldurulur.
- `belirsiz` daha fazla bağlama veya incelemeye ihtiyaç olduğunu gösterir. `bulgu_yok`, çalıştırılan incelemede bulgu üretilemediği anlamına gelir.
- Python sözdizimi denetimi yalnızca Python kaynaklarına uygulanır. JavaScript’te açık bağlanmış sorgu parametreleri ve Java’da basit JDBC hazırlama, değer bağlama ve çalıştırma desenleri kendi dil kurallarıyla kontrol edilir. Bu kontroller yalnızca ilgili SQL enjeksiyonu adayını etkiler.
- Bazı açık kabuksuz görüntüleme çağrıları ve JavaScript metin özelliği atamaları da kendi CWE adayları için kontrol edilir. Kaynakta açık bir korumayla çeliştiği için elenen adaylar `elenen_bulgular` alanında görülebilir.
- HTML ve dosya yolu için bazı yerel girdi akışları da incelenir. Açık veri akışı, alıntılanabilir işlem satırıyla birlikte statik bulgu olarak gösterilebilir. Python’da yerel bir değişkende tutulan sabit SQL ve ayrı değer bağlama da tanınır. Karmaşık kontrol akışı ile işlevler arası akış incelemesi daha sınırlıdır.
- Açık sayısal işlemlerde sıfır denetimi, tanınan bazı dosya API’lerinde kaynak kapatma, açık TLS doğrulama ayarları ve sabit kimlik bilgileri de kontrol edilir. Güvenlik belirteci için genel amaçlı rastgele üreteç doğrudan görünüyorsa daha özel CWE-338 seçilebilir.
- `taint_checks.py` kaynak→hedef (taint) kontrolleri yapar. Python’da AST ile, Java’da satır düzeyinde, dış girdinin (`request.args`, `request.form`, `input()`, `sys.argv`, `getParameter`, `getHeader`, çerezler) korumasız bir işleme ulaşıp ulaşmadığı izlenir: komut çalıştırma (CWE-78), kod çalıştırma (CWE-94), SQL (CWE-89), dosya yolu (CWE-22), dosya yükleme (CWE-434), HTML yanıtı (CWE-79), yönlendirme (CWE-601), sunucu tarafı istek (CWE-918), LDAP (CWE-90), XPath (CWE-643), günlük (CWE-117) ve düzenli ifade (CWE-1333). `escape`, `secure_filename`, `int()` gibi temizleme işlevleri ve izin listesi karşılaştırmaları girdiyi temiz sayar. Ayrıca doğrudan tehlikeli kullanımlar aranır: güvensiz serileştirme (CWE-502), `debug=True` (CWE-215), `mktemp` (CWE-377), kapatılan sertifika veya imza doğrulaması (CWE-295, CWE-347), koda gömülü parola (CWE-798), parolada zayıf özet (CWE-328), sabit IV veya tuz (CWE-329, CWE-760), kısa anahtar (CWE-326), güvenlik değerinde tahmin edilebilir rastgelelik (CWE-330) ve kullanıcıya döndürülen yığın izi (CWE-209). Java’da ayrıca MD5/SHA-1 ile özet (CWE-328), `setSecure(false)` ile gönderilen çerez (CWE-614) ve güvenlik bağlamında `java.util.Random`/`Math.random` (CWE-330) yakalanır. Bu bulgular `kaynak: statik` olarak görünür ve iki modda da aynıdır.

## 5. Testleri tekrar çalıştırın

```sh
python3 evaluate.py --suite smoke
python3 evaluate.py --suite python24
python3 evaluate.py --suite development
python3 evaluate.py --suite pilot
python3 evaluate.py --suite holdout
python3 evaluate.py --suite experimental
python3 evaluate.py --suite stress
```

`stress` seti güvenli ve sorunlu yakın örnekleri, yorum ve metin içindeki yanıltıcı terimleri ve bazı Java kaynak denetimlerinin sınırlarını karşılaştırır.

Değerlendirme varsayılan olarak her örneği RAG’li ve RAG’siz çalıştırır. Tek mod için `--mode rag` veya `--mode baseline` ekleyin. Tek bir analizde referansları kapatmak için `rag.py analyze --no-rag <dosya>` kullanın. Raporlarda hedef CWE eşleşmesi, model ve statik bulgular, güvenli örnekte bulgusuz sonuç, arama sonuçları ve süre saklanır. Hedef, ilgili CWE kimliğinin tam eşleşmesidir. Hata ve belirsizlik ayrı izlenir. `pilot`, iyileştirme kararını etkileyen ilk JavaScript ve Java örnekleridir. `holdout`, son sürüm seçildikten sonra kullanılan yeni örneklerdir.

## 6. Open WebUI ile kullanım (isteğe bağlı)

Open WebUI, Ollama modelleriyle tarayıcıdan sohbet etmeyi sağlayan bir arayüzdür. Kendi RAG özelliği vardır: yüklenen belgeleri parçalara ayırır, embedding ile indeksler ve sorulan soruya en yakın parçaları modele bağlam olarak verir. Aynı CWE bilgi tabanını bu yolla da kullanabilirsiniz. Menü adları Open WebUI sürümüne göre biraz farklı olabilir.

**1. Embedding modelini seçin (önerilir).** *Admin Panel → Settings → Documents* bölümünde *Embedding Model Engine* için `Ollama`, model için `nomic-embed-text:v1.5` seçip kaydedin. Böylece komut satırı aracıyla aynı embedding modeli kullanılır. Bu ayarı belge yükledikten sonra değiştirirseniz belgeleri yeniden yükleyin.

**2. Bilgi tabanını yükleyin.** *Workspace → Knowledge* bölümünde yeni bir bilgi tabanı oluşturun (örnek ad: `CWE`). Paketteki `data/cwe-webui.md` dosyasını yükleyin. Bu dosya `data/cwe.json` ile aynı 956 kaydı içerir; her CWE ayrı bir başlıktır.

**3. Güvenlik incelemesi modelini oluşturun.** *Workspace → Models* bölümünde yeni bir model ekleyin:

- Ad: `Secure Code Analyzer`
- Temel model: `qwen2.5-coder:3b`
- Knowledge: 2. adımda oluşturduğunuz `CWE` bilgi tabanı
- System prompt:

```text
You are a secure code reviewer. The user pastes Python, JavaScript or Java code.

Decide whether the code is vulnerable:
- VULNERABLE: outside input (function parameter, request data, user input) is put into a SQL query, OS command, file path, HTML output, eval or redirect by string concatenation, f-string, format or template.
- SAFE: the input is passed separately as a bound parameter (placeholders such as ?, $1, %s, :name with a separate argument list, or PreparedStatement setString), or it is escaped or checked against an allowlist. A placeholder with a separate parameter list is NOT SQL injection.

Start your answer with exactly one line: "Sonuç: AÇIK VAR" or "Sonuç: AÇIK YOK".
If AÇIK VAR, then give: CWE ID and name (use the CWE entries in the context), line, vulnerable code, short reason, fix.
If AÇIK YOK, explain in one sentence which protection makes it safe.
Write the explanation in Turkish.
```

- *Advanced Params* içinde `Temperature` değerini `0` yapın. Böylece aynı kod için hep aynı cevap gelir.

**4. Deneyin.** Yeni sohbette `Secure Code Analyzer` modelini seçin ve incelenecek kodu yapıştırın. Cevap `Sonuç: AÇIK VAR` ya da `Sonuç: AÇIK YOK` satırıyla başlar; açık varsa CWE, satır, gerekçe ve düzeltme önerisi gelir. Örneğin `examples/sql_positive.py` için CWE-89 (SQL injection) beklenir; `examples/sql_negative.py` için açık beklenmez. Bilgi tabanını model oluşturmadan tek bir sohbette kullanmak için mesaj kutusuna `#` yazıp `CWE` bilgi tabanını seçebilirsiniz.

Open WebUI, kodu sohbet ekranından hızlıca incelemek için uygundur. Satır doğrulaması yapılmış JSON rapor, statik kontroller ve veri akışı analizi için komut satırı aracını (`rag.py analyze`) kullanın; README'deki ölçümler bu araçla yapılmıştır.

## Sorun giderme

- Ollama bağlantısını Ubuntu/WSL’de `curl http://127.0.0.1:11434/api/tags`, PowerShell’de `Invoke-RestMethod http://127.0.0.1:11434/api/tags` ile kontrol edin.
- Model bulunamadıysa model indirme komutlarını uygulamanın bağlandığı Ollama sunucusunda çalıştırın.
- İndeks uyumsuzsa `rag.py index` komutunu yeniden çalıştırın.

[Ollama embedding API](https://docs.ollama.com/api/embed) · [Ollama chat API](https://docs.ollama.com/api/chat) · [MITRE CWE](https://cwe.mitre.org/)
