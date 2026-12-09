# Secure Code Analyzer

Python, JavaScript ve Java kaynak kodunu güvenlik açısından inceleyen, Ollama üzerinde CPU ile yerel çalışan bir RAG sistemi.

## Grup

- **Grup numarası:** Takım-5
- **Üyeler:**
  - Mehmet Berkay Yalçın (Secure Coding) - 22118080045
  - Barış Yıldırım (Secure Coding) - 23118080081
  - Berat Demir (Scripting Languages) - 23118080762

## Lisans

Bu proje [MIT Lisansı](LICENSE) ile lisanslanmıştır.

## Proje

Araç bir kaynak dosyasını metin olarak okur ve dilini uzantısından tanır. İncelenen program çalıştırılmaz. Bulgu varsa ilgili CWE numarasını, satırı, kaynak alıntısını, gerekçeyi ve düzeltme önerisini raporlar.

| Parça | Görevi |
|---|---|
| MITRE CWE 5.0 kataloğu (956 kayıt) | RAG bilgi tabanı |
| `nomic-embed-text:v1.5` | Katalog ve kod için embedding |
| `qwen2.5-coder:3b` | Kodu ve getirilen CWE açıklamalarını okuyup rapor üretir |
| Kaynak kodu kontrolleri | TLS doğrulamasının kapatılması gibi bilinen desenleri doğrudan yakalar |
| Veri akışı analizi (`taint_checks.py`) | Kullanıcı girdisinin komut, SQL, dosya yolu, `eval` gibi tehlikeli çağrılara ulaşıp ulaşmadığını izler |
| Ollama | İki modeli yerel olarak CPU'da çalıştırır |

## Teslim paketi

Teslim paketi [`rag.zip`](rag.zip) dosyasıdır. İçinde şunlar var:

- RAG kodu (`rag.py`, `direct_checks.py`, `runtime_checks.py`, `source_context.py`, `taint_checks.py`)
- Bilgi tabanı (`data/cwe.json`), Open WebUI'ye yüklenecek Markdown biçimi (`data/cwe-webui.md`) ve kaynak bilgisi (`data/CWE-NOTICE.md`)
- Örnek dosyalar (`examples/`) ve test setleri (`benchmarks/`, `evaluate.py`)
- **`HOW_TO_IMPLEMENT.md`**: Ollama ve Ubuntu/WSL kurulumu, örnek çalıştırmalar ve Open WebUI ile kullanımı anlatan rehber

## Hızlı başlangıç

```sh
ollama pull nomic-embed-text:v1.5
ollama pull qwen2.5-coder:3b

unzip rag.zip -d rag && cd rag
python3 rag.py index                                              # 956 CWE kaydı indekslenir
python3 rag.py analyze examples/multilingual/js_2_positive.js     # beklenen: CWE-89
python3 rag.py analyze --no-rag examples/multilingual/js_2_positive.js
```

Windows'ta `python3` yerine `py -3` kullanın. Ek Python paketi gerekmez (Python 3.10+).

Open WebUI kullanıyorsanız aynı CWE bilgi tabanını arayüzden de kullanabilirsiniz; adımlar `HOW_TO_IMPLEMENT.md` dosyasının 6. bölümünde.

## Sonuçlar

Tüm ölçümler `qwen2.5-coder:3b` ile CPU'da, sıcaklık 0 ile yapıldı. "RAG'siz" satırı `--no-rag` modudur.

| Test seti | RAG'li | RAG'siz |
|---|---|---|
| Grubun test setleri (109 örnek: smoke, python24, development, pilot, holdout, experimental, stress) | 106/109 | 96/109 |
| OWASP Benchmark Java (72 örnek: 36 açıklı, 36 güvenli) | 56/72 | 56/72 |
| SecurityEval Python (121 açıklı örnek, doğru CWE bulunması) | 50/121 | 50/121 |
| Elle yazılmış 12 güvenli Python örneği (yanlış bulgu üretilmemesi) | 12/12 | 12/12 |

Notlar:

- Grubun test setlerinde RAG, RAG'siz moda göre 10 örnek daha fazla doğru sonuç veriyor (106 vs 96).
- OWASP Benchmark ve SecurityEval dışarıdan alınan, yaygın kullanılan güvenlik test setleridir. Veri akışı analizinin eklenmesiyle sonuç OWASP'ta 36/72'den 56/72'ye, SecurityEval'de 8/121'den 50/121'e yükseldi.
- Statik kontroller ve veri akışı analizi iki modda da çalışır; bu yüzden dış setlerde iki sütun aynıdır. RAG, modelin doğru CWE kaydını seçmesine ve gerekçe ile düzeltme önerisi üretmesine katkı sağlar.
- Güvenli örneklerin hiçbirinde yanlış bulgu üretilmedi.

## Kullanım notları

- Desteklenen diller: Python (AST tabanlı veri akışı analizi), JavaScript ve Java.
- Tek seferde en fazla 2800 karakterlik kaynak dosyası incelenir; büyük dosyalar parça parça verilebilir.
- Open WebUI ile kullanım için `HOW_TO_IMPLEMENT.md` dosyasının 6. bölümüne bakın.

## English

Secure Code Analyzer reviews Python, JavaScript, and Java source files as text using local Ollama models on CPU. It retrieves relevant entries from a 956-entry CWE catalog, then combines the model review with source checks. The dedicated data-flow checks in this package cover Python and Java.

The [project archive](rag.zip) includes the [setup guide](HOW_TO_IMPLEMENT.md) in Turkish, example files, and the project's evaluation tool. The guide covers terminal use, Docker-hosted Ollama, and a separate Open WebUI knowledge-base setup. The results above were obtained with the command-line analyzer. See **Grup** for Team 5 members and course information, and [LICENSE](LICENSE) for the MIT license.
