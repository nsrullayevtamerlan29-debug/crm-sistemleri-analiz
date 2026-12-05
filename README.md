<h1 align="center">VOT GRAFT · CRM sistemlərinin analizi və konsept dizaynı</h1>

<p align="center"><b>13 CRM tipinin müqayisə matrisi · 16 CRM paneli konsepti · interaktiv pipeline demosu</b><br>
Tamerlan Nəsrullayev və VOT Agency komandası · Şəki & Bakı</p>

<p align="center"><img src="vizuallar/09-vahid-crm-komanda-merkezi.jpg" width="900" alt="VOT GRAFT vahid CRM komanda mərkəzi"></p>

---

## Biz nə edirik?
**VOT Agency** olaraq komandamla biznes sahiblərinin gündəlik işini asanlaşdıran **rəqəmsal sistemlər** hazırlayırıq. CRM bunun ürəyidir: hər müştəri, hər müraciət, hər satış bir yerdə görünür. Heç bir lead itmir, satış komandası nə edəcəyini bilir, sahibkar isə nəticəni real vaxtda görür. Məqsədimiz biznesin daha tez böyüməsidir.

Bu repo həmin işin **analiz və dizayn mərhələsidir**: əvvəl hansı CRM tipinin hansı biznesə uyğun olduğunu araşdırırıq, sonra onun necə görünəcəyini və işləyəcəyini dizayn edirik.

> ℹ️ Vizuallar **konsept dizaynlardır**: Google Gemini ilə yaradılıb. Ekranlardakı adlar və rəqəmlər nümunədir. Aşağıdakı interaktiv demo isə kliklənən prototipdir.

## Analiz matrisi: qısa baxış
[`CRM_Sistemleri_Analiz_Matrisi.xlsx`](CRM_Sistemleri_Analiz_Matrisi.xlsx): hər CRM tipi üçün nə iş gördüyü, əsas modulları, nümunə platformalar və kim üçün olduğu.

| Qrup | CRM tipləri | Nümunə platformalar |
|---|---|---|
| **I. Funksional** | Operativ · Analitik · Kollaborativ | HubSpot, Pipedrive, Zoho, Salesforce Einstein, Bitrix24 |
| **II. Sektor və biznes modeli** | B2B · B2C · Agentlik/xidmət · Əmlak · Səhiyyə · Maliyyə və bank | Salesforce, Zendesk, Klaviyo, GoHighLevel, Monday CRM, Follow Up Boss |
| **III. Arxitektura və miqyas** | Müəssisə/xüsusi · KOB · Hamısı bir yerdə (all-in-one) · Açıq mənbəli | Oracle CX, Pipedrive, Odoo, Zoho One, SuiteCRM, Vtiger |

---

## ▶️ İnteraktiv demo: VOT GRAFT Pipeline Manager
<p align="center"><img src="video/interaktiv-pipeline-demo.gif" width="640" alt="İnteraktiv pipeline demosu"></p>

Sadəcə şəkil yox, **kliklənən prototip**. Lead-lər mərhələlərə görə düzülür (gələn → qiymətləndirilir → kvalifikasiya olunub), hər birinin AI balı var. Mərhələni dəyişəndə və lead mənbəyinə görə filtr edəndə pipeline dəyəri, lead sağlamlığı və kvalifikasiya faizi dərhal yenilənir. Tam video: [`video/interaktiv-pipeline-demo.mov`](video/interaktiv-pipeline-demo.mov) (38 saniyə).

---

## Konsept dizaynlar

### ⚙️ Avtomatlaşdırma: əl işini sistemə vermək
<img src="vizuallar/01-is-axini-avtomatlasdirma.jpg" width="100%" alt="İş axını avtomatlaşdırma">

**İş axını avtomatlaşdırma mühərriki.** Yeni müştəri gəlir, sistem özü salamlama e-poçtu göndərir, 2 gün gözləyir, məktubun açılıb-açılmadığını yoxlayır, CRM-i yeniləyir, zəng tapşırığı yaradır və SMS göndərir. Ekranda aktiv avtomatlaşdırmaların sayı və **qənaət olunan saatlar** görünür. Biznes sahibinin vaxtını ən çox qaytaran hissə budur.

<img src="vizuallar/11-kampaniya-idareetmesi.jpg" width="100%" alt="Kampaniya idarəetməsi">

**Kampaniya idarəetməsi.** Reklamın gəlirliliyi (ROAS), xərc və gəlir, aktiv kampaniyalar, kanallara görə nəticə (SMM, e-poçt, axtarış reklamı) və **avtomatik e-poçt axınları**: salamlama, tərk edilmiş səbət, alışdan sonra.

### 🤝 Satış
<img src="vizuallar/05-satis-pipeline-kanban.jpg" width="100%" alt="Satış pipeline kanban">

**Satış pipeline (kanban).** Bütün sövdələşmələr mərhələlərə görə sütunlarda: prospekt → kvalifikasiya → təqdimat → təklif → danışıq → qazanıldı/itirildi. Ümumi pipeline dəyəri, orta sövdələşmə, bağlanma müddəti və aylıq hədəf.

<img src="vizuallar/15-3d-satis-pipeline.jpg" width="100%" alt="3D satış pipeline">

**3D satış pipeline.** Eyni hunini vizual, cəlbedici formada göstərir, yanında əlaqə idarəetməsi, lead konversiyası, aktiv lead-lər və qazanılmış sövdələşmələr. Müştəriyə təqdimat üçün hazırlanmış variantdır.

<img src="vizuallar/04-satis-komandasi-performansi.jpg" width="100%" alt="Satış komandası performansı">

**Satış komandasının performansı.** Komandanın gəliri, hədəfə çatma, orta sövdələşmə, yeni pipeline, satıcıların reytinqi, zəng/e-poçt/görüş aktivliyi, orta bağlanma müddəti və **komissiya hesablanması**.

<img src="vizuallar/08-lead-idareetmesi.jpg" width="100%" alt="Lead idarəetməsi">

**Lead idarəetməsi.** Gələn və kvalifikasiya olunmuş lead-lər, müştəri qazanma xərci (CAC), lead-lərin hansı kanaldan gəldiyi (sosial media, Google, LinkedIn, e-poçt) və **AI ilə prioritetləşdirmə**: hər lead-in AI balı var, satıcı əvvəl ən "isti"sinə zəng edir.

### 🧭 Rəhbərlik üçün
<img src="vizuallar/07-icraci-crm-paneli.jpg" width="100%" alt="İcraçı CRM paneli">

**İcraçı CRM paneli.** İllik gəlir (hədəfə qarşı), aylıq satış artımı, pipeline dəyəri, aktiv imkanlar, regionlara görə satış, konversiya hunisi, ən yaxşı komandalar və **AI satış tövsiyələri** (itirilmə riski olan müştərilər, əlavə satış imkanları).

<img src="vizuallar/09-vahid-crm-komanda-merkezi.jpg" width="100%" alt="Vahid CRM komanda mərkəzi">

**Vahid CRM komanda mərkəzi.** Rüblük gəlir, aktiv müştərilər, lead konversiyası, pipeline dəyəri, satış hunisi, marketinq analitikası, AI gəlir proqnozu, müştəri seqmentləri və komandanın məhsuldarlığı bir ekranda.

<img src="vizuallar/02-hamisi-bir-yerde-crm.jpg" width="100%" alt="Hamısı bir yerdə CRM">

**Hamısı bir yerdə (all-in-one) CRM.** Satış hədəfləri, HR xülasəsi (işçi sayı, işə qəbul, məzuniyyət istəkləri, işçi məmnuniyyəti) və müştəri icmalı (aktiv müştərilər, saxlama faizi, müştəri məmnuniyyəti). Kiçik və orta biznesin bütün əsas rəqəmləri bir səhifədədir.

### 🤖 AI və analitika
<img src="vizuallar/06-ai-proqnoz-crm.jpg" width="100%" alt="AI proqnoz CRM">

**AI proqnoz CRM.** AI rüb sonu gəliri proqnozlaşdırır, qazanma faizini təxmin edir və risk altında olan sövdələşmələri göstərir. Hər imkanın AI balı var, maşın öyrənməsi növbəti addımı tövsiyə edir (məsələn, "bu müştəri ilə əlaqə dayanıb, yenidən yazın").

<img src="vizuallar/10-analitik-crm.jpg" width="100%" alt="Analitik CRM">

**Analitik CRM (data mining).** Müştəriləri davranışa görə 3D qruplara (klasterlərə) bölür. Alış ehtimalı, müştəri itkisi proqnozu və çarpaz satış imkanları göstərilir. Marketinqin "kimə nə təklif edək?" sualına data ilə cavab verir.

<img src="vizuallar/14-marketinq-atribusiyasi.jpg" width="100%" alt="Marketinq atribusiyası">

**Marketinq atribusiyası.** Hansı reklam kanalı real müştəri gətirir? Facebook və Google reklamlarının xərci, lead dəyəri, ROAS, kanallara görə yeni müştərilər, ən yaxşı kampaniyalar və müştəri qazanma xərci (CAC).

### 💬 Müştəri və komanda
<img src="vizuallar/16-musteri-360.jpg" width="100%" alt="Müştəri 360">

**Müştəri 360°.** Bir müştəri haqqında hər şey bir səhifədə: profil, əlaqə məlumatları, münasibətin gücü, ömürlük dəyər (LTV), bütün ünsiyyət tarixçəsi (WhatsApp, görüş, e-poçt, zəng) və açıq dəstək müraciətləri. Müştəri zəng edəndə işçi hər şeyi dərhal görür.

<img src="vizuallar/12-musteri-destek-sla.jpg" width="100%" alt="Müştəri dəstəyi və SLA">

**Müştəri dəstəyi və SLA.** Orta cavab müddəti, müştəri məmnuniyyəti, çatbotun həll etdiyi sorğuların faizi, prioritetə görə SLA izlənməsi (yüksək/orta/aşağı), bilet sistemi, canlı çat, AI bot aktivliyi və müştəri rəylərinin analizi.

<img src="vizuallar/03-musteri-deyeri-b2c.jpg" width="100%" alt="Müştəri dəyəri B2C">

**Müştəri dəyəri (B2C, e-ticarət).** Müştərinin ömürlük dəyəri (LTV), alış tarixçəsi, tərk edilmiş səbətlər, populyar məhsullar və geri qayıdan müştərilərin faizi. Onlayn mağaza üçündür.

<img src="vizuallar/13-kollaborativ-is-mekani.jpg" width="100%" alt="Kollaborativ iş məkanı">

**Kollaborativ iş məkanı.** Ortaq e-poçt qutusu, komanda çatı (kanallara görə: marketinq, satış, müştəri dəstəyi) və şöbələrarası tapşırıqlar. Satış, marketinq və dəstək eyni müştəri haqqında bir yerdə danışır.

---

## Fayllar
| Fayl / qovluq | Nədir |
|---|---|
| [`CRM_Sistemleri_Analiz_Matrisi.xlsx`](CRM_Sistemleri_Analiz_Matrisi.xlsx) | 13 CRM tipinin analiz matrisi |
| [`video/`](video/) | İnteraktiv pipeline demosu (GIF + tam video) |
| [`vizuallar/`](vizuallar/) | Konsept dizaynlar: veb üçün yüngül JPG |
| [`vizuallar/orijinal/`](vizuallar/orijinal/) | Tam ölçülü PNG-lər |

## Əlaqəli layihələr
- [ERP sistemlərinin analizi](https://github.com/nsrullayevtamerlan29-debug/erp-sistemleri-analiz): 13 ERP tipi, 16 konsept
- [Dashboard tiplərinin analizi](https://github.com/nsrullayevtamerlan29-debug/dashboard-tipleri-analiz): 16 dashboard tipi, 18 konsept, VoT GRAft ERP təqdimatı

## Müəllif və təhsil
**Tamerlan Nəsrullayev**: VOT Agency-nin qurucusu və rəhbəri. Komandası ilə bizneslər üçün rəqəmsal sistemlər, AI avtomatlaşdırma və sosial media həlləri hazırlayır.

| Təhsil | İstiqamət | Dövr |
|---|---|---|
| **ELLIN MMC** | Proqramlaşdırma, Fullstack (Frontend və Backend): HTML/CSS, JavaScript, React, C#/.NET, REST API, SQL | 2026, davam edir |
| **Div Academy** | IT Business Analysis: SDLC, Agile/Scrum, tələblərin toplanması, BPMN, UML, Jira, SQL | 2026, davam edir |
| **Şəki Dövlət Texniki Kolleci** | Nəqliyyat vasitələrinin texniki istismarı | 2022 – 2025 |

**Hakatonlar:** Sənaye 4.0 Hakatonu (4SİM, 2026): [TƏHVİL](https://github.com/nsrullayevtamerlan29-debug/hacaton-senaye), zavod üçün AI növbə təhvili · Openwave Açıq İnnovasiya Proqramı: komanda kapitanı

## Biznesiniz üçün CRM lazımdır?
Komandamla birlikdə satış prosesinizi öyrənir, sizə uyğun CRM tipini seçir və işinizi asanlaşdıran sistemi qururuq.
**Tamerlan Nəsrullayev**, VOT Agency · [LinkedIn](https://www.linkedin.com/in/tamerlan-nesrullayev-7a6707351) · [votagency.info.az](https://www.votagency.info.az) · [GitHub](https://github.com/nsrullayevtamerlan29-debug)
