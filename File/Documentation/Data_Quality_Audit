## Data Profiling
Tahap ini bertujuan memahami karakteristik awal dataset sebelum memeriksa kualitasnya
### Menentukan Tabel dan Kolom yang Digunakan
ad_spend (campaign_id, spend_idr, conversions, spend_date)
leads (lead_id, campaign_id, acquisition_channel, created_date)
conversions (lead_id, campaign_id, revenue_idr, conversion_date)

### Menghitung Jumlah Baris setiap Tabel
```sql
select 'ad_spend' as tabel, count(*) as jumlah_baris from ad_spend
union all select 'conversions', count(*) from conversions
union all select 'leads', count(*) from leads
union all select 'campaigns', count(*) from campaigns;
```
