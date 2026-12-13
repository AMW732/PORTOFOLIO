## Data Profiling
Tahap ini bertujuan memahami karakteristik awal dataset sebelum memeriksa kualitasnya
### Menentukan Tabel dan Kolom yang Digunakan
- ad_spend (campaign_id, spend_idr, conversions, spend_date)
- leads (lead_id, campaign_id, acquisition_channel, created_date)
- conversions (lead_id, campaign_id, revenue_idr, conversion_date)

### Menghitung Jumlah Baris setiap Tabel
```sql
select 'ad_spend' as tabel, count(*) as jumlah_baris from ad_spend
union all select 'conversions', count(*) from conversions
union all select 'leads', count(*) from leads
union all select 'campaigns', count(*) from campaigns;
```
### Pemeriksaan missing values
Missing values adalah nilai yang kosong atau tidak tersedia pada suatu kolom. Dalam SQLite, nilai kosong dapat berupa NULL atau teks kosong ''
```sql
select count (*) as jumlah_baris,
sum (case when campaign_id is null or trim(campaign_id) = '' then 1 end) as campaign_id_kosong,
sum (case when spend_date is null or trim(spend_date) = '' then 1 end) as spend_date_kosong,
sum (case when conversions is null or trim(conversions) = '' then 1 end) as conversions_kosong,
sum (case when spend_idr is null or trim(spend_idr) = '' then 1 end) as spend_idr_kosong
from ad_spend;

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

### Pemeriksaan Validitas Data
Nilai biaya iklan tidak boleh negatif
```sql
select 'spend idr' as tabel, sum (case when spend_idr <= 0 then 1 else 0 end) as spend_tidak_wajar
from ad_spend;
```
Click tidak boleh lebih besar daripada impressions
```sql
select *
from ad_spend
where clicks > impressions;
```
