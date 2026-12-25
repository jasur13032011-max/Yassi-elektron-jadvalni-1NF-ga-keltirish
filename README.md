# Yassi-elektron-jadvalni-1NF-ga-keltirish
Yassi jadvalni **Birinchi normal forma (1NF)** ga keltirish uchun har bir katakda faqat **bitta atomik qiymat** saqlanishi, takrorlanuvchi ro'yxatlar (`mahsulot_1`, `mahsulot_2` yoki vergulli matnlar) olib tashlanishi va har bir qator **PRIMARY KEY** orqali noyob aniqlanishi kerak.

### 1. Asl (normallashtirilmagan) jadval va namuna ma'lumotlar

Quyidagi SQL kodi muammoni qayta tiklaydi: mahsulotlar bitta `TEXT` ustunda vergul bilan birlashtirilgan, mijoz telefoni har qatorda takrorlanadi va jadvalda birlamchi kalit (`PRIMARY KEY`) yo'q.

```sql
CREATE TABLE savdolar_yassi (
    savdo_id INT,
    mijoz_ism TEXT,
    mijoz_telefon TEXT,
    sana DATE,
    mahsulotlar TEXT
);

INSERT INTO savdolar_yassi (savdo_id, mijoz_ism, mijoz_telefon, sana, mahsulotlar) VALUES
(101, 'Azizbek', '+998901112233', '2026-12-20', 'iPhone 15, Chexol, Zaryadlagich'),
(102, 'Malika', '+998904445566', '2026-12-21', 'Zaryadlagich, Quloqchin'),
(103, 'Azizbek', '+998901112233', '2026-12-22', 'Chexol'),
(104, 'Jasur', '+998907778899', '2026-12-23', 'Tezkor Zaryadlagich, Kabel');

```

---

### 2. 1NF ko'rinishidagi jadval va ma'lumotlar

Endi har bir mahsulot alohida qatorda turadi, `miqdor` alohida ustunga ajratilgan va `(savdo_id, mahsulot_nomi)` juftligi `PRIMARY KEY` sifatida belgilangan.

```sql
CREATE TABLE savdolar_1nf (
    savdo_id INT NOT NULL,
    mijoz_ism TEXT NOT NULL,
    mijoz_telefon TEXT NOT NULL,
    sana DATE NOT NULL,
    mahsulot_nomi TEXT NOT NULL,
    miqdor INT NOT NULL CHECK (miqdor > 0),
    PRIMARY KEY (savdo_id, mahsulot_nomi)
);

INSERT INTO savdolar_1nf (savdo_id, mijoz_ism, mijoz_telefon, sana, mahsulot_nomi, miqdor) VALUES
(101, 'Azizbek', '+998901112233', '2026-12-20', 'iPhone 15', 1),
(101, 'Azizbek', '+998901112233', '2026-12-20', 'Chexol', 1),
(101, 'Azizbek', '+998901112233', '2026-12-20', 'Zaryadlagich', 1),
(102, 'Malika', '+998904445566', '2026-12-21', 'Zaryadlagich', 2),
(102, 'Malika', '+998904445566', '2026-12-21', 'Quloqchin', 1),
(103, 'Azizbek', '+998901112233', '2026-12-22', 'Chexol', 1),
(104, 'Jasur', '+998907778899', '2026-12-23', 'Tezkor Zaryadlagich', 1),
(104, 'Jasur', '+998907778899', '2026-12-23', 'Kabel', 1);

```

---

### 3. Aniq `SUM` so'rovi va anomaliyalar tahlili

```sql
-- 1NF afzalligi: mahsulot nomi aniq ustunda turadi va miqdor to'g'ridan-to'g'ri SUM() bilan qo'shiladi.
-- Eski yassi jadvaldagi LIKE '%Zaryadlagich%' esa:
--   1) 'Tezkor Zaryadlagich' kabi boshqa mahsulotlarni ham qo'shib yuboradi;
--   2) harf registridagi farqlar ('zaryadlagich') yoki qo'shimcha bo'shliqlarda xato beradi;
--   3) bitta savdoda 2 ta zaryadlagich olinganini miqdor ustunisiz aniq hisoblay olmaydi.
SELECT COALESCE(SUM(miqdor), 0) AS jami_zaryadlagich_soni
FROM savdolar_1nf
WHERE mahsulot_nomi = 'Zaryadlagich';

-- Qaysi INSERT / UPDATE / DELETE anomaliyalari yo'qoladi:
-- * INSERT anomaliyasi: yangi mahsulotni alohida qator sifatida qo'shish matnni qo'lda zanjirlab ulash zaruratisiz sodda bajariladi (to'liq 2NF/3NF esa mahsulot va mijoz jadvallarini ham ajratadi).
-- * UPDATE anomaliyasi: bitta mahsulotning nomi yoki miqdori o'zgarganda butun vergulli satrni qayta yozish o'rniga faqat shu qator yangilanadi; shuningdek, PRIMARY KEY dublikat yozuvlarni bloklaydi.
-- * DELETE anomaliyasi: bitta mahsulotni savdodan o'chirganda qo'shni mahsulot matnining vergul yoki bo'shliqlarini buzib qo'yish xavfi yo'qoladi.

```
`savdolar_1nf` jadvalini **2NF** (Ikkinchi normal forma) va **3NF** (Uchinchi normal forma) ga bosqichma-bosqich keltirish jarayoni funksional bog'liqliklarni ajratish orqali amalga oshiriladi.

### 1-bosqich: Ikkinchi normal forma (2NF)

**Qoida:** Jadval 1NF da bo'lishi va kalit bo'lmagan barcha ustunlar murakkab birlamchi kalitning (`(savdo_id, mahsulot_nomi)`) **to'liq** o'ziga bog'liq bo'lishi kerak (qisman bog'liqlik bo'lmasligi lozim).

**Muammo:** `savdolar_1nf` jadvalida `mijoz_ism`, `mijoz_telefon` va `sana` ustunlari faqat `savdo_id` ga bog'liq, `mahsulot_nomi` ga aloqasi yo'q. Shu sababli bir xil savdo ichida har bir mahsulot qatorida mijoz ma'lumotlari takrorlanmoqda.

**Yechim:** Savdo ma'lumotlarini alohida `savdolar` jadvaliga, mahsulotlar ro'yxatini esa `savdo_tarkibi` jadvaliga ajratamiz:

```sql
-- 1. Savdo umumiy ma'lumotlari jadvali
CREATE TABLE savdolar_2nf (
    savdo_id INT PRIMARY KEY,
    mijoz_ism TEXT NOT NULL,
    mijoz_telefon TEXT NOT NULL,
    sana DATE NOT NULL
);

-- 2. Har bir savdodagi mahsulotlar jadvali
CREATE TABLE savdo_tarkibi_2nf (
    savdo_id INT NOT NULL,
    mahsulot_nomi TEXT NOT NULL,
    miqdor INT NOT NULL CHECK (miqdor > 0),
    PRIMARY KEY (savdo_id, mahsulot_nomi),
    FOREIGN KEY (savdo_id) REFERENCES savdolar_2nf(savdo_id)
);

```

---

### 2-bosqich: Uchinchi normal forma (3NF)

**Qoida:** Jadval 2NF da bo'lishi va kalit bo'lmagan ustunlar orasida **tranzitiv bog'liqlik** (bir kalit bo'lmagan ustunning boshqa kalit bo'lmagan ustunga bog'liqligi) bo'lmasligi kerak.

**Muammo:** `savdolar_2nf` jadvalida `mijoz_ism` va `mijoz_telefon` ustunlari `savdo_id` ga emas, balki bevosita **mijozning o'ziga** bog'liq (`savdo_id -> mijoz -> mijoz_telefon`). Masalan, Azizbek 10 marta xarid qilsa, uning telefoni 10 marta takrorlanadi va raqamini o'zgartirish uchun barcha qatorlarni tahrirlash kerak bo'ladi. Shuningdek, mahsulotlarni ham alohida katalog jadvaliga olish matnli dublikatlarning oldini oladi.

**Yechim:** `mijozlar` va `mahsulotlar` uchun mustaqil jadvallar yaratib, ularni tashqi kalit (`FOREIGN KEY`) orqali bog'laymiz:

```sql
-- 1. Mijozlar jadvali (tranzitiv bog'liqlik bartaraf etildi)
CREATE TABLE mijozlar (
    mijoz_id INT PRIMARY KEY,
    ism TEXT NOT NULL,
    telefon TEXT UNIQUE NOT NULL
);

-- 2. Mahsulotlar katalogi jadvali
CREATE TABLE mahsulotlar (
    mahsulot_id INT PRIMARY KEY,
    nomi TEXT UNIQUE NOT NULL
);

-- 3. Savdolar jadvali (faqat savdoga oid ma'lumotlar)
CREATE TABLE savdolar (
    savdo_id INT PRIMARY KEY,
    mijoz_id INT NOT NULL,
    sana DATE NOT NULL,
    FOREIGN KEY (mijoz_id) REFERENCES mijozlar(mijoz_id)
);

-- 4. Savdo tarkibi jadvali
CREATE TABLE savdo_tarkibi (
    savdo_id INT NOT NULL,
    mahsulot_id INT NOT NULL,
    miqdor INT NOT NULL CHECK (miqdor > 0),
    PRIMARY KEY (savdo_id, mahsulot_id),
    FOREIGN KEY (savdo_id) REFERENCES savdolar(savdo_id),
    FOREIGN KEY (mahsulot_id) REFERENCES mahsulotlar(mahsulot_id)
);

```

---

### Xulosa jadvali

| Normal forma | Yo'qotilgan muammo | Natija |
| --- | --- | --- |
| **1NF** | Vergul bilan ajratilgan ro'yxatlar | Har bir katakda bitta atomik qiymat va `PRIMARY KEY` |
| **2NF** | Qisman bog'liqlik (`savdo_id` ga bog'liq ustunlar) | `savdolar` va `savdo_tarkibi` jadvallari ajratildi |
| **3NF** | Tranzitiv bog'liqlik (`mijoz` ma'lumotlari takrorlanishi) | `mijozlar` va `mahsulotlar` alohida jadvallarga olindi |
1NF, 2NF va 3NF normal formalari bo'yicha 4 savoldan iborat amaliy test tayyorladim. Test savollari atomik qiymatlar, qisman bog'liqlik va tranzitiv bog'liqlikni aniqlash ko'nikmalarini qamrab oladi. Qiyinlik darajasini yoki mavzu yo'nalishini istalgan vaqtda o'zgartirishni so'rashingiz mumkin.
https://share.gemini.google/lVQpsq2j7KuO
