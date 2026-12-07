# Secure Code Analyzer

[Türkçe](#türkçe) | [English](#english)

## Türkçe

Ollama üzerinde yerel çalışan çok dilli kaynak kod inceleme prototipi. Araç, kaynak dilini dosya uzantısından belirler, CWE özetlerini arar ve kaynak satırlarıyla ilişkilendirilmiş bir rapor üretir. Ana kapsam Python, JavaScript ve Java’dır. Ek diller deneysel olarak işaretlenir.

| Teslim bilgisi | Değer |
|---|---|
| Grup numarası | 5 |
| Lisans | [MIT](LICENSE) |

### Takım 5 üyeleri

| Ad soyad | Öğrenci numarası | Ders |
| --- | --- | --- |
| Mehmet Berkay Yalçın | 22118080045 | Secure Coding |
| Barış Yıldırım | 23118080081 | Secure Coding |
| Berat Demir | 23118080762 | Scripting Languages |

- [rag.zip](rag.zip)
- [Kurulum, embedding ve üç dilde örnek çalıştırma](HOW_TO_IMPLEMENT.md). Rehber ZIP’in içinde de yer alır.

ZIP, kaynak kodu, test örnekleri ve 956 kayıt içeren CWE bilgi tabanını içerir. Katalog sürümü, MITRE atfı ve kullanım koşulları ZIP içindeki `data/` klasöründe yer alır. Proje kodu MIT lisanslıdır. Ollama modelleri kendi lisanslarına tabidir.

## English

Secure Code Analyzer runs locally with Ollama. It detects the source language from the file extension, retrieves relevant CWE descriptions, and reports potential security issues with references to source lines. Python, JavaScript, and Java are the primary supported languages. Additional languages are marked as experimental.

| Project information | Details |
| --- | --- |
| Team number | 5 |
| License | [MIT](LICENSE) |

### Team 5 members

| Name | Student ID | Course |
| --- | --- | --- |
| Mehmet Berkay Yalçın | 22118080045 | Secure Coding |
| Barış Yıldırım | 23118080081 | Secure Coding |
| Berat Demir | 23118080762 | Scripting Languages |

- [Project archive](rag.zip)
- [Setup, embeddings, and examples in all three languages](HOW_TO_IMPLEMENT.md) (English and Turkish). The guide is also included in the archive.

The archive contains the source code, test examples, and a knowledge base with 956 CWE entries. The archive’s `data/` directory contains the catalog version, MITRE attribution, and terms of use. The project code is MIT-licensed. Ollama models are subject to their own licenses.
