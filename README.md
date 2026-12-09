# Secure Code Analyzer

[Türkçe](#türkçe) | [English](#english)

## Türkçe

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

Secure Code Analyzer reviews Python, JavaScript, and Java source code for security issues. It runs locally on CPU using Ollama. It reads source files as text and reports the CWE, source line, evidence, reason, and suggested fix.

### Team and license

| Team | Member | Student ID | Course |
| --- | --- | --- | --- |
| 5 | Mehmet Berkay Yalçın | 22118080045 | Secure Coding |
| 5 | Barış Yıldırım | 23118080081 | Secure Coding |
| 5 | Berat Demir | 23118080762 | Scripting Languages |

The project is released under the [MIT License](LICENSE).

### How it works

| Component | Role |
| --- | --- |
| MITRE CWE 5.0 catalog | Knowledge base with 956 weakness entries |
| nomic-embed-text:v1.5 | Embeddings for the catalog and source queries |
| qwen2.5-coder:3b | Local model that reviews code with the retrieved references |
| Source and data-flow checks | Identify selected unsafe patterns. Dedicated data-flow analysis covers Python and Java. |

### Setup and usage

Extract [rag.zip](rag.zip). It contains the analyzer, CWE data, examples, evaluation scripts, and the [setup guide](HOW_TO_IMPLEMENT.md). The guide is in Turkish and covers Ollama, Ubuntu/WSL, Docker, and Open WebUI. For a quick terminal check, run these commands from the extracted folder with Ollama running.

```sh
ollama pull nomic-embed-text:v1.5
ollama pull qwen2.5-coder:3b
python3 rag.py index
python3 rag.py analyze examples/multilingual/js_2_positive.js
python3 rag.py analyze --no-rag examples/multilingual/js_2_positive.js
```

On Windows, use `py -3` in place of `python3`. Python 3.10 or later is required. The analyzer accepts up to 2,800 characters per source file. Open WebUI uses its own retrieval flow with the supplied CWE document. The reported measurements refer to the command-line analyzer.

### Team-reported evaluation

| Test set | With RAG | Without RAG |
| --- | ---: | ---: |
| Team benchmark suites | 106/109 | 96/109 |
| OWASP Benchmark Java subset | 56/72 | 56/72 |
| SecurityEval Python, target CWE detected | 50/121 | 50/121 |
| Safe Python checks | 12/12 | 12/12 |

Both command-line modes use the same static checks. The team benchmarks are results on the tested examples.
