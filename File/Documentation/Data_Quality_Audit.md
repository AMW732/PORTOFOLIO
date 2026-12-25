## Data Profiling
Tahap ini bertujuan memahami karakteristik awal dataset sebelum memeriksa kualitasnya
### Menentukan Tabel dan Kolom yang Digunakan
- ad_spend (campaign_id, spend_idr, conversions, spend_date)
- campaigns (campaign_id, channel, actual_spend_idr)
- leads (lead_id, campaign_id, acquisition_channel, created_date)
- conversions (lead_id, campaign_id, revenue_idr, conversion_date)

### Menghitung Jumlah Baris setiap Tabel
```sql
select 'ad_spend' as tabel, count(*) as jumlah_baris from ad_spend
union all select 'conversions', count(*) from conversions
union all select 'leads', count(*) from leads
union all select 'campaigns', count(*) from campaigns;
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
### Uji Nilai yang tidak Cocok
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
### Temuan Audit Kualitas Data
Jumlah baris setiap tabel yaitu sebagai berikut:
| Nama Tabel | Jumlah Baris |
|---|---:|
| ad_spend | 3.000 |
| conversions | 400 |
| leads | 2.500 |
| campaigns | 500 |

Nilai hilang ditemukan pada dua tabel, dengan rincian sebagai berikut:
| Tabel | Nama Kolom | Total Nilai Hilang | Persentase |
|---|---|---:|---:|
| ad_spend | conversions | 313 | ~10 % |
| leads | acquisition_channel | 510 | ~20 % |

Nilai yang tidak cocok
| Relasi Antartabel | Jumlah Orphan Records |
|---|---:|
| `ad_spend.campaign_id` → `campaigns.campaign_id` | 0 |
| `conversions.campaign_id` → `campaigns.campaign_id` | 0 |
| `leads.campaign_id` → `campaigns.campaign_id` | 0 |
| `conversions.lead_id` → `leads.lead_id` | 15 |

Temuan audit lainya yaitu sebagai berikut:
| Aspek Kualitas Data | Temuan Audit | Status |
|---|---|---|
| Data Duplikat | Tidak ditemukan ID yang terduplikasi pada tabel yang diperiksa. | Lulus |
| Konsistensi Format Tanggal | Format tanggal pada seluruh tabel yang diperiksa sudah konsisten. | Lulus |
| Validitas Data | Tidak ditemukan nilai yang melanggar aturan validitas data yang diterapkan. | Lulus |


## Baseline Nilai ROAD dan CPL dari Data Mentah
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
Inkonsistensi penulisan channel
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

Nilai Null atau Kosong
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

Orphane
```sql
create view conversions_clean as 
select nullif (lower(trim(c.campaign_id)),'') as campaign_id,
c.revenue_idr, case when l.lead_id is null then 1 else 0 end as orphane
from conversions c
left join leads_clean l on lower(trim(c.lead_id)) = l.lead_id;
```
