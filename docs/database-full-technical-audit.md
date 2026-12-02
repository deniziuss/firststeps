# FirstSteps: Veritabanı Tam Teknik Denetim Raporu

| | |
|---|---|
| **Tarih** | 2026-11-12 |
| **Kapsam** | `FirstSteps_Dev` (yerel SQL Server Express) + repository (`feat/operational-readiness-hardening`, commit `a548c27`) |
| **Yöntem** | Salt okunur katalog sorguları (`sys.*` görünümleri, `SELECT COUNT(*)`), SQL dosyalarının ve TypeScript veritabanı katmanının okunması, mevcut test kanıtları |
| **Bu denetimde değiştirilen** | Yalnızca bu dosya. Hiçbir migration, tablo, veri veya kod değiştirilmedi |
| **Okul sunucusu** | `[26_Nevzat_School]`, `[FirstSteps_School]` ve `[26_Nevzat_Enes_SP_FirstSteps]` hiç sorgulanmadı |

Rapordaki her iddia üç türden birine dayanır:
- **[DB]**: `FirstSteps_Dev` üzerinde bu denetimde çalıştırılan salt okunur sorgu;
- **[REPO]**: repository'deki dosya;
- **[TEST]**: daha önce çalıştırılmış ve sonucu kaydedilmiş test.

Doğrulanamayan konular açıkça "doğrulanamadı" diye işaretlendi. Raporda parola, parola hash'i, token, connection string veya gizli anahtar yoktur; kişisel veriler yalnızca sayı olarak verildi.

---

## 0. Yönetici özeti

- **Gerçek veritabanı [DB]:**
  - 13 tablo;
  - 13 PRIMARY KEY, 14 FOREIGN KEY, 6 UNIQUE constraint, 22 CHECK constraint, 23 DEFAULT constraint;
  - 28 index: 13 clustered PK, 6 UNIQUE kaynaklı nonclustered, 9 elle oluşturulmuş nonclustered;
  - 4 trigger: 3 AFTER, 1 INSTEAD OF;
  - 10 stored procedure, bunlardan 1'i cursor kullanıyor;
  - 0 view, 0 function.
- **Ders projesinin özü:** `0001_initial_schema.sql` ile kurulan 8 ana tablo, 10 FK, 4 index, 3 trigger ve 5 procedure.
- **Sonradan eklenenler:** çeviri tabloları (0002), prerequisite kuralı (0003), `SessionVersion` (0004) ve güvenlik altyapısı (0006: rate limit, token, audit, `EmailVerifiedAt`).
- **Repository ile gerçek DB arasındaki tek fark:** `database/proposals/0005_foreign_key_indexes.sql` repository'de var ama **uygulanmadı**. `IX_HelpRequests_JourneyTask` DB'de yok. Migration numaralandırmasındaki boşluk (`0004` → `0006`) bundan kaynaklanıyor.
- **Migration takip tablosu yok.** Hangi migration'ın uygulandığı nesnelerin varlığından ve oluşturma tarihlerinden çıkarılıyor (bkz. §5).
- **En önemli bulgular:**
  - **Orta:** Bir Mentor'un rolü sonradan değiştirildiğinde ona atanmış talepler eski atamada kalıyor. Trigger yalnızca `Help_Requests` yazımında çalışıyor.
  - **Orta:** SQL Server 2022 **RTM** sürümü (16.0.1000.6) kullanılıyor; hiç Cumulative Update (CU) kurulmamış.
  - **Düşük:** Bağımlılık döngüsü kontrolü atomik değil.
  - **Düşük:** `Turkish_CI_AS` collation'ında `I ≠ i`. E-posta tekilliği, uygulamanın e-postayı küçük harfe çevirmesine dayanıyor.
  - **Düşük:** Admin talep listesinde sayfalama yok.

---

## 1. Gerçek veritabanı durumu

### 1.1 Sunucu ve veritabanı [DB]

| Özellik | Değer | Not |
|---|---|---|
| Ürün sürümü | `16.0.1000.6`, `RTM` | SQL Server 2022, Cumulative Update kurulmamış (§6.14) |
| Edition | Express Edition (64-bit) | Sınırları için §7.9 |
| Veritabanı | `FirstSteps_Dev` | |
| Compatibility level | 160 | SQL Server 2022 düzeyi |
| Recovery model | `SIMPLE` | Log yedeği ve point-in-time restore yok; kurtarma noktası son tam yedek |
| Collation | `Turkish_CI_AS` | Büyük/küçük harfe duyarsız ama Türkçe kurallarla: `I = ı`, `İ = i` (§6.13) |
| `AUTO_CLOSE` | 0 (kapalı) | `database/local/00_create_database.sql` bilinçli olarak kapatıyor |
| `READ_COMMITTED_SNAPSHOT` | 0 | Varsayılan locking read committed |
| Snapshot isolation | OFF | |
| Page verify | `CHECKSUM` | |
| Data dosyası | 72 MB, büyüme 64 MB, sınırsız | |
| Log dosyası | 8 MB, büyüme 64 MB, en fazla 2 TB | |
| Instance ayarları | `min server memory` 512 MB, `max server memory` varsayılan, MAXDOP 0, cost threshold 5 | 512 MB, `database/local/05_server_settings.sql` ile bilinçli olarak ayarlandı |

### 1.2 Tanımlı, uygulanmış, planlanmış

| Kaynak dosya | Repository'de tanımlı | `FirstSteps_Dev`'de | Kanıt |
|---|---|---|---|
| `database/migrations/0001_initial_schema.sql` | Evet | **Uygulanmış** | 8 tablo 2026-11-08 16:20'de oluşturulmuş; modüller 21:21'de yeniden yazılmış (yeniden çalıştırma) |
| `database/migrations/0002_content_translations.sql` | Evet | **Uygulanmış** | 2 çeviri tablosu 2026-11-08 17:30'da oluşturulmuş |
| `database/migrations/0003_prerequisite_applicability.sql` | Evet | **Uygulanmış** | `trg_JourneyTasks_ValidatePrerequisites` 2026-11-09 21:57'de değiştirilmiş; gövdesinde "MIGRATION 0003" başlığı var |
| `database/migrations/0004_session_version.sql` | Evet | **Uygulanmış** | `Users.SessionVersion`, `DF_Users_SessionVersion` ve `CK_Users_SessionVersion` mevcut |
| `database/proposals/0005_foreign_key_indexes.sql` | Evet (öneri) | **Uygulanmamış** | `IX_HelpRequests_JourneyTask` yok |
| `database/migrations/0006_security_infrastructure.sql` | Evet | **Uygulanmış** | 3 tablo 2026-11-10 01:39:16'da oluşturulmuş; modüller 01:39:44'te yeniden yazılmış (bilinçli ikinci çalıştırma); 4 hesapta `EmailVerifiedAt = CreatedAt` |
| `database/rollbacks/0003/0004/0006_rollback.sql` | Evet | Çalıştırılmamış | Geri dönüş betikleri |
| `database/firststeps_school_schema.sql` | Evet | Uygulanacak bir betik değil | Okul veritabanının SSMS dışa aktarımı (Türkçe SSMS başlıkları, 8.11.2026). Referans dosyası |
| `database/local/*.sql` | Evet | Kurulumda kullanılmış | Veritabanı ve login oluşturma, seed, doğrulama, instance ayarı |

**Repository ile DB arasındaki farklar:**
1. **Proposal 0005 uygulanmamış.** Bu bilinçli bir durum; onay bekliyor.
2. **Dosya ile DB'deki modül metni farkı.** 0006 dosyası 2026-11-10'da `proposals/` klasöründen `migrations/` klasörüne taşınırken yalnızca baş yorum güncellendi. DB'deki modüller dosyanın taşınmadan önceki çalıştırmasından geliyor; SQL gövdeleri aynı. Yorum farkı işlevi etkilemiyor.

Bunlar dışında repository'de tanımlı olup DB'de olmayan veya DB'de olup repository'de olmayan tablo, kolon, constraint, index, trigger ya da procedure bulunmadı. 2026-11-10'da alınan şema parmak izi (SHA-256; tablolar, kolonlar ve tipleri, modüller, index'ler) `FirstSteps_Dev` ile CI ve E2E'nin kullandığı `FirstSteps_Test` arasında birebir aynı çıktı [TEST].

### 1.3 Veritabanı kullanıcıları ve yetkiler [DB]

| Principal | Tür | Yetki |
|---|---|---|
| `firststeps_app` | SQL user (login'e bağlı) | `db_datareader`, `db_datawriter`, `GRANT EXECUTE ON SCHEMA::dbo`, `CONNECT` |

Uygulama bu login ile bağlanıyor:
- **DDL yetkisi yok.** `ALTER`, `DROP`, `TRUNCATE` ve `DISABLE TRIGGER` reddediliyor. Bu, `scripts/verify-0006-security.mjs` ile uygulama login'iyle test edildi (1088 ve 3701 hataları) [TEST].
- **Kurulum ve migration'lar** Windows authentication ile yapılıyor (sysadmin).

---

## 2. Tablolar

**Ortak notlar:**
- **Tip uzunlukları:** `NVARCHAR(n)` uzunluğu karakter sayısıdır. Katalogdaki `max_length` byte cinsindendir, n×2 olarak görünür.
- **Zaman damgaları:** Hepsi UTC (`SYSUTCDATETIME()`). Biri hariç hepsi `DATETIME2(0)` (saniye hassasiyeti). Tek istisna `Admin_Audit_Events.CreatedAt`: `DATETIME2(3)`.
- **Kayıt sayıları:** 2026-11-12 tarihinde `sys.partitions` ve `COUNT(*)` ile okundu [DB].

### 2.1 Başlangıçtaki sekiz ana tablo (0001; ders projesi)

#### 2.1.1 `dbo.Users`: 4 kayıt

Amaç: Student, Mentor ve Admin hesapları; giriş bilgileri ve hesap durumu.

| Kolon | Tip | NULL | Default | Kısıt / not |
|---|---|---|---|---|
| `UserID` | `INT IDENTITY(1,1)` | NOT NULL | | `PK_Users` (clustered) |
| `FirstName` | `NVARCHAR(100)` | NOT NULL | | |
| `LastName` | `NVARCHAR(100)` | NOT NULL | | |
| `Email` | `NVARCHAR(255)` | NOT NULL | | `UQ_Users_Email` |
| `PasswordHash` | `NVARCHAR(255)` | NOT NULL | | Argon2id PHC dizesi; 4/4 kayıt `$argon2id$` formatında |
| `UserRole` | `NVARCHAR(20)` | NOT NULL | `N'Student'` (`DF_Users_Role`) | `CK_Users_Role`: `Student`, `Mentor`, `Admin` |
| `IsActive` | `BIT` | NOT NULL | `1` | |
| `CreatedAt` | `DATETIME2(0)` | NOT NULL | `SYSUTCDATETIME()` | |
| `SessionVersion` | `INT` | NOT NULL | `0` | **0004**; `CK_Users_SessionVersion >= 0` |
| `EmailVerifiedAt` | `DATETIME2(0)` | NULL | | **0006**; NULL = doğrulanmamış |

- **İlişkiler:**
  - `Journeys.UserID`, `Help_Requests.MentorUserID`, `Account_Tokens.UserID` ve `Admin_Audit_Events.AdminUserID` bu tabloya bağlanır.
- **Kullanım:**
  - `src/server/repositories/users.ts`: kayıt (`usp_User_Insert`), giriş araması, oturum okuma, profil, şifre, rol/durum, mentör listesi, sayfalı kullanıcı listesi.
  - `src/server/dal.ts`: her istekte oturum doğrulaması.
- **Veri profili:** 1 Admin, 1 Mentor, 2 Student; hepsi aktif, hepsi doğrulanmış. `SessionVersion` değerleri 0 ile 9 arasında.

#### 2.1.2 `dbo.Universities`: 1 kayıt

Amaç: Şehir, ülke ve üniversite ana kaydı. MVP'de yalnızca Liepāja var.

| Kolon | Tip | NULL | Default | Kısıt |
|---|---|---|---|---|
| `UniversityID` | `INT IDENTITY` | NOT NULL | | `PK_Universities` |
| `UniversityName` | `NVARCHAR(200)` | NOT NULL | | `UQ_Universities_NameCity (UniversityName, City)` |
| `City` | `NVARCHAR(100)` | NOT NULL | | |
| `Country` | `NVARCHAR(100)` | NOT NULL | | |
| `CountryCode` | `CHAR(2)` | NOT NULL | | CHECK yok (format yalnızca uygulamada Zod ile denetleniyor) |
| `Website` | `NVARCHAR(500)` | NULL | | |

- **İlişkiler:** `Journeys.UniversityID` ve `Task_Templates.UniversityID` bu tabloya bağlanır.
- **Kullanım:** `journeys.ts` (`listUniversities`), admin üniversite yönetimi (`repositories/admin.ts`, `actions/admin.ts` → `saveUniversity`).

#### 2.1.3 `dbo.Journeys`: 2 kayıt

Amaç: Bir öğrencinin bir üniversiteye varış yolculuğu. Bir öğrencinin birden fazla yolculuğu olabilir.

| Kolon | Tip | NULL | Default | Kısıt |
|---|---|---|---|---|
| `JourneyID` | `INT IDENTITY` | NOT NULL | | `PK_Journeys` |
| `UserID` | `INT` | NOT NULL | | `FK_Journeys_User` → `Users` |
| `UniversityID` | `INT` | NOT NULL | | `FK_Journeys_University` → `Universities` |
| `ArrivalDate` | `DATE` | NOT NULL | | |
| `ProgramType` | `NVARCHAR(20)` | NOT NULL | | `CK_Journeys_Program`: `Erasmus`, `FullTime`, `Other` |
| `HomeCountryCode` | `CHAR(2)` | NULL | | İsteğe bağlı; anonimleştirmede NULL yapılıyor |
| `AccommodationStatus` | `NVARCHAR(20)` | NOT NULL | `N'NotArranged'` | `CK_Journeys_Accommodation`: `NotArranged`, `Confirmed` |
| `JourneyStatus` | `NVARCHAR(20)` | NOT NULL | `N'Planning'` | `CK_Journeys_Status`: `Planning`, `Active`, `Completed`, `Cancelled` |
| `CreatedAt` | `DATETIME2(0)` | NOT NULL | `SYSUTCDATETIME()` | |

- **UNIQUE:** `UQ_Journeys_UserUniArrival (UserID, UniversityID, ArrivalDate)`. Aynı öğrenci aynı üniversiteye aynı tarihle ikinci bir yolculuk açamaz.
- **Kullanım:** `repositories/journeys.ts` (oluşturma `usp_Journey_CreateWithTasks` ile, listeleme, sahiplik kontrollü okuma, durum güncelleme, yeniden planlama).
- **Veri:** 2 kayıt; ikisi de `Planning / Erasmus / NotArranged`, 1'inde `HomeCountryCode` dolu.

#### 2.1.4 `dbo.Task_Templates`: 18 kayıt

Amaç: Görev şablonları. `UniversityID IS NULL` ise global şablon, değilse üniversiteye özel. Program ve konaklama filtreleri bu tabloda.

| Kolon | Tip | NULL | Default | Kısıt |
|---|---|---|---|---|
| `TaskID` | `INT IDENTITY` | NOT NULL | | `PK_TaskTemplates` |
| `UniversityID` | `INT` | NULL | | `FK_TaskTemplates_University`; NULL = global |
| `TaskTitle` | `NVARCHAR(200)` | NOT NULL | | İngilizce kaynak metin |
| `Description` | `NVARCHAR(1000)` | NULL | | |
| `Category` | `NVARCHAR(60)` | NOT NULL | | CHECK yok (serbest metin) |
| `JourneyStage` | `NVARCHAR(20)` | NOT NULL | | `CK_TaskTemplates_Stage`: `BeforeArrival`, `FirstDays`, `FirstWeek`, `SettlingIn` |
| `ApplicableProgram` | `NVARCHAR(20)` | NOT NULL | `N'All'` | `CK_TaskTemplates_Program`: `All`, `Erasmus`, `FullTime`, `Other` |
| `AccommodationCondition` | `NVARCHAR(20)` | NOT NULL | `N'Any'` | `CK_TaskTemplates_Accommodation`: `Any`, `NotArranged`, `Confirmed` |
| `Priority` | `TINYINT` | NOT NULL | `3` | `CK_TaskTemplates_Priority`: 1–5 |
| `IsActive` | `BIT` | NOT NULL | `1` | Şablonlar silinmiyor, pasifleştiriliyor |

- **Veri dağılımı:** 5 global (4 `All/Any`, 1 `FullTime/Any`); 13 üniversiteye özel (8 `All/Any`, 1 `All/Confirmed`, 1 `All/NotArranged`, 3 `Erasmus/Any`). Hepsi aktif.
- **İlişkiler:** `Journey_Tasks.TaskID`, `Task_Dependencies` (iki FK), `Information_Sources.TaskID` ve `Task_Template_Translations.TaskID` bu tabloya bağlanır.
- **Kullanım:** yolculuk motoru (`usp_Journey_CreateWithTasks`, `src/domain/journeyEngine.ts`, `src/domain/reconcile.ts`), admin şablon CRUD (`actions/admin.ts` → `saveTemplate`, `saveTemplateTranslation`).

#### 2.1.5 `dbo.Journey_Tasks`: 32 kayıt

Amaç: Bir yolculuktaki kişisel görev satırı ve durumu. `Journeys` ile `Task_Templates` arasındaki many-to-many ilişkinin kendi nitelikleri olan ara tablosu.

| Kolon | Tip | NULL | Default | Kısıt |
|---|---|---|---|---|
| `JourneyTaskID` | `INT IDENTITY` | NOT NULL | | `PK_JourneyTasks` |
| `JourneyID` | `INT` | NOT NULL | | `FK_JourneyTasks_Journey` |
| `TaskID` | `INT` | NOT NULL | | `FK_JourneyTasks_Template` |
| `TaskStatus` | `NVARCHAR(20)` | NOT NULL | `N'Pending'` | `CK_JourneyTasks_Status`: `Pending`, `InProgress`, `Blocked`, `Completed`, `NotApplicable` |
| `DueDate` | `DATE` | NULL | | Bkz. "Kullanılmayan alanlar" |
| `CompletedAt` | `DATETIME2(0)` | NULL | | `CK_JourneyTasks_CompletionTime`: `TaskStatus = 'Completed' OR CompletedAt IS NULL`; trigger dolduruyor |
| `CreatedAt` | `DATETIME2(0)` | NOT NULL | `SYSUTCDATETIME()` | |

- **UNIQUE:** `UQ_JourneyTasks_JourneyTask (JourneyID, TaskID)`. Aynı yolculuğa aynı şablon iki kez eklenemez (ödevdeki "UNIQUE(JourneyID, TaskID)" şartı).
- **Trigger:** `trg_JourneyTasks_ValidatePrerequisites`, `trg_JourneyTasks_CompletionTimestamp` (§4.2).
- **Veri:** 28 `Pending`, 1 `InProgress`, 3 `Completed` (3'ünde de `CompletedAt` dolu). Tutarsızlık 0 [DB].

#### 2.1.6 `dbo.Task_Dependencies`: 6 kayıt

Amaç: Şablonlar arası ön koşul grafiği. `TaskID`'nin tamamlanması için önce `RequiredTaskID` tamamlanmalı.

| Kolon | Tip | NULL | Kısıt |
|---|---|---|---|
| `TaskID` | `INT` | NOT NULL | `FK_TaskDependencies_Task` → `Task_Templates` |
| `RequiredTaskID` | `INT` | NOT NULL | `FK_TaskDependencies_RequiredTask` → `Task_Templates` |

- **PK:** `PK_TaskDependencies (TaskID, RequiredTaskID)`, clustered ve bileşik.
- **CHECK:** `CK_TaskDependencies_NoSelf (TaskID <> RequiredTaskID)`.
- **Mevcut kenarlar:** `9→8`, `11→7`, `13→8`, `14→9`, `16→1`, `16→14`. Döngü yok; en uzun zincir `16 → 14 → 9 → 8`.
- **Döngü denetimi** veritabanında değil, uygulamada yapılıyor (§6.12).

#### 2.1.7 `dbo.Information_Sources`: 9 kayıt

Amaç: Görevlere bağlı resmi kaynak bağlantıları ve doğrulama durumu.

| Kolon | Tip | NULL | Default | Kısıt |
|---|---|---|---|---|
| `SourceID` | `INT IDENTITY` | NOT NULL | | `PK_InformationSources` |
| `TaskID` | `INT` | NOT NULL | | `FK_InformationSources_Task` |
| `SourceTitle` | `NVARCHAR(200)` | NOT NULL | | |
| `SourceURL` | `NVARCHAR(1000)` | NULL | | Yalnızca http(s); `src/lib/safe-url.ts` ile uygulamada denetleniyor, DB'de CHECK yok |
| `SourceStatus` | `NVARCHAR(20)` | NOT NULL | `N'PendingReview'` | `CK_InformationSources_Status`: `PendingReview`, `Verified`, `Outdated` |
| `LastVerifiedAt` | `DATETIME2(0)` | NULL | | |
| `CreatedAt` | `DATETIME2(0)` | NOT NULL | `SYSUTCDATETIME()` | |

- **Veri:** 9 kaynağın 9'u da `PendingReview`; hiçbiri doğrulanmamış (`LastVerifiedAt` hepsinde NULL). İçerik henüz gözden geçirilmemiş.

#### 2.1.8 `dbo.Help_Requests`: 3 kayıt

Amaç: "Takıldım" yardım talebi. Asenkron bir ticket; canlı sohbet değil.

| Kolon | Tip | NULL | Default | Kısıt |
|---|---|---|---|---|
| `RequestID` | `INT IDENTITY` | NOT NULL | | `PK_HelpRequests` |
| `JourneyTaskID` | `INT` | NOT NULL | | `FK_HelpRequests_JourneyTask` |
| `MentorUserID` | `INT` | NULL | | `FK_HelpRequests_Mentor` → `Users` |
| `Subject` | `NVARCHAR(200)` | NOT NULL | | |
| `ProblemDescription` | `NVARCHAR(2000)` | NOT NULL | | |
| `ResolutionText` | `NVARCHAR(2000)` | NULL | | |
| `RequestStatus` | `NVARCHAR(20)` | NOT NULL | `N'Open'` | `CK_HelpRequests_Status`: `Open`, `Assigned`, `Resolved`, `Closed` |
| `CreatedAt` | `DATETIME2(0)` | NOT NULL | `SYSUTCDATETIME()` | |
| `ResolvedAt` | `DATETIME2(0)` | NULL | | |

- **CHECK:** `CK_HelpRequests_Assigned (RequestStatus <> 'Assigned' OR MentorUserID IS NOT NULL)`.
- **Trigger:** `trg_HelpRequests_ValidateMentor` (§4.2).
- **Öğrenciye bağlantı dolaylı:** Talebi açan öğrenci için ayrı bir kolon yok. Bağlantı `Help_Requests → Journey_Tasks → Journeys → Users` zinciriyle kuruluyor (§3.5).
- **Veri:** 3 talebin üçü de `Closed`; üçünde de mentör ve yanıt var.
  - 2 talep (ID 4 ve 167) Admin hesabına (UserID 12) atanmış. Trigger Admin atamasına izin veriyor (`UserRole NOT IN (N'Mentor', N'Admin')` reddediliyor). Bu bir tasarım kararı, bozuk veri değil. Ancak kolonun adı (`MentorUserID`) anlamı tam karşılamıyor (§10.3).

### 2.2 Sonradan eklenen tablolar

#### 2.2.1 `dbo.Task_Template_Translations` (0002): 18 kayıt

Amaç: Şablon başlık ve açıklamalarının Türkçe çevirisi. Çeviri yoksa İngilizce kaynak metin gösteriliyor.

| Kolon | Tip | NULL | Default | Kısıt |
|---|---|---|---|---|
| `TaskID` | `INT` | NOT NULL | | PK parçası; `FK_TaskTemplateTranslations_Task` (**NO ACTION**) |
| `LanguageCode` | `CHAR(2)` | NOT NULL | | PK parçası; `CK_TaskTemplateTranslations_Language`: yalnız `'tr'` |
| `TaskTitle` | `NVARCHAR(200)` | NOT NULL | | |
| `Description` | `NVARCHAR(1000)` | NULL | | |
| `UpdatedAt` | `DATETIME2(0)` | NOT NULL | `SYSUTCDATETIME()` | Admin `MERGE` ile güncelliyor (`repositories/admin.ts:57`) |

- **PK:** `PK_TaskTemplateTranslations (TaskID, LanguageCode)`. 18 şablonun 18'inin de Türkçesi var.
- **Kullanım:** `src/server/repositories/localized.ts` (`COALESCE` ile geri düşme), görev ve şablon sorguları.

#### 2.2.2 `dbo.Information_Source_Translations` (0002): 9 kayıt

| Kolon | Tip | NULL | Default | Kısıt |
|---|---|---|---|---|
| `SourceID` | `INT` | NOT NULL | | PK parçası; `FK_SourceTranslations_Source` (**ON DELETE CASCADE**) |
| `LanguageCode` | `CHAR(2)` | NOT NULL | | PK parçası; CHECK yalnız `'tr'` |
| `SourceTitle` | `NVARCHAR(200)` | NOT NULL | | |
| `UpdatedAt` | `DATETIME2(0)` | NOT NULL | `SYSUTCDATETIME()` | Uygulamada okunmuyor |

- **Silme davranışı:** Kaynaklar admin tarafından silinebildiği için çevirileri de cascade ile siliniyor. Şablonlar silinmediği için şablon çevirileri NO ACTION.

#### 2.2.3 `dbo.Rate_Limit_Buckets` (0006): 4 kayıt

Amaç: Kalıcı ve atomik deneme sınırı sayaçları. Sunucu yeniden başlasa da korunuyor ve tüm uygulama örnekleri paylaşıyor.

| Kolon | Tip | NULL | Kısıt |
|---|---|---|---|
| `BucketKey` | `CHAR(64)` | NOT NULL | `PK_RateLimitBuckets`. `HMAC-SHA256(SESSION_SECRET, "rl:scope\|subject")` değerinin hex karşılığı (`src/server/rateLimit.ts:23`). E-posta veya IP açık metin olarak saklanmıyor |
| `Scope` | `VARCHAR(30)` | NOT NULL | Örnek: `signin_pair`, `reset_email` |
| `Hits` | `INT` | NOT NULL | `CK_RateLimitBuckets_Hits >= 0` |
| `WindowEndsAt` | `DATETIME2(0)` | NOT NULL | `IX_RateLimitBuckets_WindowEnds` (temizlik için) |

- **FK yok** ve bu bilinçli: anahtar bir HMAC, kullanıcıya bağlanamıyor.
- **Veri:** `reset_email`, `reset_submit`, `signin_account` ve `signin_pair` için birer kayıt.

#### 2.2.4 `dbo.Account_Tokens` (0006): 1 kayıt

Amaç: Tek kullanımlık e-posta doğrulama ve şifre sıfırlama token'ları.

| Kolon | Tip | NULL | Default | Kısıt |
|---|---|---|---|---|
| `TokenID` | `INT IDENTITY` | NOT NULL | | `PK_AccountTokens` |
| `UserID` | `INT` | NOT NULL | | `FK_AccountTokens_User` → `Users`, **ON DELETE CASCADE** |
| `Purpose` | `VARCHAR(20)` | NOT NULL | | `CK_AccountTokens_Purpose`: `VerifyEmail`, `ResetPassword` |
| `TokenHash` | `BINARY(32)` | NOT NULL | | `UQ_AccountTokens_Hash`; yalnızca SHA-256 hash saklanıyor |
| `CreatedAt` | `DATETIME2(0)` | NOT NULL | `SYSUTCDATETIME()` | |
| `ExpiresAt` | `DATETIME2(0)` | NOT NULL | | `CK_AccountTokens_Expiry (ExpiresAt > CreatedAt)` |
| `UsedAt` | `DATETIME2(0)` | NULL | | `CK_AccountTokens_Used (UsedAt IS NULL OR UsedAt >= CreatedAt)` |

- **Index:** `IX_AccountTokens_UserPurpose (UserID, Purpose) INCLUDE (UsedAt, ExpiresAt)`.
- **Veri:** 1 `ResetPassword` token'ı; kullanılmış.

#### 2.2.5 `dbo.Admin_Audit_Events` (0006): 3 kayıt

Amaç: Yönetici değişikliklerinin yalnızca eklenebilir (append-only) geçmişi.

| Kolon | Tip | NULL | Default | Kısıt |
|---|---|---|---|---|
| `EventID` | `BIGINT IDENTITY` | NOT NULL | | `PK_AdminAuditEvents` |
| `EventUid` | `UNIQUEIDENTIFIER` | NOT NULL | `NEWID()` | `UQ_AdminAuditEvents_Uid` |
| `AdminUserID` | `INT` | NOT NULL | | `FK_AdminAuditEvents_Admin` → `Users`, **NO ACTION** |
| `Action` | `VARCHAR(40)` | NOT NULL | | Değerler uygulamada sınırlı (`src/server/audit.ts` → `AUDIT_ACTIONS`); DB'de CHECK yok |
| `EntityType` | `VARCHAR(30)` | NOT NULL | | Uygulamada `AUDIT_ENTITIES`; DB'de CHECK yok |
| `EntityID` | `INT` | NULL | | |
| `Outcome` | `VARCHAR(10)` | NOT NULL | `'Success'` | `CK_AdminAuditEvents_Outcome = 'Success'` |
| `Details` | `NVARCHAR(1000)` | NULL | | JSON; gizli alanlar uygulamada süzülüyor |
| `CreatedAt` | `DATETIME2(3)` | NOT NULL | `SYSUTCDATETIME()` | |

- **NO ACTION FK'nin etkisi:** Audit geçmişi olan bir admin hesabı silinemez.
- **Index'ler:** `IX_AdminAuditEvents_Created (CreatedAt DESC)`, `IX_AdminAuditEvents_Entity (EntityType, EntityID)`, `IX_AdminAuditEvents_Action (Action, CreatedAt DESC)`.
- **Trigger:** `trg_AdminAuditEvents_AppendOnly` (INSTEAD OF UPDATE, DELETE).
- **Veri:** 3 adet `mentor_assign / HelpRequest` olayı; ilki 2026-11-11.

### 2.3 Kullanılmayan veya şüpheli alanlar (doğrulandı)

| Alan | Bulgu | Kanıt |
|---|---|---|
| `Journey_Tasks.DueDate` | Hiçbir yazma yolu yok. Yalnızca okunuyor (`tasks.ts:39`) ve dışa aktarılıyor (`privacy.ts:32`) | [DB] 32/32 satırda NULL; [REPO] `src/` içinde atama yok |
| `Admin_Audit_Events.Outcome` | Sabit değer: CHECK yalnız `'Success'` kabul ediyor, kod hiç okumuyor | [REPO] 0 referans |
| `Information_Source_Translations.UpdatedAt` | Hiçbir yerde okunmuyor | [REPO] |
| `Journey_Tasks.TaskStatus = 'Blocked'` | Öğrencinin elle seçebildiği bir durum (`STUDENT_TASK_STATUSES`). Ön koşul kilidi bu alanda saklanmıyor; her istekte hesaplanıyor | [DB] 0 satır |
| `Universities.CountryCode`, `Task_Templates.Category` | Kullanılıyor ama DB'de format veya liste CHECK'i yok | [DB] |

---

## 3. İlişkisel mimari

### 3.1 Bütün FOREIGN KEY'ler [DB]

| # | FK | Çocuk.kolon | Ebeveyn.kolon | ON DELETE | Durum |
|---|---|---|---|---|---|
| 1 | `FK_Journeys_User` | `Journeys.UserID` | `Users.UserID` | NO ACTION | trusted |
| 2 | `FK_Journeys_University` | `Journeys.UniversityID` | `Universities.UniversityID` | NO ACTION | trusted |
| 3 | `FK_TaskTemplates_University` | `Task_Templates.UniversityID` (NULL olabilir) | `Universities.UniversityID` | NO ACTION | trusted |
| 4 | `FK_JourneyTasks_Journey` | `Journey_Tasks.JourneyID` | `Journeys.JourneyID` | NO ACTION | trusted |
| 5 | `FK_JourneyTasks_Template` | `Journey_Tasks.TaskID` | `Task_Templates.TaskID` | NO ACTION | trusted |
| 6 | `FK_TaskDependencies_Task` | `Task_Dependencies.TaskID` | `Task_Templates.TaskID` | NO ACTION | trusted |
| 7 | `FK_TaskDependencies_RequiredTask` | `Task_Dependencies.RequiredTaskID` | `Task_Templates.TaskID` | NO ACTION | trusted |
| 8 | `FK_InformationSources_Task` | `Information_Sources.TaskID` | `Task_Templates.TaskID` | NO ACTION | trusted |
| 9 | `FK_HelpRequests_JourneyTask` | `Help_Requests.JourneyTaskID` | `Journey_Tasks.JourneyTaskID` | NO ACTION | trusted |
| 10 | `FK_HelpRequests_Mentor` | `Help_Requests.MentorUserID` (NULL olabilir) | `Users.UserID` | NO ACTION | trusted |
| 11 | `FK_TaskTemplateTranslations_Task` | `Task_Template_Translations.TaskID` | `Task_Templates.TaskID` | NO ACTION | trusted |
| 12 | `FK_SourceTranslations_Source` | `Information_Source_Translations.SourceID` | `Information_Sources.SourceID` | **CASCADE** | trusted |
| 13 | `FK_AccountTokens_User` | `Account_Tokens.UserID` | `Users.UserID` | **CASCADE** | trusted |
| 14 | `FK_AdminAuditEvents_Admin` | `Admin_Audit_Events.AdminUserID` | `Users.UserID` | NO ACTION | trusted |

- 1–10 ders şemasından (0001), 11–12 çeviri migration'ından (0002), 13–14 güvenlik migration'ından (0006) geliyor.
- Hiçbir FK disabled veya untrusted değil. Hepsinde ON UPDATE NO ACTION.
- Yetim (orphan) kayıt kontrolleri [DB]:
  - `Journey_Tasks` içinde yolculuğu olmayan satır: 0;
  - `Completed` olup `CompletedAt` boş: 0, tersi de 0;
  - `Resolved` olup `ResolvedAt` boş: 0;
  - kendine bağımlı şablon: 0.

### 3.2 İlişki türleri

| İlişki | Tür | Nasıl |
|---|---|---|
| `Users` → `Journeys` | One-to-Many | FK 1. Bir öğrencinin birden çok yolculuğu olabilir; aynı üniversite ve tarih için tek (`UQ_Journeys_UserUniArrival`) |
| `Universities` → `Journeys` | One-to-Many | FK 2 |
| `Universities` → `Task_Templates` | One-to-Many (opsiyonel) | FK 3. `UniversityID` NULL ise şablon global |
| `Journeys` ↔ `Task_Templates` | **Many-to-Many** | Ara tablo `Journey_Tasks` (FK 4, FK 5, `UQ (JourneyID, TaskID)`); kendi nitelikleri var (`TaskStatus`, `CompletedAt`, `DueDate`) |
| `Task_Templates` ↔ `Task_Templates` | **Many-to-Many (self)** | `Task_Dependencies` (FK 6, FK 7, bileşik PK). Yönlü graf |
| `Task_Templates` → `Information_Sources` | One-to-Many | FK 8 |
| `Journey_Tasks` → `Help_Requests` | One-to-Many | FK 9. Bir görev için birden çok talep olabilir |
| `Users` (mentör/admin) → `Help_Requests` | One-to-Many (opsiyonel) | FK 10. Atanmamış talepte NULL |
| `Task_Templates` → `Task_Template_Translations` | One-to-Many, pratikte **One-to-Zero-or-One** | PK `(TaskID, LanguageCode)` ve CHECK yalnız `'tr'` → şablon başına en fazla 1 satır |
| `Information_Sources` → `Information_Source_Translations` | Aynı şekilde, pratikte 1:0..1 | FK 12 (CASCADE) |
| `Users` → `Account_Tokens` | One-to-Many | FK 13 (CASCADE) |
| `Users` (admin) → `Admin_Audit_Events` | One-to-Many | FK 14 (NO ACTION) |
| `Rate_Limit_Buckets` | İlişkisiz | Bilinçli olarak FK yok (HMAC anahtarı) |

Gerçek bir One-to-One ilişki (PK = FK) yok.

### 3.3 Bir kullanıcının Journey oluşturması
1. **Kontroller:** `usp_Journey_CreateWithTasks` önce kullanıcının aktif bir **Student** olduğunu (51013) ve üniversitenin var olduğunu (51014) denetliyor.
2. **Kayıt:** `Journeys` satırını ekliyor (`UserID` FK 1, `UniversityID` FK 2). Aynı kullanıcı, üniversite ve tarih için ikinci kayıt `UQ_Journeys_UserUniArrival` ile reddediliyor.
3. **Görevler:** Aynı transaction içinde uygun şablonlar `Journey_Tasks` tablosuna kopyalanıyor (§8, adım 3–4).

### 3.4 Üniversiteye bağlı şablonlar, `Task_Templates` ve `Journey_Tasks`
- **Global ve üniversiteye özel şablonlar:** `Task_Templates.UniversityID = NULL` ise şablon her üniversiteye, değilse yalnızca o üniversiteye uygulanır.
- **Uygunluk kuralı.** Bir şablon şu dört koşulu birlikte sağlarsa yolculuğa uygundur:
  - `IsActive = 1`;
  - `UniversityID IS NULL` veya yolculuğun üniversitesi;
  - `ApplicableProgram IN ('All', ProgramType)`;
  - `AccommodationCondition IN ('Any', AccommodationStatus)`.
- **Kuralın üç yerde aynısı var:**
  - SQL: `usp_Journey_CreateWithTasks` ve trigger;
  - TypeScript: `src/domain/journeyEngine.ts` → `isTemplateApplicable`.
- **Satır kopyalama:** `Journey_Tasks` uygun şablonun yolculuktaki kopyasıdır. Şablon sonradan değişse de satır kalır.
- **Yeniden planlama:** `replanJourney` (`repositories/journeys.ts`) eksik şablonları ekliyor, artık uygun olmayanları `NotApplicable` yapıyor ve geri gelenleri yeniden açıyor. Hiçbir satır silinmiyor, tamamlanmış görevler korunuyor.

### 3.5 `Task_Dependencies` üzerinden ön koşul mantığı
Bir görev `Completed` yapılırken her ön koşul için şu kural uygulanıyor:

| Ön koşulun yolculuktaki durumu | Sonuç |
|---|---|
| `Journey_Tasks` satırı `Completed` veya `NotApplicable` | Karşılanmış |
| Satırı yok ve şablonu bu yolculuğa uygun değil (pasif, başka üniversite, başka program veya konaklama) | Karşılanmış |
| Satırı var ama tamamlanmamış | **Engeller** |
| Satırı yok ama şablonu uygun (veri boşluğu) | **Engeller**; yeniden planlama eksik satırı ekler |

- **SQL tarafı:** `trg_JourneyTasks_ValidatePrerequisites` (0003), ihlalde hata 51001.
- **TypeScript tarafı:** `src/domain/prerequisites.ts` (`unmetPrerequisites`, `checkTransition`). Bu ayrıca **tersini de** denetliyor: bağımlı bir görev tamamlanmışken ön koşulu geri alınamaz.
- **Eşitlik testi:** `npm run test:db`, aynı 19 durumu hem SQL'e hem TypeScript'e çalıştırıyor; 19/19 [TEST].

### 3.6 `Help_Requests` ile Student ve Mentor ilişkisi
- **Öğrenci (dolaylı):** `Help_Requests.JourneyTaskID → Journey_Tasks.JourneyID → Journeys.UserID`. Sahiplik her sorguda bu zincirle kontrol ediliyor (`help.ts` → `ownedRequestStatus`, `listStudentRequests` içinde `j.UserID = @userId`).
- **Mentör (doğrudan):** `Help_Requests.MentorUserID → Users.UserID`.
  - Trigger yalnızca aktif **Mentor veya Admin** atanmasına izin veriyor.
  - Mentör yalnızca `MentorUserID = @mentorId` olan talepleri görüyor (`listMentorRequests`, `getMentorRequest`) ve yalnızca bunları çözebiliyor (`resolveRequest`: `@isAdmin = 1 OR MentorUserID = @actorId`).

### 3.7 Güvenlik tablolarının `Users` ile ilişkisi
- `Account_Tokens.UserID`: CASCADE. Kullanıcı silinirse token'ları da silinir.
- `Admin_Audit_Events.AdminUserID`: NO ACTION. Audit geçmişi olan admin silinemez; anonimleştirme betiği zaten yalnızca Student hesaplarını işliyor.
- `Users.SessionVersion` ve `Users.EmailVerifiedAt`: oturum iptali ve e-posta doğrulama durumu için `Users` tablosundaki kolonlar.
- `Rate_Limit_Buckets`: `Users` ile bağı yok.

### 3.8 Mermaid ER diyagramı (gerçek DB ile tutarlı)

```mermaid
erDiagram
    Users ||--o{ Journeys : "FK_Journeys_User"
    Universities ||--o{ Journeys : "FK_Journeys_University"
    Universities |o--o{ Task_Templates : "FK_TaskTemplates_University (NULL = global)"
    Journeys ||--o{ Journey_Tasks : "FK_JourneyTasks_Journey"
    Task_Templates ||--o{ Journey_Tasks : "FK_JourneyTasks_Template"
    Task_Templates ||--o{ Task_Dependencies : "FK_TaskDependencies_Task"
    Task_Templates ||--o{ Task_Dependencies : "FK_TaskDependencies_RequiredTask"
    Task_Templates ||--o{ Information_Sources : "FK_InformationSources_Task"
    Journey_Tasks ||--o{ Help_Requests : "FK_HelpRequests_JourneyTask"
    Users |o--o{ Help_Requests : "FK_HelpRequests_Mentor (NULL = unassigned)"
    Task_Templates ||--o| Task_Template_Translations : "FK_TaskTemplateTranslations_Task"
    Information_Sources ||--o| Information_Source_Translations : "FK_SourceTranslations_Source (CASCADE)"
    Users ||--o{ Account_Tokens : "FK_AccountTokens_User (CASCADE)"
    Users ||--o{ Admin_Audit_Events : "FK_AdminAuditEvents_Admin"

    Users {
        int UserID PK
        nvarchar Email UK
        nvarchar PasswordHash
        nvarchar UserRole
        bit IsActive
        datetime2 CreatedAt
        int SessionVersion
        datetime2 EmailVerifiedAt
    }
    Universities {
        int UniversityID PK
        nvarchar UniversityName
        nvarchar City
        char CountryCode
    }
    Journeys {
        int JourneyID PK
        int UserID FK
        int UniversityID FK
        date ArrivalDate
        nvarchar ProgramType
        nvarchar AccommodationStatus
        nvarchar JourneyStatus
    }
    Task_Templates {
        int TaskID PK
        int UniversityID FK
        nvarchar TaskTitle
        nvarchar JourneyStage
        nvarchar ApplicableProgram
        nvarchar AccommodationCondition
        tinyint Priority
        bit IsActive
    }
    Journey_Tasks {
        int JourneyTaskID PK
        int JourneyID FK
        int TaskID FK
        nvarchar TaskStatus
        date DueDate
        datetime2 CompletedAt
    }
    Task_Dependencies {
        int TaskID PK,FK
        int RequiredTaskID PK,FK
    }
    Information_Sources {
        int SourceID PK
        int TaskID FK
        nvarchar SourceURL
        nvarchar SourceStatus
        datetime2 LastVerifiedAt
    }
    Help_Requests {
        int RequestID PK
        int JourneyTaskID FK
        int MentorUserID FK
        nvarchar RequestStatus
        datetime2 ResolvedAt
    }
    Task_Template_Translations {
        int TaskID PK,FK
        char LanguageCode PK
        nvarchar TaskTitle
    }
    Information_Source_Translations {
        int SourceID PK,FK
        char LanguageCode PK
        nvarchar SourceTitle
    }
    Account_Tokens {
        int TokenID PK
        int UserID FK
        varchar Purpose
        binary TokenHash UK
        datetime2 ExpiresAt
        datetime2 UsedAt
    }
    Admin_Audit_Events {
        bigint EventID PK
        uniqueidentifier EventUid UK
        int AdminUserID FK
        varchar Action
        datetime2 CreatedAt
    }
    Rate_Limit_Buckets {
        char BucketKey PK
        varchar Scope
        int Hits
        datetime2 WindowEndsAt
    }
```

`Rate_Limit_Buckets` diyagramda bilinçli olarak ilişkisiz duruyor.

---

## 4. Stored procedure, trigger, index ve cursor

### 4.1 Stored procedure'ler (10) [DB + REPO]

| Procedure | Kaynak | Parametreler | Ne yapar | Transaction / hata | Uygulamada çağrıldığı yer |
|---|---|---|---|---|---|
| `usp_User_Insert` | 0001 (INSERT, ders) | `@FirstName NVARCHAR(100)`, `@LastName NVARCHAR(100)`, `@Email NVARCHAR(255)`, `@PasswordHash NVARCHAR(255)`, `@NewUserID INT OUTPUT` | Boş hash'i reddeder (51010). Rolü her zaman `Student` olarak ekler. `SCOPE_IDENTITY()` döndürür | Tek INSERT, açık transaction yok. Çift e-posta `UQ_Users_Email` ile 2627 veya 2601 hatası verir; uygulama bunu "e-posta kayıtlı" mesajına çevirir (`errors.ts:35`) | `repositories/users.ts` → `createStudent`; `scripts/db/seed-dev-users.mjs` |
| `usp_JourneyTask_UpdateStatus` | 0001 (UPDATE, ders) | `@JourneyTaskID INT`, `@NewStatus NVARCHAR(20)` | Satır yoksa 51011. Durumu yazar; `Completed` dışına çıkarken `CompletedAt`'i aynı UPDATE'te NULL yapar. Son satırı SELECT ile döndürür | Kendi transaction'ı yok; uygulamanın transaction'ına katılır. İki trigger tetiklenir | `repositories/tasks.ts` → `updateTaskStatus` (`withTransaction` + `UPDLOCK` içinde) |
| `usp_HelpRequest_DeleteOpen` | 0001 (DELETE, ders) | `@RequestID INT` | Yalnızca `Open` ve atanmamış talebi siler; aksi halde 51012 | Tek DELETE | `repositories/help.ts` → `withdrawRequest` (önce sahiplik kontrolü) |
| `usp_Journey_CreateWithTasks` | 0001 (TRANSACTION, ders) | `@UserID`, `@UniversityID`, `@ArrivalDate DATE`, `@ProgramType NVARCHAR(20)`, `@AccommodationStatus NVARCHAR(20)`, `@NewJourneyID INT OUTPUT` | Aktif Student (51013) ve üniversite (51014) kontrolü; `Journeys` INSERT; uygun şablonlar için `Journey_Tasks` INSERT…SELECT | `SET XACT_ABORT ON`, `BEGIN TRY / BEGIN TRANSACTION … COMMIT`, CATCH'te `ROLLBACK` + `THROW` | `repositories/journeys.ts` → `createJourney`. Uygulama bunu kendi `withTransaction` bloğu içinde çağırıyor (iç içe transaction, §7.5) |
| `usp_Journey_PendingTaskCursorReport` | 0001 (CURSOR, ders) | `@JourneyID INT` | Açık görevleri öncelik ve başlık sırasıyla numaralandırıp tablo değişkeninden döndürür | `CURSOR LOCAL FAST_FORWARD`; transaction yok | `repositories/tasks.ts` → `pendingTaskReport` (yolculuk rapor sayfası) |
| `usp_RateLimit_Hit` | 0006 | `@BucketKey CHAR(64)`, `@Scope VARCHAR(30)`, `@WindowSeconds INT`, `@Hits INT OUTPUT` | Sabit pencere sayacı. Pencere bittiyse 1'e sıfırlar, yoksa artırır; satır yoksa ekler | `XACT_ABORT ON`, açık transaction, `UPDLOCK, HOLDLOCK`. 100 paralel çağrıda kayıp artış 0 [TEST] | `src/server/rateLimit.ts` → `hit` |
| `usp_RateLimit_Peek` | 0006 | `@BucketKey`, `@Hits OUTPUT` | Saymadan mevcut sayıyı okur (pencere bittiyse 0) | Tek SELECT | `rateLimit.ts` → `isBlocked` |
| `usp_RateLimit_Reset` | 0006 | `@BucketKey` | Anahtarı siler (başarılı girişte istemci + hesap çifti için) | Tek DELETE | `rateLimit.ts` → `reset` |
| `usp_RateLimit_Purge` | 0006 | `@MaxRows INT = 500` | Süresi bitmiş pencereleri `DELETE TOP (@MaxRows)` ile siler; silinen sayıyı döndürür | Partili | `rateLimit.ts` (yaklaşık %2 olasılıkla), `scripts/db/maintenance.mjs` |
| `usp_AdminAudit_Purge` | 0006 | `@KeepDays INT = 730` | 365 günden azını reddeder (51023). Session context ile trigger'a "saklama işlemi" bildirir ve eski olayları siler | Tek DELETE; trigger 365 günü tekrar denetler | Yalnızca `scripts/db/maintenance.mjs` (`--audit-days`). Uygulama arayüzünde yok |

**Not:** `usp_User_Insert` ve `usp_Journey_CreateWithTasks` bilerek `SCOPE_IDENTITY()` kullanıyor. `@@IDENTITY` yalnızca `database/local/04_verify.sql` içinde gösterim amacıyla okunuyor: aynı sonuç satırında `NewUserID` (SCOPE_IDENTITY) ile "@@IDENTITY after journey insert" yan yana veriliyor [REPO].

### 4.2 Trigger'lar (4) [DB]

| Trigger | Tablo | Tür / olay | Görev | Hata |
|---|---|---|---|---|
| `trg_JourneyTasks_ValidatePrerequisites` | `Journey_Tasks` | AFTER INSERT, UPDATE | Bir satır `Completed` olurken karşılanmamış ön koşul varsa reddeder (kural §3.5). Çoklu satır güvenli (`inserted` ile JOIN) | `THROW 51001` |
| `trg_JourneyTasks_CompletionTimestamp` | `Journey_Tasks` | AFTER INSERT, UPDATE | `TaskStatus` değiştiyse: `Completed` → `CompletedAt = COALESCE(i.CompletedAt, SYSUTCDATETIME())`; başka bir durum → NULL. `IF NOT UPDATE(TaskStatus) RETURN` iç içe güncellemede özyinelemeyi engelliyor | |
| `trg_HelpRequests_ValidateMentor` | `Help_Requests` | AFTER INSERT, UPDATE | `MentorUserID` aktif bir Mentor veya Admin değilse reddeder | `THROW 51002` |
| `trg_AdminAuditEvents_AppendOnly` | `Admin_Audit_Events` | **INSTEAD OF** UPDATE, DELETE | UPDATE her zaman reddedilir (51020). DELETE yalnızca `SESSION_CONTEXT('fs_audit_retention') = 1` iken çalışır (51021) ve 365 günden yeni kayıtları silmez (51022) | 51020–51022 |

Hepsi aktif (`is_disabled = 0`). Uygulama 51001, 51002 ve 51010–51014 numaralarını kullanıcıya gösterilen çevrilmiş mesajlara eşliyor (`src/server/errors.ts:18-24`).

### 4.3 Index'ler (28) [DB]

**(A) PRIMARY KEY kaynaklı, hepsi CLUSTERED (13):** `PK_Users (UserID)`, `PK_Universities (UniversityID)`, `PK_Journeys (JourneyID)`, `PK_TaskTemplates (TaskID)`, `PK_JourneyTasks (JourneyTaskID)`, `PK_TaskDependencies (TaskID, RequiredTaskID)`, `PK_InformationSources (SourceID)`, `PK_HelpRequests (RequestID)`, `PK_TaskTemplateTranslations (TaskID, LanguageCode)`, `PK_SourceTranslations (SourceID, LanguageCode)`, `PK_RateLimitBuckets (BucketKey)`, `PK_AccountTokens (TokenID)`, `PK_AdminAuditEvents (EventID)`.

**(B) UNIQUE constraint kaynaklı, NONCLUSTERED (6):**

| Index | Kolonlar | Hızlandırdığı ve koruduğu |
|---|---|---|
| `UQ_Users_Email` | `Email` | Giriş ve kayıtta e-posta araması (`findCredentialsByEmail`); tekillik |
| `UQ_Universities_NameCity` | `UniversityName, City` | Tekillik |
| `UQ_Journeys_UserUniArrival` | `UserID, UniversityID, ArrivalDate` | Tekillik; `UserID` ilk kolon olduğu için kullanıcıya göre aramayı da destekler |
| `UQ_JourneyTasks_JourneyTask` | `JourneyID, TaskID` | Tekillik; yolculuğun görevleri; trigger'daki ön koşul satırı araması (`JourneyID + TaskID`) |
| `UQ_AccountTokens_Hash` | `TokenHash` | Token tüketme ve kontrol (`WHERE TokenHash = @hash`) |
| `UQ_AdminAuditEvents_Uid` | `EventUid` | Tekillik |

**(C) Elle oluşturulmuş NONCLUSTERED (9):**

| Index | Tablo (kolonlar) | Kaynak | Hızlandırdığı sorgu |
|---|---|---|---|
| `IX_Journeys_User` | `Journeys (UserID, JourneyStatus)` | 0001 | Öğrencinin yolculukları (`listJourneys`) |
| `IX_JourneyTasks_JourneyStatus` | `Journey_Tasks (JourneyID, TaskStatus)` | 0001 | Yolculuğun görevleri ve duruma göre sayımları |
| `IX_HelpRequests_MentorStatus` | `Help_Requests (MentorUserID, RequestStatus, CreatedAt)` | 0001 | Mentör kuyruğu (`listMentorRequests`) |
| `IX_Sources_TaskStatus` | `Information_Sources (TaskID, SourceStatus)` | 0001 | Görevin kaynakları (`listSourcesForTask`) |
| `IX_RateLimitBuckets_WindowEnds` | `Rate_Limit_Buckets (WindowEndsAt)` | 0006 | Temizlik (`usp_RateLimit_Purge`) |
| `IX_AccountTokens_UserPurpose` | `Account_Tokens (UserID, Purpose) INCLUDE (UsedAt, ExpiresAt)` | 0006 | Yeni token verilirken eskilerini geçersiz kılma (`issueToken`) |
| `IX_AdminAuditEvents_Created` | `Admin_Audit_Events (CreatedAt DESC)` | 0006 | Audit sayfası sıralaması; saklama süresi temizliği |
| `IX_AdminAuditEvents_Entity` | `(EntityType, EntityID)` | 0006 | Bir varlığın geçmişi |
| `IX_AdminAuditEvents_Action` | `(Action, CreatedAt DESC)` | 0006 | Audit eyleme göre filtre |

**Maliyetler ve olası eksik veya gereksiz index'ler:**
- **Eksik:** `Help_Requests.JourneyTaskID` için index yok. Öğrenci talep listesi bu kolon üzerinden JOIN yapıyor. Ölçüm, 20.000 sentetik talep üzerinde rollback edilen bir transaction içinde yapıldı [TEST, `database/tests/0005_measure.sql`]:
  - öğrenci listesi: 418 → 36 logical read;
  - tek görevin talepleri: 418 → 2 logical read;
  - insert maliyeti: talep başına 4 → 6 read.

  `proposals/0005` bu tek index'i öneriyor; **uygulanmadı**.
- **Bilinçli olarak eklenmeyenler:**
  - `Journey_Tasks.TaskID`: yeni yolculukta yazma maliyeti 126 → 264 read; uygulama bu sorguyu hiç çalıştırmıyor.
  - `Task_Dependencies.RequiredTaskID`: 4 → 2 read; tablo küçük kalıyor.
- **Muhtemelen gereksiz:**
  - `IX_AdminAuditEvents_Entity (EntityType, EntityID)`: Audit sayfası (`src/server/audit.ts` → `listAuditEvents`) yalnızca `Action` ve `EntityType` ile filtreliyor; `EntityID` ile filtre yok, ikinci kolon kullanılmıyor. Ayrıca filtreler `(@x IS NULL OR kolon = @x)` kalıbında. Bu kalıp `OPTION (RECOMPILE)` olmadan index seek'i garanti etmiyor; pilot boyutunda etkisi yok.
  - `IX_Journeys_User`: `UQ_Journeys_UserUniArrival` zaten `UserID` ile başlıyor, yani kısmen örtüşüyor.

  Pilot boyutunda iki index'in de etkisi ölçülemiyor; kaldırma önerilmiyor.
- **Parçalanma:** `scripts/db/maintenance.mjs`'e göre 100 sayfayı geçen index yok, dolayısıyla parçalanma anlamlı değil. Bu kısım owner yetkisiyle çalıştırılmadı (uygulama login'inde `VIEW DATABASE STATE` yok).

### 4.4 Cursor
- **Tek cursor:** `usp_Journey_PendingTaskCursorReport` içinde `CURSOR LOCAL FAST_FORWARD`.
- **Ne yapıyor:** `Pending`, `InProgress` ve `Blocked` durumundaki görevleri `Priority, TaskTitle` sırasıyla okuyor, sıra numarası veriyor ve tablo değişkeninde döndürüyor.
- **Neden cursor:**
  - procedure gövdesinde "course demonstration" olarak işaretli; ders şartı olan cursor gösterimi için var;
  - işlevsel olarak `ROW_NUMBER() OVER (ORDER BY …)` ile tek SELECT'te yazılabilirdi.
- **Seçenekler doğru:** `LOCAL FAST_FORWARD` (salt okunur, yalnızca ileri) ve `CLOSE / DEALLOCATE` doğru kullanılmış.
- **Kullanım:** Uygulama raporu gerçekten çağırıyor (`/journey/[journeyId]/report`). Rapor İngilizce başlık döndürüyor, çeviri tablosunu kullanmıyor.

---

## 5. Migration geçmişi

Migration takip tablosu (ör. `schema_migrations`) yok. "Uygulandı" bilgisi:
- nesnelerin varlığından;
- `create_date` ve `modify_date` değerlerinden;
- `docs/database.md` ve `docs/security.md` kayıtlarından

birlikte çıkarıldı. Tüm migration'lar başta `DB_NAME()` ile sistem veritabanlarını reddediyor. `scripts/db/local-setup.mjs`, `database/migrations/*.sql` dosyalarını sırayla çalıştırıyor.

### 0001: initial schema (ders şeması)
- **Neden:** Ders için tasarlanan 8 tablolu şemanın bu projede yeniden kurulabilir hali. Okul sunucusundaki şemayla karşılaştırması `firststeps_school_schema.sql` (SSMS dışa aktarımı) üzerinden yapılmış. `docs/database.md` aynılık bildiriyor; bu denetimde yeniden karşılaştırılmadı.
- **Oluşturduğu nesneler:** 8 tablo, 10 FK, UNIQUE ve CHECK constraint'ler, 4 IX, 3 trigger, 5 procedure.
- **Uygulandı mı:** Evet, 2026-11-08.
- **Mevcut veriyle uyum:** Tablolar `IF OBJECT_ID(...) IS NULL` ile yalnızca yoksa oluşturuluyor; hiçbir şey silinmiyor.
- **Tekrar çalıştırma:** Güvenli. Modüller `CREATE OR ALTER`, index'ler `IF NOT EXISTS` ile korunuyor (12 koruma). DB'deki `modify_date` = 21:21 tekrar çalıştırıldığını gösteriyor.
- **Önemli not:** Tekrar çalıştırma 0003'ün değiştirdiği trigger'ı eski haline döndürebilir mi? Mevcut durumda trigger 0003 sürümünde ve `modify_date` 2026-11-09. 0001 trigger'ı `CREATE OR ALTER` ile yazıyorsa, 0001'i tek başına yeniden çalıştırmak trigger'ı geri alır. Sıralı çalıştırmada (`local-setup` ve CI) 0003 hemen ardından tekrar uygulandığı için sonuç doğru kalıyor. CI tüm migration'ları iki kez çalıştırıyor ve doğrulama testleri geçiyor [TEST]. **Risk:** 0001'i tek başına elle çalıştırmak.
- **Geri dönüş:** Yok (ilk şema).

### 0002: content translations
- **Neden:** İngilizce/Türkçe içerik.
- **Nesneler:** `Task_Template_Translations`, `Information_Source_Translations` (PK, FK, CHECK `'tr'`).
- **Uygulandı mı:** Evet, 2026-11-08 17:30.
- **Uyum:** Yeni tablolar; mevcut veriye dokunmuyor.
- **Tekrar çalıştırma:** Güvenli (`IF OBJECT_ID IS NULL`).
- **Geri dönüş:** Ayrı rollback dosyası yok.

### 0003: prerequisite applicability (Issue 001)
- **Neden:** Yolculuğa uygun olmayan ön koşullar bağımlı görevleri haksız yere kilitliyordu.
- **Nesneler:** `trg_JourneyTasks_ValidatePrerequisites` (`CREATE OR ALTER`).
- **Uygulandı mı:** Evet, onaylı, 2026-11-09.
- **Uyum:** Yalnızca gelecekteki tamamlamaları etkiliyor; hata numarası (51001) değişmedi.
- **Tekrar çalıştırma:** Güvenli.
- **Geri dönüş:** `database/rollbacks/0003_rollback.sql`; prova betiği `rehearse_rollback.sql` (rollback edilen transaction içinde).

### 0004: session version
- **Neden:** Kalıcı oturum iptali.
- **Nesneler:** `Users.SessionVersion INT NOT NULL DEFAULT 0`, `CK_Users_SessionVersion`.
- **Uygulandı mı:** Evet, onaylı, 2026-11-09.
- **Uyum:** Mevcut satırlar 0 aldı; kullanıcılar bir kez yeniden giriş yaptı.
- **Tekrar çalıştırma:** Güvenli (`COL_LENGTH` ve `sys.check_constraints` kontrolü).
- **Geri dönüş:** `database/rollbacks/0004_rollback.sql` (önce uygulama kodu geri alınmalı).

### 0005: foreign key index (**öneri; uygulanmadı**)
- `database/proposals/` içinde duruyor; `migrations/` klasöründe 0005 numarası boş. Numaralandırma boşluğu bu yüzden var.
- İçerik: tek index, `IX_HelpRequests_JourneyTask` (ölçüm §4.3).
- Onay bekliyor. Geri dönüşü tek bir `DROP INDEX`.

### 0006: security infrastructure
- **Neden:** Kalıcı rate limit, e-posta doğrulama, şifre sıfırlama ve yönetici audit kaydı.
- **Nesneler:**
  - tablolar: `Rate_Limit_Buckets`, `Account_Tokens`, `Admin_Audit_Events`;
  - kolon: `Users.EmailVerifiedAt`;
  - 5 procedure, 1 INSTEAD OF trigger, 5 index.
- **Uygulandı mı:** Evet. Onaylandı ve 2026-11-10'da, doğrulanmış yedek alındıktan sonra uygulandı:
  - yedek: `FirstSteps_Dev_20261110_013902.bak`, restore testi başarılı;
  - ardından `0006_verify` 11/11, `04_verify` 12/12, parity 19/19 [TEST].
- **Uyum:**
  - Kolon ve backfill aynı transaction içinde ve yalnızca kolon ilk kez oluşturulurken çalışıyor (`IF COL_LENGTH(...) IS NULL`, `XACT_ABORT ON`).
  - O anda var olan 4 hesap `EmailVerifiedAt = CreatedAt` aldı [DB].
  - İlk sürümdeki hata (yeniden çalıştırmada doğrulanmamış hesapları doğrulama) uygulamadan önce düzeltildi: `0006_rerun_unverified.sql`'de eski sürüm 6 hesabı yanlışlıkla doğruladı, yeni sürüm 0 [TEST].
- **Tekrar çalıştırma:** Güvenli. `0006_idempotency.sql` 7 senaryoyu sınıyor, 9/9 PASS. Dev'de ikinci çalıştırma hiçbir şeyi değiştirmedi [TEST].
- **Geri dönüş:** `database/rollbacks/0006_rollback.sql`. **Yıkıcı:** token'ları ve audit geçmişini siler; yalnızca elle çalıştırılmalı, önce yedek alınmalı.

---

## 6. Siber güvenlik

| # | Mekanizma | Nasıl çalışıyor (dosya / nesne) | Kanıt |
|---|---|---|---|
| 6.1 | **Argon2id** | `src/server/password.ts`: `@node-rs/argon2`, `algorithm: 2` (Argon2id), `memoryCost: 19456` (19 MiB), `timeCost: 2`, `parallelism: 1` (OWASP minimumu). `verify` parametreleri hash'in kendisinden okuyor; bozuk hash `false` döner. Bilinmeyen e-postada da sahte bir hash hesaplanıyor, böylece süre farkı ile hesap varlığı anlaşılamıyor (`actions/auth.ts`, `signIn`) | [DB] 4/4 hash `$argon2id$`; [TEST] verify ortanca 10.4 ms |
| 6.2 | **Kimlik doğrulama ve oturum** | `src/server/session.ts`: HS256 JWT, `fs_session` çerezi (`httpOnly`, `sameSite: lax`, üretimde `secure`), 24 saat mutlak ömür. Claim'ler: `userId`, `sv` (SessionVersion), `pv` (şifre hash'inin HMAC'i), `jti`. `src/server/dal.ts` → `getCurrentUser` her istekte `Users` satırını okuyup `IsActive`, `SessionVersion` ve `pv` değerlerini karşılaştırıyor; rol her zaman DB'den geliyor | [TEST] sahte ve kurcalanmış çerez reddi (E2E) |
| 6.3 | **SessionVersion ve oturum iptali** | `Users.SessionVersion` (0004). Atomik `UPDATE … SessionVersion + 1 OUTPUT inserted.SessionVersion`. Artıran olaylar: çıkış (`bumpSessionVersion`), şifre değişikliği ve şifre sıfırlama (`users.ts:59, 110`), admin rol veya durum değişikliği (`setUserRoleAndStatus`; yalnızca değer gerçekten değişince) | [TEST] çıkış sonrası token reddi, sunucu yeniden başlatılınca da korunuyor (`scripts/test-session-restart.mjs`) |
| 6.4 | **RBAC** | `dal.ts` → `requireRole(...)`: her server action'ın başında. Student eylemleri `requireRole("Student")` (8 eylem), mentör `requireRole("Mentor", "Admin")`, admin `requireRole("Admin")` (10 eylem). Admin kendi rolünü düşüremez veya kendini pasifleştiremez (`saveUser`). DB tarafında `CK_Users_Role` ve `usp_User_Insert` kaydın her zaman Student olmasını sağlıyor | [TEST] rol E2E testleri |
| 6.5 | **Sahiplik ve IDOR** | Sahiplik sorgunun içinde: `getJourney` (`WHERE j.UserID = @userId AND j.JourneyID = @journeyId`), `getTaskDetail` ve `updateTaskStatus` (`JOIN Journeys … j.UserID = @userId`), `ownedRequestStatus`, `createHelpRequest`, mentörde `MentorUserID = @mentorId`. Başkasının id'si "bulunamadı" sonucunu veriyor | [TEST] "a student cannot change another student's journey or task by tampering" E2E |
| 6.6 | **SQL injection ve parametreli sorgular** | `src/server/db.ts`: `query`, `execute` ve `procedure` değerleri yalnızca `request.input(name, type, value)` ile bağlıyor. Değişken SQL parçası olarak yalnızca koddaki sabitler ekleniyor (ör. `localizedTitle(...)`, `STATUS_ORDER`). Sayfalama `OFFSET @offset … FETCH NEXT @size` ile parametreli; sayfa numarası sınırlı. Kodda dinamik SQL içine kullanıcı girdisi eklenen bir yer bulunmadı | [REPO] |
| 6.7 | **Account_Tokens ve şifre sıfırlama** | `repositories/tokens.ts`: 32 rastgele byte (base64url, 43 karakter); DB'de yalnızca SHA-256 (`BINARY(32)`, UNIQUE). Yeni token eski kullanılmamışları geçersiz kılıyor. Tüketme tek atomik UPDATE: `UsedAt IS NULL AND ExpiresAt > now … OUTPUT inserted.UserID`. Ömür: doğrulama 24 saat, sıfırlama 30 dakika. Sıfırlama tek transaction'da token'ı tüketiyor, hash'i yazıyor, `SessionVersion + 1` yapıyor ve e-postayı doğrulanmış sayıyor. Bağlantı `APP_URL`'den üretiliyor (Host header'dan değil) | [TEST] 20 paralel tüketmede yalnızca 1 başarılı |
| 6.8 | **E-posta doğrulama** | `Users.EmailVerifiedAt`. Doğrulanmamış öğrenci yardım talebi açamıyor (`actions/student.ts:86`). Doğrulama sayfası token'ı yalnızca POST'ta (buton) tüketiyor, böylece e-posta tarayıcıları token'ı harcayamıyor | [TEST] E2E |
| 6.9 | **Rate_Limit_Buckets** | `rateLimit.ts` + `usp_RateLimit_*`. Politika (`src/server/authLimits.ts`): giriş başarısızlığı (çift 5/15 dk, istemci 30/15 dk, hesap 50/saat), kayıt, sıfırlama, yeniden gönderme, şifre değişikliği, veri dışa aktarma. Anahtarlar HMAC; e-posta veya IP saklanmıyor | [TEST] 100 paralel hit → tam 100 |
| 6.10 | **Admin_Audit_Events** | `src/server/audit.ts` → `audited(...)`: değişiklik ve audit kaydı **aynı transaction** içinde (`withTransaction` + AsyncLocalStorage). Değiştirilemezlik `trg_AdminAuditEvents_AppendOnly` ile sağlanıyor; uygulama login'i trigger'ı kapatamıyor ve tabloyu TRUNCATE edemiyor. `Details` JSON'unda gizli alanlar süzülüyor | [TEST] UPDATE, DELETE, TRUNCATE, DISABLE TRIGGER, DROP ve erken purge reddi (uygulama login'iyle 16/16) |
| 6.11 | **Transaction güvenliği** | `db.ts` → `withTransaction`: iç içe çağrı dış transaction'a katılıyor; deadlock kurbanı (1205) bir kez yeniden deneniyor; hata halinde rollback. Kritik okumalarda `UPDLOCK` (`updateTaskStatus`, `replanJourney`). Procedure'lerde `XACT_ABORT ON` | [REPO] |
| 6.12 | **Bağımlılık döngüsü** | Döngü kontrolü yalnızca uygulamada (`src/domain/dependencyGraph.ts` → `findCycle`, `actions/admin.ts` → `addDependency`). DB'de yalnızca kendine bağımlılık (`CK_TaskDependencies_NoSelf`) engelleniyor | [REPO] |
| 6.13 | **Hassas veri koruması** | Parola: Argon2id. Token: yalnızca hash. Rate limit: HMAC. Loglar: parola, token, hash ve çerez anahtarları `[redacted]`, e-postalar maskeleniyor (`src/server/log.ts`). Veri dışa aktarma hash ve oturum verisi içermiyor. Belge taraması (pasaport vb.) saklanmıyor | [TEST] log taraması temiz |
| 6.14 | **Sunucu ve bağlantı** | Uygulama yalnızca yerel `DB_SERVER` adresini ve `FirstSteps_Dev` / `FirstSteps_Test` adlarını kabul ediyor (`src/server/env.ts`). `DEPLOYMENT=public` iken şifreli ve sertifikası doğrulanan bağlantı zorunlu | [REPO] |

### 6.15 Tespit edilen güvenlik eksikleri ve riskler (önem sırasına göre)

| Önem | Bulgu | Etki | Öneri |
|---|---|---|---|
| **Orta** | **Bayat mentör ataması.** `trg_HelpRequests_ValidateMentor` yalnızca `Help_Requests` yazılırken çalışıyor. Bir Mentor sonradan Student yapılır veya pasifleştirilirse, ona atanmış `Assigned` talepler onda kalıyor. Pasif kullanıcı giriş yapamıyor ama talep kimseye görünmeden bekliyor; rolü Student olan kullanıcı talebi göremiyor (`requireRole`). Dev'de şu an böyle bir talep yok | Talepler sahipsiz kalır; mentör hesabı Student yapılırsa yeniden Mentor yapıldığında eski talepleri tekrar görür | `setUserRoleAndStatus` aynı transaction'da açık talepleri `Open`'a döndürsün veya admin uyarılsın |
| **Orta** | **Yamasız sunucu.** SQL Server 2022 RTM (16.0.1000.6); CU kurulmamış | Bilinen güvenlik düzeltmeleri eksik olabilir (yerel ortam) | En güncel CU ve GDR kurulsun (sahibinin işi; instance değişikliği) |
| Düşük | **Atomik olmayan döngü kontrolü.** Admin döngüyü okuyup sonra INSERT yapıyor; iki admin eşzamanlı ekleme yaparsa teorik olarak döngü oluşabilir | Döngü olursa ilgili görevler hiç tamamlanamaz | Kontrol ve INSERT `SERIALIZABLE` bir transaction içinde yapılsın veya bir DB trigger'ı eklensin |
| Düşük | **Collation.** `Turkish_CI_AS`'de `I ≠ i`. Tekillik, uygulamanın e-postayı küçük harfe çevirmesine (`src/lib/validation.ts:20`) dayanıyor. SSMS ile elle girilen `INFO@…` ve `info@…` iki ayrı hesap olabilir | Dev'de 0 küçük harf dışı e-posta [DB] | Gerekirse kolona binary veya `Latin1_General_CI_AS` collation verilsin, ya da bir CHECK (`Email = LOWER(Email)`) eklensin (DDL; onay gerekir) |
| Düşük | **Geniş DML yetkisi.** `db_datawriter` uygulama login'ine bütün tablolarda INSERT, UPDATE ve DELETE veriyor (ör. `Users.UserRole`). Audit tablosunu trigger koruyor | Uygulama ele geçirilirse hasar alanı geniş | Tablo bazında GRANT'larla daraltılabilir |
| Düşük | **Bilinçli tasarım (onay gerekmez).** `usp_AdminAudit_Purge` uygulama login'i tarafından da çalıştırılabiliyor (`EXECUTE ON SCHEMA::dbo`) | 365 günden yeni kayıt silinemiyor | Gerekirse EXECUTE yalnızca bakım login'ine verilsin |
| Bilgi | **Migration takip tablosu yok** | Bir veritabanının hangi sürümde olduğu yalnızca nesnelerden çıkarılabiliyor | `dbo.Schema_Migrations` eklenebilir |
| Bilgi | **Kurtarma noktası.** `SIMPLE` recovery model | En fazla son günlük yedeğe kadar kurtarma (kayıp penceresi 24 saat) | Pilot için kabul edilebilir; üretimde `FULL` ve log yedeği düşünülmeli |

---

## 7. Performans ve optimizasyon

Ölçülmüş sonuçlar **[ÖLÇÜLDÜ]**, tahminler **[TAHMİN]** olarak işaretlendi. Uygulanmamış öneriler açıkça belirtildi.

| Konu | Durum | Ayrıntı |
|---|---|---|
| 7.1 Connection pooling | Uygulandı | `db.ts`: süreç başına tek pool, `max 10, min 0, idleTimeoutMillis 30000`; bağlantı hatasında önbelleğe alınmıyor, sonraki istek yeniden deniyor. 40 eşzamanlı istekte havuz bekleme süresi ~50 ms **[ÖLÇÜLDÜ]** (`docs/performance.md`) |
| 7.2 Query timeout | Uygulandı | `connectionTimeout 15000`, `requestTimeout 15000`; 500 ms'yi aşan sorgu `slow_query` olarak loglanıyor (parametresiz, yalnızca ilk 80 karakter). 40 girişlik denemede `slow_query` sayısı 0 **[ÖLÇÜLDÜ]** |
| 7.3 Deadlock retry | Uygulandı | 1205 → tek tekrar (`withTransaction`). Gerçek bir deadlock gözlenmedi; tekrar yolu testle tetiklenmedi (**doğrulanamadı**) |
| 7.4 Index optimizasyonu | Kısmen | 0001 ve 0006 index'leri mevcut. 0005 ölçüldü ama **uygulanmadı** (§4.3) |
| 7.5 Transaction süreleri | Ölçüldü | Rate limit hit ortanca 1.1–1.4 ms, token verme ve tüketme 2.05 ms, oturum okuma 0.67 ms **[ÖLÇÜLDÜ]**. Dashboard sorgusunun SQL yürütmesi 0.12 ms **[ÖLÇÜLDÜ]**. Not: `createJourney` uygulama transaction'ı içinde transaction'lı bir procedure çağırıyor. İç `COMMIT` yalnızca `@@TRANCOUNT`'u düşürüyor; asıl commit dış transaction'da. Hata halinde iç `ROLLBACK` tüm transaction'ı geri alıyor ve uygulama bunu yakalıyor. İşlevsel olarak doğru, sadece iç içe |
| 7.6 N+1 riski | Düşük | Okuma yollarında döngü içinde sorgu bulunmadı (`listJourneyTasks` 2 sorgu + `Promise.all`). Tek istisna `replanJourney`: eklenen, `NotApplicable` yapılan ve yeniden açılan her görev için ayrı INSERT veya UPDATE (en fazla şablon sayısı kadar, şu an 18). Her satırda 2 trigger çalışıyor. Pilotta önemsiz **[TAHMİN]** |
| 7.7 Sayfalama | Kısmen | Kullanıcı listesi 50/sayfa ve audit sayfası `OFFSET/FETCH` ile sayfalı. **Sayfasız olanlar:** admin talep listesi (`listAllRequests`), kaynak listesi (`listSources`), mentör kuyruğu. Büyük veride bunlar büyür **[TAHMİN]** |
| 7.8 Locking ve concurrency | Uygulandı ve test edildi | `UPDLOCK` (görev durumu, yeniden planlama), `UPDLOCK+HOLDLOCK` (rate limit), atomik token tüketme. Yarış testleri: token 20 paralel → 1 başarı, rate limit 100 paralel → 100, kayıt 10 paralel aynı e-posta → 1 hesap **[ÖLÇÜLDÜ]** |
| 7.9 SQL Server Express sınırları | Bilgi | Microsoft'un belgelenmiş Express sınırları: veritabanı başına 10 GB, buffer pool yaklaşık 1.4 GB, 1 soket veya 4 çekirdeğin küçüğü, SQL Agent yok. Şu anki boyut: 72 MB data dosyası, kullanılan yaklaşık 10 MB. Agent olmadığı için yedekleme Windows Task Scheduler ile planlanıyor (hazır ama kaydedilmedi). `AUTO_CLOSE OFF` ve `min server memory 512` bellek ve soğuk başlangıç sorunları için bilinçli olarak ayarlandı (`database/local/00_create_database.sql`, `05_server_settings.sql`) |
| 7.10 Yedekleme ve restore doğrulaması | Uygulandı | `scripts/db/backup-dev.ps1`: `COPY_ONLY`, `CHECKSUM`, `RESTORE VERIFYONLY`, boş alan kontrolü. `scripts/db/restore-test.ps1`: ayrı veritabanına restore, `DBCC CHECKDB`, şema parmak izi karşılaştırması. Son yedek 8.1 MB, 0.9 s; restore testi başarılı **[ÖLÇÜLDÜ]** |
| 7.11 Performans testleri | Ölçüldü | 40 eşzamanlı giriş (40 tarayıcı sekmesi, aynı makine): ortanca 1.37 s. Bunun ~0.39 s'si sunucudaki giriş işlemi, ~0.3 s'si sonraki sayfanın oluşturulması, ~0.6 s'si tarayıcı ve test istemcisi **[ÖLÇÜLDÜ, son kalem kalan süre olarak hesaplandı]**. Argon2id 40 eşzamanlıda 171 ms'de bitiyor **[ÖLÇÜLDÜ]** |

**Uygulanmamış öneriler (tamamlanmış sayılmamalı):** 0005 index'i, sayfasız listelere sayfalama, ayrı makineden yük testi.

---

## 8. Next.js'ten MSSQL'e uçtan uca akış

**Ortak zincir:**
1. `src/app/[locale]/…/page.tsx` (form) çağırır;
2. `src/server/actions/*.ts` (server action, Zod doğrulaması, `requireRole`);
3. `src/server/repositories/*.ts`;
4. `src/server/db.ts` (`mssql` havuzu, tipli parametreler, `firststeps_app` login'i);
5. SQL Server: tablo, procedure, trigger.

| # | Adım | Next.js sayfası ve action | Repository / SQL | DB nesneleri |
|---|---|---|---|---|
| 1 | **Öğrenci kayıt olur** | `(auth)/register/page.tsx` → `actions/auth.ts` → `register` | Rate limit: `usp_RateLimit_Hit` (`register_email`, `register_client`). Argon2id hash (`password.ts`). `users.createStudent` → `EXEC dbo.usp_User_Insert` (OUTPUT `@NewUserID`). Doğrulama token'ı: `tokens.issueToken` (UPDATE + INSERT). E-posta gönderilir. `createSession` → JWT çerezi (`sv = 0`) | `Users` (`UQ_Users_Email`, `CK_Users_Role`, defaults), `Account_Tokens`, `Rate_Limit_Buckets` |
| 2 | **Giriş yapar** | `(auth)/sign-in/page.tsx` → `signIn` | `usp_RateLimit_Peek` (3 kova) → `SELECT … FROM Users WHERE Email = @email` (`UQ_Users_Email`) → `verifyPassword`. Başarısızlıkta `usp_RateLimit_Hit`; başarıda `usp_RateLimit_Reset` ve JWT (`sv`, `pv`). Sonraki her istekte `getCurrentUser` → `findSessionUser` | `Users`, `Rate_Limit_Buckets` |
| 3 | **Journey oluşturur** | `(app)/onboarding/page.tsx` → `actions/student.ts` → `createJourney` (`requireRole("Student")`) | `journeys.createJourney` → `withTransaction` → `EXEC dbo.usp_Journey_CreateWithTasks`; gerekirse aynı transaction'da `UPDATE Journeys SET HomeCountryCode` | `Journeys` (`UQ_Journeys_UserUniArrival`, CHECK'ler), procedure transaction'ı |
| 4 | **Görevler atanır** | (adım 3'ün içinde) | Procedure içinde `INSERT INTO Journey_Tasks … SELECT FROM Task_Templates WHERE IsActive = 1 AND (UniversityID IS NULL OR …) AND …`. Her satırda iki trigger çalışıyor (durum `Pending` olduğu için ikisi de bir şey yapmıyor). Sonradan: `refreshPlan` veya `changeAccommodation` → `replanJourney` | `Task_Templates`, `Journey_Tasks` (`UQ_JourneyTasks_JourneyTask`), triggerlar |
| 5 | **Ön koşullar kontrol edilir** | `(app)/journey/[journeyId]/page.tsx`, `(app)/tasks/[journeyTaskId]/page.tsx` | `tasks.listJourneyTasks` → `unmetPrerequisites` (TypeScript; kilitli görevler arayüzde gösteriliyor). Durum değişikliğinde `checkTransition` | `Task_Dependencies`, `Journey_Tasks`, `Task_Templates` |
| 6 | **Görev tamamlanır** | `actions/student.ts` → `updateTaskStatus` | `withTransaction`: sahiplik ve `UPDLOCK` SELECT → uygulama kuralı → `EXEC dbo.usp_JourneyTask_UpdateStatus`. DB'de `trg_JourneyTasks_ValidatePrerequisites` tekrar denetliyor (51001); `trg_JourneyTasks_CompletionTimestamp` `CompletedAt`'i dolduruyor | `Journey_Tasks`, `CK_JourneyTasks_CompletionTime`, 2 trigger |
| 7 | **Mentörden yardım istenir** | Görev sayfası → `createHelpRequest` (`requireRole("Student")`, doğrulanmış e-posta şartı) | `help.createHelpRequest`: sahiplik SELECT → `INSERT INTO Help_Requests … SCOPE_IDENTITY()`. Geri çekme `usp_HelpRequest_DeleteOpen` ile; kapatma `UPDATE … 'Closed'` ile (yalnızca `Resolved` ise) | `Help_Requests` (`CK_HelpRequests_*`, `trg_HelpRequests_ValidateMentor`) |
| 8 | **Admin talebi yönetir, mentör çözer** | `(app)/admin/requests/page.tsx` → `actions/admin.ts` → `assignMentor`; `(app)/mentor/requests/[requestId]/page.tsx` → `actions/mentor.ts` → `resolveHelpRequest` | Atama: `UPDATE Help_Requests SET MentorUserID, RequestStatus = 'Assigned' WHERE … IN ('Open', 'Assigned')`. Aday listesi `listActiveMentors` (aktif Mentor ve Admin). Çözme: `UPDATE … 'Resolved', ResolutionText, ResolvedAt WHERE (@isAdmin = 1 OR MentorUserID = @actorId)` | `Help_Requests`, `IX_HelpRequests_MentorStatus`, trigger 51002 |
| 9 | **Audit kaydı oluşur** | Her admin eylemi `audited(...)` ile sarılı (`actions/admin.ts`) | Aynı transaction: değişiklik + `INSERT INTO Admin_Audit_Events (AdminUserID, Action, EntityType, EntityID, Details)`. Görüntüleme: `(app)/admin/audit/page.tsx` → `listAuditEvents` (`OFFSET/FETCH`) | `Admin_Audit_Events`, `trg_AdminAuditEvents_AppendOnly`, `IX_AdminAuditEvents_*` |

Dev'deki kanıt: 3 talebin üçü de bu akıştan geçmiş (`Closed`, mentörlü, yanıtlı) ve 3 `mentor_assign` audit olayı oluşmuş [DB].

---

## 9. Üniversite ödeviyle uyumluluk

**Önemli:** Ödevin orijinal gereksinim dosyası (PDF, DOCX vb.) repository'de **yok**. Yazılı gereksinimlerin tek kaynağı `CLAUDE.md` içindeki "Academic requirements (Database final)" ve "Data model" bölümleri. Aşağıdaki değerlendirme bu metne dayanıyor. **Orijinal ödev metniyle yüzde yüz uyum iddia edilmiyor.**

| Gereksinim (CLAUDE.md'deki haliyle) | Durum | Kanıt |
|---|---|---|
| Veritabanı adı `26_StudentName_SP_ProjectName` kalıbında (`[26_Nevzat_Enes_SP_FirstSteps]`) | **Doğrulanamadı** | Okul sunucusundaki bu veritabanı bu denetimde (kural gereği) sorgulanmadı. Yerel geliştirme veritabanının adı `FirstSteps_Dev`; okul şeması `database/firststeps_school_schema.sql` dışa aktarımında duruyor |
| 8 bağlantılı tablo | **Tamamlandı** | `Users`, `Universities`, `Journeys`, `Task_Templates`, `Journey_Tasks`, `Task_Dependencies`, `Information_Sources`, `Help_Requests`; 10 FK [DB] |
| `Journey_Tasks` üzerinde UNIQUE(JourneyID, TaskID) | **Tamamlandı** | `UQ_JourneyTasks_JourneyTask`; `04_verify` "UNIQUE blocks duplicate journey task" PASS |
| `Task_Dependencies`'te Task_Templates'e iki FK | **Tamamlandı** | FK 6 ve FK 7 |
| Database Diagram | **Kısmen / doğrulanamadı** | Bu raporda bir Mermaid ER diyagramı var (§3.8). SSMS Database Diagram nesnesi `FirstSteps_Dev`'de yok (`sysdiagrams` tablosu yok); okul veritabanında olup olmadığı doğrulanamadı |
| SQL IUD procedure'leri | **Tamamlandı** | INSERT `usp_User_Insert`, UPDATE `usp_JourneyTask_UpdateStatus`, DELETE `usp_HelpRequest_DeleteOpen`; `04_verify`'da PASS |
| `@@IDENTITY` gösterimi | **Kısmen** | Procedure'ler bilerek `SCOPE_IDENTITY()` kullanıyor. `@@IDENTITY` yalnızca `database/local/04_verify.sql` sonuç satırında gösteriliyor ("@@IDENTITY after journey insert"). Ödev açıkça `@@IDENTITY` kullanımı istiyorsa sunumda iki fonksiyonun farkı anlatılmalı |
| Cursor | **Tamamlandı** | `usp_Journey_PendingTaskCursorReport` (`LOCAL FAST_FORWARD`); uygulamada rapor sayfası kullanıyor |
| Transaction | **Tamamlandı** | `usp_Journey_CreateWithTasks` (`TRY/CATCH`, `XACT_ABORT`) |
| En az 3 index | **Tamamlandı** | 0001'de 4 elle oluşturulmuş IX; toplam 9 IX |
| En az 3 trigger | **Tamamlandı** | 0001'de 3 trigger (51001, CompletedAt, 51002); toplam 4 |
| "Trigger tamamlanma zamanını doğru günceller" kabul testi | **Tamamlandı** | `trg_JourneyTasks_CompletionTimestamp`; Dev'de 3/3 tamamlanan görevde `CompletedAt` dolu, tutarsızlık 0 |
| "Yalnızca doğrulanmış sonuçlar sunulsun" | **Tamamlandı** (yerelde) | `04_verify` 12/12 PASS (Dev ve CI) |

**Ders için geliştirilen nesneler ile sonradan eklenen profesyonel özellikler:**
- **Ders projesinin özü (0001):** 8 tablo, 10 FK, 4 IX, 3 trigger, 5 procedure (IUD, transaction, cursor).
- **Sonradan eklenenler (ödev kapsamı dışında):** 0002 çeviriler, 0003 iş kuralı düzeltmesi, 0004 oturum sürümü, 0006 güvenlik altyapısı (3 tablo, 5 procedure, 1 trigger, 5 index), proposal 0005.

---

## 10. Son teknik değerlendirme

### 10.1 Güncel mimarinin özeti
Mimari üç katmanda kuruluyor:
- **Ders şeması:** normalize edilmiş 8 tablo. Kurallar hem constraint ve trigger'larda hem de TypeScript domain katmanında (`src/domain/*`) uygulanıyor. Bu iki katman bir parity testiyle eşit tutuluyor.
- **Çeviri tabloları:** İngilizceyi kaynak dil olarak bırakıyor.
- **Güvenlik katmanı (0006):** rate limit, token ve audit gibi işlevleri SQL Server içinde atomik ve kalıcı olarak sağlıyor.

Uygulama, DDL yetkisi olmayan bir login ile ve yalnızca parametreli sorgularla erişiyor.

### 10.2 Gerçek sayılar [DB]

| Nesne | 0001 (ders) | Toplam (şu an) |
|---|---|---|
| Tablo | 8 | **13** |
| PRIMARY KEY | 8 | **13** |
| FOREIGN KEY | 10 | **14** |
| UNIQUE constraint | 4 | **6** |
| CHECK constraint | 14 | **22** |
| DEFAULT constraint | — | **23** |
| Index (toplam) | 16 (8 PK + 4 UQ + 4 IX) | **28** (13 PK + 6 UQ + 9 IX) |
| Trigger | 3 | **4** |
| Stored procedure | 5 | **10** |
| Cursor | 1 | 1 |
| View / function | 0 | 0 |

0001 sütunundaki CHECK sayısı DB'den hesaplandı. 22 CHECK'ten şunlar çıkarıldı: 0002'nin 2'si, 0004'ün `CK_Users_SessionVersion`'ı ve 0006'nın 5'i. Kalan 14 CHECK 8 ana tabloda: `Users` 1, `Journeys` 3, `Task_Templates` 4, `Journey_Tasks` 2, `Task_Dependencies` 1, `Information_Sources` 1, `Help_Requests` 2. DEFAULT sayısı 0001 için ayrıca sayılmadı.

### 10.3 Teknik açıdan güçlü yönler
- **Çift katmanlı iş kuralı.** Uygulama net mesaj veriyor, DB aynı kuralı trigger ve CHECK ile tekrar uyguluyor; parity testi ikisini eşit tutuyor (19/19).
- **Atomik güvenlik ilkelleri.** Tek kullanımlık token (tek UPDATE), kayıpsız rate limit (`UPDLOCK+HOLDLOCK`), değişiklik ve audit aynı transaction'da; hepsinin yarış testleri var.
- **Değiştirilemez audit.** INSTEAD OF trigger ve session context ile; uygulama login'iyle denendi.
- **Sızdırmayan saklama.** Token SHA-256, rate limit HMAC, parola Argon2id; e-posta ve IP açık saklanmıyor.
- **Geçmişi silmeyen yeniden planlama.** `NotApplicable` durumu ile yapılıyor.
- **Güvenli migration'lar.** Tekrar çalıştırılabilir, korumalı ve sistem veritabanlarını reddediyor. Ayrıca rollback betikleri, idempotency testleri ve CI'da tek kullanımlık konteyner ile yeniden çalıştırma var.
- **Gerçek yedek doğrulaması.** Şema parmak izi karşılaştırmasıyla.

### 10.4 Tespit edilen mimari veya güvenlik sorunları
1. **Orta:** Bayat mentör ataması; rol veya durum değişikliğinde açık talepler sahipsiz kalıyor (§6.15).
2. **Orta:** SQL Server 2022 RTM, CU kurulmamış.
3. **Düşük:** Döngü kontrolü atomik değil; DB'de döngü koruması yok.
4. **Düşük:** `Turkish_CI_AS` collation'ında e-posta tekilliği uygulamaya bağımlı.
5. **Düşük:** `MentorUserID` adı Admin atamalarını kapsamıyor. Dev'de 3 talebin 2'si Admin'e atanmış; anlam karmaşası, mentör raporlarında yanlış sayım riski.
6. **Bilgi:** Migration takip tablosu yok; 0001'in tek başına yeniden çalıştırılması 0003 trigger'ını geri alabilir (sıralı çalıştırmada sorun yok).

### 10.5 Gereksiz karmaşıklıklar
- `Admin_Audit_Events.Outcome`: tek değer alabilen sabit bir kolon.
- `Journey_Tasks.DueDate`: yazma yolu yok.
- `Information_Source_Translations.UpdatedAt`: okunmuyor.
- `IX_Journeys_User` ile `UQ_Journeys_UserUniArrival` kısmen örtüşüyor.
- `createJourney`'de iç içe transaction: uygulama transaction'ı ile procedure transaction'ı birlikte. Doğru ama gereksiz katmanlı; ders procedure'ünü kullanmak için bu şekilde.
- Cursor yerine `ROW_NUMBER()` yeterliydi; ders gösterimi için korunuyor.

### 10.6 Veri bütünlüğü riskleri
- Bayat mentör ataması (yukarıda).
- Yeni bir bağımlılık eklendiğinde mevcut yolculuklarda "bağımlı görev tamamlanmış, ön koşul açık" durumu kalabilir. Trigger yalnızca `Completed`'a geçişte çalışıyor. Admin arayüzü uygunluk boşluklarını uyarıyor (`applicabilityGaps`) ama geçmiş satırlar düzeltilmiyor.
- DB düzeyinde CHECK olmayan alanlar: `Universities.CountryCode` (format), `Information_Sources.SourceURL` (şema), `Admin_Audit_Events.Action` ve `EntityType` (liste). Bunlar yalnızca uygulamada denetleniyor.
- Şu anki Dev verisinde yetim kayıt veya tutarsız zaman damgası yok [DB].

### 10.7 Performans darboğazları
- Ölçülmüş bir DB darboğazı yok; SQL yürütme süreleri milisaniyenin altında [ÖLÇÜLDÜ].
- Büyüme senaryosunda:
  - `Help_Requests.JourneyTaskID` index'i eksik (ölçüldü, 418 → 36 read);
  - admin talep, kaynak ve mentör listeleri sayfasız;
  - Express'in 10 GB ve bellek sınırları.

### 10.8 Önceliklendirilmiş öneriler

| Öncelik | Öneri | Tür | Onay gerekir mi |
|---|---|---|---|
| 1 | Rol veya durum değişikliğinde açık talepleri `Open`'a döndür veya admini uyar | Uygulama | Hayır (kod) |
| 2 | SQL Server 2022'ye en güncel CU ve GDR'yi kur | Instance | Evet (sahip) |
| 3 | Proposal 0005'i (tek index) uygula | DDL | Evet |
| 4 | Bağımlılık eklemeyi `SERIALIZABLE` transaction'a al; gerekirse DB'de döngü kontrolü | Uygulama / DDL | Kısmen |
| 5 | Admin talep ve kaynak listelerine sayfalama | Uygulama | Hayır |
| 6 | `Users.Email` için `Email = LOWER(Email)` CHECK'i veya uygun collation | DDL | Evet |
| 7 | `dbo.Schema_Migrations` takip tablosu | DDL | Evet |
| 8 | `DueDate`, `Outcome` ve `UpdatedAt` için kullan veya kaldır kararı | DDL | Evet |
| 9 | `MentorUserID` anlamını belgelemek veya yeniden adlandırmak (`AssigneeUserID`) | DDL + kod | Evet |

### 10.9 Üniversite sunumunda anlatılması önerilenler
1. **8 tablolu ER modeli.** İki many-to-many yapı: `Journey_Tasks` ara tablosu ve kendine bağlı `Task_Dependencies`.
2. **`usp_Journey_CreateWithTasks`.** Transaction, `XACT_ABORT` ve `TRY/CATCH`: yolculuk ve görevleri ya birlikte oluşur ya hiç oluşmaz.
3. **`trg_JourneyTasks_ValidatePrerequisites`.** 51001 ile ön koşul kilidi ve 0003 ile gelen "uygun olmayan ön koşul" iyileştirmesi.
4. **`trg_JourneyTasks_CompletionTimestamp`.** `UPDATE()` ile özyineleme koruması.
5. **Cursor procedure'ü.** `LOCAL FAST_FORWARD` seçimi ve alternatifi (`ROW_NUMBER`).
6. **`SCOPE_IDENTITY()` ile `@@IDENTITY` farkı.** `04_verify.sql`'deki yan yana gösterim; trigger'lı tablolarda neden `SCOPE_IDENTITY` seçildiği.
7. **4 index.** Hangi sorguyu hızlandırdıkları; 0005 ölçümü (418 → 36 logical read), "önce ölç, sonra index" yaklaşımına örnek.
8. **Güvenlik (ek değer, ödev dışı).**
   - INSTEAD OF trigger ile değiştirilemez audit;
   - `UPDLOCK + HOLDLOCK` ile kayıpsız sayaç;
   - tek UPDATE ile tek kullanımlık token.
9. **Doğrulama kültürü.** `04_verify.sql`, rollback edilen testler, CI'da tek kullanımlık SQL Server, yedek ve restore testi.

---

## Ek A: Bu raporda kullanılan doğrulama sorguları
Hepsi salt okunur; `FirstSteps_Dev` üzerinde Windows authentication ile, 2026-11-12'de çalıştırıldı:
- **Sunucu ve veritabanı:** `sys.databases`, `sys.database_files`, `sys.configurations`, `SERVERPROPERTY(...)`.
- **Tablolar ve kolonlar:** `sys.tables` + `sys.partitions` (kayıt sayıları), `sys.columns` + `sys.default_constraints`.
- **Constraint'ler:** `sys.key_constraints`, `sys.foreign_keys` + `sys.foreign_key_columns`, `sys.check_constraints`.
- **Index'ler:** `sys.indexes` + `sys.index_columns`.
- **Modüller:** `sys.triggers` + `sys.trigger_events`, `sys.objects`, `sys.parameters`, `sys.sql_modules`.
- **Yetkiler:** `sys.database_principals`, `sys.database_role_members`, `sys.database_permissions`.
- **Veri:** yalnızca gruplanmış sayımlar (rol, durum, program, dil) ve tutarlılık kontrolleri. Kişisel veri okunmadı veya raporlanmadı.

## Ek B: Bu raporun dayandığı test kanıtları (önceki çalıştırmalar)

| Test | Son sonuç | Yer |
|---|---|---|
| `database/local/04_verify.sql` | 12/12 PASS (Dev ve Test) | `docs/testing.md` |
| `database/tests/0006_verify.sql` | 11/11 PASS (Dev ve Test) | `docs/database.md` |
| `database/tests/0006_idempotency.sql` | 9/9 PASS | `docs/database.md` |
| `npm run test:db` (SQL ↔ TS parity) | 19/19 | `docs/testing.md` |
| `scripts/verify-0006-security.mjs` (uygulama login'i) | 16/16 | `docs/testing.md` |
| E2E (Playwright, `FirstSteps_Test`) | 50 geçti, 0 başarısız, 2 isteğe bağlı atlandı (iki tam çalıştırma) | `docs/testing.md` |
| CI (`check`, `database`), commit `a548c27` | İkisi de başarılı | GitHub Actions |
