# Secure Code Analyzer setup guide

[English](#english) | [Türkçe](#türkçe)

## English

### 1. Set up Python and Ollama

Install Python 3.10 or later and start Ollama. The analyzer uses the Python standard library. Download both models on the Ollama server. The initial downloads require internet access.

```sh
ollama pull nomic-embed-text:v1.5
ollama pull qwen2.5-coder:3b
ollama list
```

If Ollama is installed but stopped, run `ollama serve` in a separate terminal. The analyzer uses `http://127.0.0.1:11434` by default and requests CPU inference. If your server uses a different address or port, set `OLLAMA_HOST` in the terminal where you run Python.

```powershell
$env:OLLAMA_HOST = 'http://127.0.0.1:11434'
```

```sh
export OLLAMA_HOST=http://127.0.0.1:11434
```

In Ubuntu or WSL, use the local address when Python and Ollama run in the same environment. If Ollama runs on Windows and Python runs in WSL, use the address that is reachable from WSL. The analyzer connects directly to Ollama's API.

### 2. Build the CWE embedding index

Extract `rag.zip` and open a terminal in the folder containing `rag.py`. Run the following command in Ubuntu or WSL. On Windows, replace `python3` with `py -3`.

```sh
python3 rag.py index
```

The expected message is `956 CWE kaydı indekslendi.` (956 CWE entries indexed). The Nomic model converts the catalog text into numeric vectors called embeddings and saves them to `.rag/index.json`. During analysis, the analyzer embeds the source code and ranks CWE entries using vector similarity and relevant terms. It sends selected descriptions to Qwen along with the source and its language. Rebuild the index after changing the catalog.

### 3. Run the included examples

| Language | Command on Ubuntu or WSL | Expected finding |
| --- | --- | --- |
| Python | `python3 rag.py analyze examples/positive.py` | `bulgu_var`, CWE-78 |
| JavaScript | `python3 rag.py analyze examples/multilingual/js_2_positive.js` | `bulgu_var`, CWE-89 |
| Java | `python3 rag.py analyze examples/multilingual/jv_1_positive.java` | `bulgu_var`, CWE-89 |

The matching safe examples are `examples/negative.py`, `examples/multilingual/js_2_negative.js`, and `examples/multilingual/jv_1_negative.java`. Their expected status is `bulgu_yok`. The analyzer reads UTF-8 source as text, so you can inspect a Java or JavaScript file without installing its runtime. Each input may contain up to 2,800 characters.

### 4. Read the result and compare modes

- `bulgu_var` means a finding was reported. Each finding includes a CWE ID, a source line, evidence, a reason, and a suggested fix.
- `bulgu_yok` means the review produced no findings. `belirsiz` means the review was inconclusive.
- `getirilen_cwe` lists retrieved entries. `modele_verilen_cwe` lists the entries included in the model prompt. Retrieved entries are references. A reported finding requires evidence from the source.
- Add `--no-rag` before the filename to compare the same source without retrieved references. Both modes use the same local source checks.

```sh
python3 rag.py analyze --no-rag examples/multilingual/js_2_positive.js
python3 evaluate.py --suite smoke
python3 evaluate.py --suite python24
```

### 5. Troubleshoot the setup

If the analyzer cannot connect, verify that the Ollama server is running and that its port matches `OLLAMA_HOST`. On Ubuntu or WSL, try `curl http://127.0.0.1:11434/api/tags`. In PowerShell, try `Invoke-RestMethod http://127.0.0.1:11434/api/tags`. Substitute your actual port if it differs. If a model is missing, download it on the same server. If the index is missing or incompatible, run the index command again.

## Türkçe

## 1. Ollama ve Python

Python 3.10 veya üstü ve çalışan bir Ollama sunucusu gerekir. Python uygulaması ek paket istemez. İlk model indirmesinde internet gerekir.

```sh
ollama pull nomic-embed-text:v1.5
ollama pull qwen2.5-coder:3b
ollama list
```

Ollama kurulu fakat çalışmıyorsa ayrı bir terminalde `ollama serve` çalıştırın. Araç varsayılan olarak `http://127.0.0.1:11434` adresine bağlanır ve isteklerinde CPU kullanımını seçer. Farklı bir adres için PowerShell’de `$env:OLLAMA_HOST = "http://127.0.0.1:11434"`, Bash’te `export OLLAMA_HOST=http://127.0.0.1:11434` kullanın. Değeri çalışan Ollama sunucusunun adresine göre güncelleyin.

Ubuntu veya WSL içinde Python ve Ollama aynı ortamda çalışıyorsa yerel adresi kullanın. Ollama Windows’ta, Python WSL’de çalışıyorsa WSL içinden erişilebilen Ollama adresini girin. Bu komut satırı aracı Ollama API’sine doğrudan bağlanır. Mevcut Docker WebUI kurulumu ayrı olarak kullanılabilir.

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

## Sorun giderme

- Ollama bağlantısını Ubuntu/WSL’de `curl http://127.0.0.1:11434/api/tags`, PowerShell’de `Invoke-RestMethod http://127.0.0.1:11434/api/tags` ile kontrol edin.
- Model bulunamadıysa model indirme komutlarını uygulamanın bağlandığı Ollama sunucusunda çalıştırın.
- İndeks uyumsuzsa `rag.py index` komutunu yeniden çalıştırın.

[Ollama embedding API](https://docs.ollama.com/api/embed) · [Ollama chat API](https://docs.ollama.com/api/chat) · [MITRE CWE](https://cwe.mitre.org/)
