## Dataset
| Tabel | Kolom yang Digunakan |
|---|---|
| ad_spend | campaign_id, spend_idr, conversions, spend_date |
| campaigns | campaign_id, channel, actual_spend_idr |
| leads | lead_id, campaign_id, acquisition_channel, created_date |
| conversions | lead_id, campaign_id, revenue_idr, conversion_date |

Sumber dataset : https://ngulikdata.com/datasets/kreanara 

## Data Profiling
Tahap ini bertujuan memahami karakteristik awal dataset sebelum memeriksa kualitasnya

### Menghitung Jumlah Baris setiap Tabel
```sql
select 'ad_spend' as tabel, count(*) as jumlah_baris from ad_spend
union all select 'conversions', count(*) from conversions
union all select 'leads', count(*) from leads
union all select 'campaigns', count(*) from campaigns;
```
### Pemeriksaan Nilai Duplikat
```sql
select 'ad_spend' as tabel, spend_id, count (*) as jumlah
from ad_spend
group by spend_id
having count (*) >1

union all select 'campaigns', campaign_id, count (*)
from campaigns
group by campaign_id
having count (*) >1

union all select 'conversions', conv_id, count (*)
from conversions
group by conv_id
having count (*) >1

union all select 'leads', lead_id, count (*)
from leads
group by lead_id
having count (*) >1
```

### Pemeriksaan missing values (NULL atau teks kosong '')
```sql
select count (*) as jumlah_baris,
sum (case when campaign_id is null or trim(campaign_id) = '' then 1 end) as campaign_id_kosong,
sum (case when spend_date is null or trim(spend_date) = '' then 1 end) as spend_date_kosong,
sum (case when conversions is null or trim(conversions) = '' then 1 end) as conversions_kosong,
sum (case when spend_idr is null or trim(spend_idr) = '' then 1 end) as spend_idr_kosong
from ad_spend;

select count (*) as jumlah_baris,
sum (case when campaign_id is null or trim(campaign_id) = '' then 1 end) as campaign_id_kosong,
sum (case when channel is null or trim(channel) = '' then 1 end) as channel_kosong,
sum (case when actual_spend_idr is null or trim(actual_spend_idr) = '' then 1 end) as actual_spend_kosong
from campaigns;

select count (*) as jumlah_baris,
sum (case when lead_id is null or trim(lead_id) = '' then 1 end) as lead_id_kosong,
sum (case when campaign_id is null or trim(campaign_id) = '' then 1 end) as campaign_id_kosong,
sum (case when conversion_date is null or trim(conversion_date) = '' then 1 end) as conversion_date_kosong,
sum (case when revenue_idr is null or trim(revenue_idr) = '' then 1 end) as revenue_idr_kosong
from conversions;

select count (*) as jumlah_baris,
sum (case when lead_id is null or trim(lead_id) = '' then 1 end) as lead_id_kosong,
sum (case when campaign_id is null or trim(campaign_id) = '' then 1 end) as campaign_id_kosong,
sum (case when created_date is null or trim(created_date) = '' then 1 end) as created_date_kosong,
sum (case when acquisition_channel is null or trim(acquisition_channel) = '' then 1 end) as channel_kosong
from leads;
```

### Pemeriksaan Format Channel
```sql
select 'campaigns.channel' as kolom,
       count(distinct channel) as nilai_unik_mentah,
       count(distinct lower(trim(channel))) as nilai_unik_dirapikan
from campaigns
union all
select 'leads.acquisition_channel',
       count(distinct acquisition_channel),
       count(distinct lower(trim(acquisition_channel)))
from leads;

select channel, COUNT(*) as n
from campaigns
group by channel
order by lower(trim(channel)), n desc;
```

### Pemeriksaan Format Tanggal
```sql
select 'spend_date' as tabel, length (spend_date) as panjang, count (*) as jumlah
from ad_spend
group by length (spend_date)

union all select 'conversion_date' as tabel, length (conversion_date) as panjang, count (*) as jumlah
from conversions
group by length (conversion_date)

union all select 'created_date' as tabel, length (created_date) as panjang, count (*) as jumlah
from leads
group by length (created_date);
```
### Uji Relasi Antartabel untuk Mencari Nilai yang tidak Cocok
```sql
select 'ad_spend.campaign_id->campaigns' as hubungan,
sum (case when not exists (select 1 from campaigns c where c.campaign_id = ad.campaign_id) then 1 else 0 end) as tidak_cocok
from ad_spend ad

union all select 'conversions.campaign_id->campaigns',
sum (case when not exists (select 1 from campaigns c where c.campaign_id = cv.campaign_id) then 1 else 0 end)
from conversions cv

union all select 'leads.campaign_id->campaigns',
sum (case when not exists (select 1 from campaigns c where c.campaign_id = l.campaign_id) then 1 else 0 end) 
from leads l

union all select 'conversions.lead_id->leads',
sum (case when not exists (select 1 from leads l where l.lead_id = cv.lead_id) then 1 else 0 end)
from conversions cv;
```

### Pemeriksaan Validitas Data
Nilai biaya iklan tidak boleh negatif
```sql
select 'spend idr' as tabel, sum (case when spend_idr <= 0 then 1 else 0 end) as spend_tidak_wajar
from ad_spend
union all select 'actual_spend_idr', sum (case when actual_spend_idr <= 0 then 1 else 0 end) as actual_spend_tidak_wajar
from campaigns;
```
Click tidak boleh lebih besar daripada impressions
```sql
select *
from ad_spend
where clicks > impressions;
```
### Hasil Profiling
Jumlah baris setiap tabel yaitu sebagai berikut:
| Nama Tabel | Jumlah Baris |
|---|---:|
| ad_spend | 3.000 |
| conversions | 400 |
| leads | 2.500 |
| campaigns | 500 |

| Aspek Kualitas Data | Temuan Audit | Status |
|---|---|---|
| Data Duplikat | Tidak ditemukan ID yang terduplikasi pada tabel yang diperiksa. | Lulus |
| Missing Value | Ditemukan missing value pada 2 tabel ad_spend.conversions dan leads.acquisition_channel | Cacat |
| Konsistensi Format Channel | Inkonsisten nama channel di tabel campaigns.channel | Cacat |
| Konsistensi Format Tanggal | Format tanggal pada seluruh tabel yang diperiksa sudah konsisten. | Lulus |
| Relasi Antartabel | 15 record tidak cocok pada relasi tabel conversion.lead_id ke Leads | Cacat | |
| Validitas Data | Tidak ditemukan nilai yang melanggar aturan validitas data yang diterapkan. | Lulus |

### Deteksi 4 Cacat Data
| Cacat | Lokasi | Baris terdampak | Persentase |
|---|---|---:|---:|
| Missing Value (conversions) | `ad_spend.conversions` | 313 dari 3.000 | 10,43% |
| Missing Value (Channel) | `leads.acquisition_channel` | 510 dari 2.500 | 20,40% |
| Nama channel Inkonsisten | `campaigns.channel` | 83 dari 500 | 16,60% |
| Relasi Antartabel (Orphaned Conversions) | `conversions.lead_id` tidak ada di `leads` | 15 dari 400 | 3,75% |


## Baseline Nilai ROAS dan CPL dari Data Mentah
```sql
select 'ROAS' as metrik, 
round((select sum (revenue_idr) from conversions) * 1.0 / (select sum(spend_idr) from ad_spend),3) as nilai
union all select 'CPL', 
round((select sum (spend_idr) from ad_spend) * 1.0 / (select count (lead_id) from leads),0) as cpl;
```
| **ROAS** | **CPL** |
|---|---|
| 0,247 | 3.131.850 |

## Perbaikan Data Mentah
Untuk Cacat Inkonsistensi Penulisan Channel
Delapan penulisan ditemukan untuk enam channel. Hal ini karena Instagram ditulis dalam tiga bentuk:
| Penulisan | Jumlah |
|---|---:|
| `Instagram` | 116 |
| `IG` | 53 |
| `instagram` | 30 |

maka perbaikanya yaitu:
```sql 
create table channel_map (
raw_channel text primary key,
std_channel text
);

insert or ignore into channel_map values
 ('instagram','Instagram'), ('ig','Instagram'),
  ('facebook','Facebook'),   ('google','Google'),
  ('youtube','YouTube'),     ('tiktok','TikTok'),
  ('linkedin','LinkedIn'),   ('email','Email'),
  ('website','Website');
  ```

Untuk Cacat Missing Value (Nilai Null atau Kosong)
```sql
create view leads_clean as 
select nullif (lower(trim(lead_id)),'') as lead_id,
       nullif (lower(trim(campaign_id)),'') as campaign_id,
       coalesce (m.std_channel,'Unknown') as channel
from leads l 
left join channel_map m on lower(trim(l.acquisition_channel)) = m.raw_channel;

create view campaigns_clean as 
select lower(trim(c.campaign_id)) as campaign_id,
coalesce (m.std_channel,'Unmapped') as channel
from campaigns c 
left join channel_map m on lower(trim(c.channel)) = m.raw_channel;


create view ad_spend_clean as 
select nullif(lower(trim(campaign_id)),'') as campaign_id,
spend_idr
from ad_spend where spend_idr > 0;
```

Untuk Cacat Relasi Antartabel (Orphaned Conversions)
```sql
create view conversions_clean as 
select nullif (lower(trim(c.campaign_id)),'') as campaign_id,
c.revenue_idr, case when l.lead_id is null then 1 else 0 end as orphane
from conversions c
left join leads_clean l on lower(trim(c.lead_id)) = l.lead_id;
```
## Menghitung Ulang untuk setiap KPI 
```sql
select 'rev_mentah' as tabel, sum(revenue_idr) as nilai from conversions
union all select 'rev_bersih', sum(revenue_idr) from conversions_clean where orphane = 0 and revenue_idr >0;
     
 with rev_ok as (
                 select sum (revenue_idr) as revenue_akhir from conversions_clean where orphane = 0 and revenue_idr >0),
      spend_ok as (
                   select sum (spend_idr) as spend_akhir from ad_spend_clean where spend_idr > 0),
      leads_ok as (
                   select count (distinct upper(trim(lead_id))) as n from leads where nullif (upper(trim(lead_id)),'') is not null)
 select 'total_revenue' as KPI, 
        (select sum(revenue_idr) from conversions) as sebelum,
        (select (revenue_akhir) from rev_ok) as setelah
 union all select 'total_spend',
        (select sum (spend_idr) from ad_spend),
        (select spend_akhir from spend_ok)
 union all select 'ROAS', round(1.0 * (select sum (revenue_idr) from conversions) / (select sum (spend_idr) from ad_spend),4),
                          round(1.0 * (select revenue_akhir from rev_ok) / (select spend_akhir from spend_ok),4)
 union all select 'CPL',  round(1.0 * (select sum (spend_idr) from ad_spend) / (select count (distinct lead_id) from leads),0),
                          round(1.0 * (select spend_akhir from spend_ok) / (select n from leads_ok),0);
 ```
 Hasil perhitungan ulang yaitu sebagai berikut:
 | KPI           | Sebelum      | Sesudah     |
|---------------|-------------:|------------:|
| Total Revenue | 1,935,943,623 | 1,876,927,720 |
| Total Spend   | 7,829,625,722 | 7,829,625,722 |
| ROAS          | 0.2473        | 0.2397        |
| CPL           | 3,131,850     | 3,131,850     |

## Mengukur Trust Score dari tiap KPI
Aturan yang dibuat:
- Trust score = 100 x (1 - %cacat terkait), dikalikan antar cacat.
- Total Spend   : DQ-01 (channel inkonsisten)
- Total Revenue : DQ-01, DQ-04 (orphaned conversions)
- ROAS          : DQ-01, DQ-04
- CPL           : DQ-01, DQ-03 (channel lead kosong)
- Status: >=90 Reliable, 70-89 Use with caution, <70 Do not use
```sql
with channel_inkonsisten as (
      select 1.0 * sum (case when c.channel <> m.std_channel or m.std_channel is null then 1 else 0 end) / count (*) as cacat_1
      from campaigns c 
      left join channel_map m on lower(trim(c.channel)) = m.raw_channel),
 channel_lead_kosong as (
      select 1.0 * sum (case when nullif(trim(acquisition_channel),'') is null then 1 else 0 end) / count (*) as cacat_2
      from leads),
 orphaned as (
      select 1.0 * sum (case when not exists (select 1 from leads l where l.lead_id = c.lead_id) then 1 else 0 end) / count (*) as cacat_3
      from conversions c)
 select 'Total_Spend' as KPI, round (100.0 * (1-cacat_1),2) as Trust_Score, case 
      when 100.0 * (1-cacat_1) >= 90 then 'Reliabel'
      when 100.0 * (1-cacat_1) >= 70 then 'Use With Caution'
      else 'Do not use'
      end as keterangan
      from channel_inkonsisten
 union all select 'Total_Revenue', round (100.0 * (1-cacat_1) * (1-cacat_3),2), case 
     when 100.0 * (1-cacat_1) * (1-cacat_3) >= 90 then 'Reliabel'
     when 100.0 * (1-cacat_1) * (1-cacat_3) >= 70 then 'Use With Caution'
     else 'Do not use'
     end as keterangan
     from orphaned, channel_inkonsisten
 union all select 'ROAS', round (100.0 * (1-cacat_1) * (1-cacat_3),2), case 
     when 100.0 * (1-cacat_1) * (1-cacat_3) >= 90 then 'Reliabel'
     when 100.0 * (1-cacat_1) * (1-cacat_3) >= 70 then 'Use With Caution'
     else 'Do not use'
     end as keterangan
     from orphaned, channel_inkonsisten
 union all select 'CPL', round (100.0 * (1-cacat_1) * (1-cacat_2),2), case 
     when 100.0 * (1-cacat_1) * (1-cacat_2) >= 90 then 'Reliabel'
     when 100.0 * (1-cacat_1) * (1-cacat_2) >= 70 then 'Use With Caution'
     else 'Do not use'
     end as keterangan
     from channel_lead_kosong, channel_inkonsisten;
 ```
Hasil:
 | KPI           | Trust Score | Keterangan      |
|---------------|------------:|-----------------|
| Total Spend   | 83.40       | Use With Caution |
| Total Revenue | 80.27       | Use With Caution |
| ROAS          | 80.27       | Use With Caution |
| CPL           | 66.39       | Do Not Use       |
