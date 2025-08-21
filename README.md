# Justice_AI
Justice ai for a fairer system 
Justice‑AI — Adil, Şeffaf ve Denetlenebilir Yargı Motoru

Kısa özet: Justice‑AI, insan hatasını, önyargıyı ve yavaşlığı azaltmak için tasarlanmış; delil‑merkezli, gerekçeli ve denetlenebilir bir yapay zekâ yargı mimarisidir. Amaç, hak ile merhameti birlikte, tutarlı ve tekrar üretilebilir biçimde işletmek; kararları satır‑satır delil referanslarıyla açıklamaktır.

⸻

İçindekiler
	1.	Neden böyle bir sistem? (Problem Tanımı)
	2.	Tasarım İlkeleri (Hak + Merhamet)
	3.	Sistem Rolleri ve Bileşenler
	4.	Delil Mimarisi: Evidence Graph & Zincirleme Muhafaza
	5.	Dava Yaşam Döngüsü (Uçtan Uca Akış)
	6.	Model Sayısı ve Görevleri
	7.	Eğitim Stratejisi ve Bilgi Kaynakları
	8.	Karar Mekanizması ve Puanlama
	9.	Merhamet (Clemency) Katsayısı ve Hafifletici/Ağırlaştırıcı Kriterler
	10.	Yakınsama Kriteri ve Temyiz
	11.	Gizlilik, Güvenlik ve Etik Güvenceler
	12.	MVP Yol Haritası ve Başlangıç Alanları
	13.	Depolama, Dağıtım ve Günlükleme
	14.	API Taslağı (REST/gRPC)
	15.	Şema Örnekleri (JSON)
	16.	Örnek Senaryo: İsim Düzeltme (Marie→Maria)
	17.	Metrikler ve Kalite Güvencesi
	18.	Tehdit Modeli ve Red‑Team Testleri
	19.	Yönetişim, Lisans ve Toplumsal Kabul
	20.	Sık Sorulan Sorular (Soru‑Cevap)
	21.	Repo Yerleşimi Önerisi
	22.	Roadmap

⸻

Neden böyle bir sistem? (Problem Tanımı)
	•	İnsan hatası ve yorgunluk: Manuel veri girişleri (ör. Maria→Marie), uzun dosyalarda delil kaçırma.
	•	Tutarsızlık ve önyargı: Benzer dosyalarda farklı kararlar; tarafın görünümü, statüsü, ırkı vb. dışsal etkiler.
	•	Yavaşlık ve maliyet: Basit işlemlerde bile aylar/ yıllar; yüksek kamu ve taraf maliyeti.
	•	Şeffaflık eksikliği: “Neden böyle karar verildi?” sorusuna izlenebilir, kanıta dayalı net yanıt yok.

Justice‑AI bu sorunları; delil‑merkezli, açıklanabilir, denetlenebilir ve yakınsama odaklı bir AI yargı hattıyla çözer.

⸻

Tasarım İlkeleri (Hak + Merhamet)
	1.	Hak (adalet): Kararlar delil ve hukuk normu üzerine inşa edilir; keyfîlik yoktur.
	2.	Merhamet: Pişmanlık, tekrarlama riski, sosyal koşullar gibi insani boyutlar şeffaf katsayılarla değerlendirilir.
	3.	Eşitlik: Taraf‑LLM’ler aynı model/sürüm/limit ile çalışır (silahların eşitliği).
	4.	Açıklanabilirlik: Her hüküm gerekçeli; delil referansları satır‑satır.
	5.	Denetlenebilirlik: Konsensus ve tutarlılık metrikleri, hash’li immutable günlükler.
	6.	Körleme: Hakim‑AI taraf kimliğini görmez (Taraf‑1/Taraf‑2).
	7.	Yasa Kaynağı Modu:
	•	Secular‑Law Mode (ülke mevzuatı/ içtihat)
	•	Sharia‑Law Mode (Kur’an, sahih hadis, fıkıh, içtihat)
	•	Hybrid Mode (yerel hukuk + şer’î ilkeler)

⸻

Sistem Rolleri ve Bileşenler
	•	Taraf Avukatı (Advocate‑LLM) x2: Her taraf için eşit koşullarda argüman inşası; delil→iddia haritası.
	•	Hakim‑AI (Decider): Delile doğrudan bakar; hukuk uygunluk kontrol listesi ve hüküm taslağı üretir.
	•	Jüri‑Ensemble (10 model): Bağımsız oy + gerekçe; konsensus metriği üretir.
	•	Fairness‑Auditor (≥2 model): Önyargı/ayrımcılık tespiti; kırmızı bayrak.
	•	Forensic‑AI: Görsel/işitsel/metadata sahteciliği kontrolü; otantiklik skorları.
	•	Retrieval & Norm Engine: Kanun/ayet/hadis/ içtihat arama; RAG katmanı.
	•	Chain‑of‑Custody (CoC): Hash + zaman damgası + imza + append‑only log.

⸻

Delil Mimarisi: Evidence Graph & Zincirleme Muhafaza

Evidence Graph: Düğümler = deliller (belge, video, tanık beyanı…); kenarlar = ilişkiler (destekler/çelişir/şüpheli). Her düğüm:
	•	hash, timestamp, source, authenticity_score, relevance_score, probative_weight.
	•	CoC: her işlem append‑only günlükte; denetim izi değişmez.

Delil sınıfları:
	•	Birincil: Sözleşme, resmi kayıt, evlilik belgesi.
	•	İkincil: Tanık, uzman raporu.
	•	Dijital: Kamera, loglar, e‑posta; forensik doğrulama şart.

⸻

Dava Yaşam Döngüsü (Uçtan Uca Akış)
	1.	Kimlik & Yetki: KYC, e‑imza, vekalet doğrulama.
	2.	Delil Girişi: Hash, zaman damgası; sınıflandırma ve otantiklik skoru.
	3.	Beyan Şablonu: İddia/cevap, maddi vakıa listesi, dayanak norm listesi (kanun/ayet‑hadis/ içtihat).
	4.	Taraf‑LLM: Delil→argüman haritası; karşı beyana madde madde yanıt.
	5.	Hakim‑AI: Delili doğrudan puanlar; hukuk kontrol listesi; hüküm taslağı (gerekçeli).
	6.	Jüri‑Ensemble: Bağımsız oy + gerekçe; konsensus ve ayrışma matrisleri.
	7.	Karar Motoru: Konsensus ≥ %99 ve yeni bilgi yoksa → stabil hüküm.
	8.	İnsan Üst Denetçi: Şüphe bayrağı/temyiz varsa onay/odaklı yeniden inceleme.

⸻

Model Sayısı ve Görevleri

Minimum POC konfigürasyonu:
	•	Advocate‑LLM: 2 (aynı model/sürüm/limit)
	•	Judge‑AI: 1 (kural tabanlı + RAG + gerekçe üreteci)
	•	Jury‑Ensemble: 10 (farklı seed/mimari)
	•	Fairness‑Auditor: 2 (ayrı mimari/seed)
	•	Forensic‑AI: 3 (görsel, ses, metadata)
	•	Summarizer/Translator: 1‑2 (uzun belgelere yardımcı)

Toplam: 20± model örneği (mikroservis ölçekli). Üretim için yatay ölçeklenir.

⸻

Eğitim Stratejisi ve Bilgi Kaynakları
	1.	Temel Yetkinlik: Geniş dil yeteneği olan modeller (hazır LLM).
	2.	Kural/Zincir Eğitimi:
	•	Secular Mode: Ülke mevzuatı, yönetmelikler, içtihatlar.
	•	Sharia Mode: Kur’an ayetleri (usul/tikel hükümler), sahih hadis corpus’u, fıkıh ve içtihat metinleri.
	3.	RAG (Retrieval‑Augmented Generation): Güncel normları bağlama enjekte etme; sürüm kilidi ve kaynak gösterimi zorunlu.
	4.	Gerekçe Veri Seti: Satır‑satır delil referanslı gerekçeli karar örnekleri; zincirli akıl yürütme etiketi (iç eğitim verisi olarak, dışa açıklama kullanıcıya özet biçiminde).
	5.	Adversarial Eğitim: Prompt‑injection, sahte delil, çelişkili beyan senaryoları.
	6.	Adalet Ölçütleri: Bias test setleri; farklı kimlikler/koşullar için eşit sonuç tutarlılığı.

⸻

Karar Mekanizması ve Puanlama

Aşağıdaki skorlar birleşik bir hüküm fonksiyonuna girer:
	•	Authenticity (A): Forensik/metadata ile delilin gerçekliği.
	•	Relevance (R): İhtilaf konusu ile ilişki gücü.
	•	Probative Weight (P): Delilin ispat gücü.
	•	Norm Match (N): Uygulanacak kural/ayet/hadis/kanun ile uyum.
	•	Consistency (C): Deliller arası çelişki/uyum durumu.
	•	Mens Rea / Niyet (M): Kast, ihmal, kusur analizi.
	•	Harm / Zarar (H): Zararın büyüklüğü/toplumsal etkisi.
	•	Clemency (CL): Pişmanlık, tekrar riski, sosyal koşullar (aşağıya bakınız).

Örnek birleşik skor (basitleştirilmiş):

VerdictScore = f( A·R·P, N, C, M, H, ±CL )

Çıktı: Hüküm + Gerekçe Kartı (hangi delil hangi maddeye nasıl etki etti, referanslarla).

⸻

Merhamet (Clemency) Katsayısı ve Hafifletici/Ağırlaştırıcı Kriterler

Hafifletici (örnek): Pişmanlık beyanı, açlık/zaruret, ilk suç, psikolojik destek raporu, zararın telafisi.

Ağırlaştırıcı (örnek): Pişmanlık yok, tekrar riski yüksek, planlı/örgütlü suç, kamu güvenine ağır zarar, delil karartma.

Sharia Mode Notu: Tazir/ta’zir alanlarında CL geniş; hadd alanlarında norm daralır. Sistem, mod’a göre katsayı aralığını otomatik sınırlar ve gerekçede modu açıklar.

⸻

Yakınsama Kriteri ve Temyiz
	•	Stabil Hüküm: Konsensus ≥ %99, son 3 turda yeni delil yok, gerekçe tutarlılık skoru sabit.
	•	Temyiz Girdileri: Yeni delil / usul hatası / gerekçe çelişkisi. Temyiz‑AI farklı seed/mimari ile tekrar inceler.
	•	İnsan Üst Denetçi: Sadece şüphe bayrağı veya temyizde devreye girer; onaylar ya da odaklı yeniden inceleme başlatır.

⸻

Gizlilik, Güvenlik ve Etik Güvenceler
	•	Mahremiyet‑by‑Design: Uçtan uca şifreleme, en az ifşa prensibi.
	•	Körleme: Hakim‑AI taraf kimliğine kör (yalnızca Taraf‑1/Taraf‑2).
	•	Immutable Log: Hash‑zincirli append‑only günlük; dış denetime açık.
	•	Model Sürüm Kilidi: Dava boyunca aynı sürümler; güncellenirse fark raporu zorunlu.
	•	Adil Kullanım: Taraf‑LLM’lere eşit token/araç limitleri.
	•	Önyargı Denetimi: Fairness‑Auditor kırmızı bayrakları; karar durur, yeniden inceleme tetiklenir.

⸻

MVP Yol Haritası ve Başlangıç Alanları
	1.	Small Claims / Trafik (en kolay): Standart delil, net kurallar → uçtan uca pilot.
	2.	Name Correction (mikro): Marie→Maria gibi klerikal hatalar için hızlı düzeltme modülü.
	3.	Miras Modülü: Veriler→Kur’an’daki paylar / yerel miras hukuku → deterministik hesap.
	4.	Aile Hukuku (kısmi): Ön‑öneri modülleri (tam hükümden önce danışmanlık/uzlaşma).

Başlangıçta Secular Mode ile Small Claims; ardından Sharia Mode için ayrı bir demo hattı.

⸻

Depolama, Dağıtım ve Günlükleme
	•	Evidence Store: S3/MinIO (WORM politikası), hash doğrulama.
	•	Metadata DB: Postgres (graph uzantısı) + Redis cache.
	•	Immutable Log: Append‑only (e.g., immudb) + per‑record hash chain.
	•	Mikroservisler: Docker/K8s; her model servisi bağımsız ölçeklenir.
	•	Gözlemlenebilirlik: Prometheus/Grafana panoları (konsensus, p50/p95 süre, temyiz oranı…).

⸻

API Taslağı (REST/gRPC)

/cases
	•	POST /cases: yeni dava aç
	•	GET /cases/{id}: durum + metrikler + gerekçe kartı

/evidence
	•	POST /cases/{id}/evidence: delil yükle (dosya + JSON)
	•	GET /cases/{id}/evidence: delil listesi + skorlar

/submissions
	•	POST /cases/{id}/submissions/{party}: yazılı beyan

/decisions
	•	POST /cases/{id}/decide: hakem turu başlat
	•	GET /cases/{id}/decision: son taslak/hüküm

/appeals
	•	POST /cases/{id}/appeal: temyiz başvurusu

⸻

Şema Örnekleri (JSON)

Evidence (özet):

{
  "id": "E3",
  "case_id": "C123",
  "type": "document|video|audio|witness",
  "hash": "sha256:...",
  "timestamp": "2025-08-20T10:00:00Z",
  "source": {"issuer": "Court", "url": "..."},
  "authenticity_score": 0.98,
  "relevance_score": 0.91,
  "probative_weight": 0.87,
  "links": [{"to": "E1", "relation": "supports"}]
}

DecisionCard (özet):

{
  "case_id": "C123",
  "mode": "secular|sharia|hybrid",
  "verdict": "amend_name",
  "orders": ["Correct Respondent Name to 'Maria'", "No additional fees"],
  "rationale": [
    {"claim": "Name mismatch", "evidence": ["E1","E3"], "norm": "Clerical error rule / Qadi principle", "weight": 0.97}
  ],
  "consensus": 0.996,
  "fairness_flags": []
}


⸻

Örnek Senaryo: İsim Düzeltme (Marie→Maria)
	•	E1: Petition (FormField: RespondentName=“Maria”)
	•	E2: ClerkEntry (System: “Marie”)
	•	E3: MarriageCert (Name=“Maria”)

Hakim‑AI: Klerikal hata → Amended Caption; ücret yok önerisi.
Jüri: %100 konsensus.
Karar: Order: Correct Respondent Name to "Maria"; Notify parties.

⸻

Metrikler ve Kalite Güvencesi
	•	Konsensus oranı (jüri), gerekçe‑tutarlılık skoru, temyiz oranı, temyizde bozma oranı.
	•	Karar süresi (p50/p95), delil forensiği isabeti, bias uyarı sayısı.
	•	Kullanıcı memnuniyeti (temas noktaları: yükleme, beyan, karar açıklığı).

⸻

Tehdit Modeli ve Red‑Team Testleri
	•	Prompt‑Injection & Model Hijack: Kapsüllü prompt, rol ayrımı, çıktı filtreleme.
	•	Sahte Delil: Deepfake/metadata tutarsızlığı; ELA/ASR çapraz doğrulama.
	•	Log Tahrifi: Append‑only + hash‑chain + dış audit snapshot.
	•	Bias İstismarı: Fairness‑Auditor uyarılarında otomatik durdurma/yeniden inceleme.

⸻

Yönetişim, Lisans ve Toplumsal Kabul
	•	Lisans: AGPL‑3.0 (kamusal faydayı korur) veya Apache‑2.0 (benimsenme kolay).
	•	Model Şeffaflığı: Sürüm, veri kaynağı, değişiklik günlüğü yayınlanır.
	•	Toplumsal Kabul: İnsan üst denetçi katmanı; açık gerekçe zorunluluğu.
	•	Şeriat/Laik Modlar: Ülke/kurum tercihine göre yapılandırılabilir; mod gerekçede belirtilir.

⸻

Sık Sorulan Sorular (Soru‑Cevap)

Neden insan hâkim değil de AI?
İnsan hatası, yorgunluk ve önyargı etkisini azaltmak; delil‑merkezli tutarlılığı artırmak için. İnsan üst denetçi katmanı korunur.

Merhamet nasıl ekleniyor?
Hafifletici/ağırlaştırıcı kriterler CL katsayısıyla şeffaf şekilde modele girer; hangi unsurun cezayı nasıl etkilediği gerekçede görünür.

Şeriat modunda nasıl çalışır?
Kesin hükümler ayet/hadis ile bağlanır; ta’zir alanlarında merhamet katsayısı işler; gerekçeler kaynaklarıyla gösterilir.

Veri gizliliği?
Uçtan uca şifreleme, en az ifşa, körleme ve immutable log ile.

Hatalı karar olursa?
Temyiz‑AI farklı mimari/seed ile yeniden inceler; insan üst denetçi nihai onayı verir.

⸻

Repo Yerleşimi Önerisi

justice-ai/
├─ README.md
├─ LICENSE
├─ docs/
│  ├─ vision.md
│  ├─ architecture.md
│  ├─ governance.md
│  └─ threat_model.md
├─ packages/
│  ├─ evidence-graph/
│  ├─ advocate-llm/
│  ├─ judge-ai/
│  ├─ jury-ensemble/
│  ├─ fairness-auditor/
│  └─ forensic-ai/
├─ services/
│  ├─ api-gateway/
│  ├─ identity/
│  └─ chain-of-custody/
├─ examples/
│  ├─ small-claims/
│  └─ name-correction/
└─ tests/
   ├─ redteam/
   └─ metrics/


⸻

Roadmap

v0.1 (Bu repo): README + Name‑Correction taslağı + şema örnekleri.
v0.2: Evidence‑Graph prototipi, CoC append‑only log, basic REST.
v0.3: Judge‑AI kural tabanı + RAG; Jury‑Ensemble konsensus metriği.
v0.4: Small‑Claims uçtan uca POC (Secular Mode).
v0.5: Sharia Mode demo hattı (miras + basit tazir örnekleri).
v1.0: Üretim öncesi denetim: bias testleri, güvenlik sertifikasyonu, açık audit.
