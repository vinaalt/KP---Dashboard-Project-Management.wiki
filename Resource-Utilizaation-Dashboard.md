## 1. Data yang dibutuhkan
Rancangan Dashboard: "Resource Utilization Dashboard"

### Filter Global:

- Filter Rentang Tanggal (untuk melihat utilisasi dalam periode tertentu)
- Filter Project (jika ada lebih dari satu project)

### Section 1: Ringkasan Utilisasi Mandays per Peran (Role)

Tujuan: Menampilkan perbandingan antara mandays yang dialokasikan (direncanakan) dengan yang telah digunakan (aktual) untuk setiap peran. Data yang Diperlukan:

- Role (cth: Business Analyst, Frontend Developer)
- Total Mandays (Alokasi total)
- Used Mandays (Yang sudah terpakai)
- Remaining Mandays (Sisa)
- Overtime Mandays (Tambahan di luar alokasi)

### Section 2: Distribusi Mandays per Scope of Work (SoW)
    
Tujuan: Melihat SoW mana yang menyerap alokasi mandays paling banyak.

Data yang Diperlukan:
    
- SoW (cth: Simplified Radio & ISR, Server Maintenance)
- Total Mandays per SoW (Jumlah dari semua alokasi tim untuk SoW tersebut)

### Section 3: Beban Kerja Individu (Individual Load)

Tujuan: Mengidentifikasi alokasi mandays untuk setiap anggota tim.
    
Data yang Diperlukan:

- Team Member (cth: Risma, Rifky, Fajar, Vina, Doni)
- Total Mandays per Member (Jumlah mandays yang dialokasikan ke orang tersebut di semua SoW)

## 2.  Rancang Data Structure (Schema)

### Tabel 1: Mandays_Allocation_Role
    
    role_name (VARCHAR, PK) - cth: 'Business Analyst'
    allocated_mandays (INTEGER) - cth: 113
    used_mandays (INTEGER) - cth: 53
    overtime_mandays (INTEGER) - cth: 0
    remaining_mandays (INTEGER) - cth: 60

### Tabel 2: Mandays_Allocation_Person_SoW
   
    sow_name (VARCHAR) - cth: 'Simplified Radio & ISR'
    team_member_name (VARCHAR) - cth: 'Risma'
    allocated_mandays (INTEGER) - cth: 21

### Tabel 3: Overtime_Log
    
    log_date (DATE)
    role_name (VARCHAR)
    overtime_hours (DECIMAL)
    description (TEXT)

## 3.  Query Report
### Query Section 1: Utilisasi Mandays per Peran
   
    SELECT
    role_name,
    allocated_mandays,
    used_mandays,
    remaining_mandays,
    -- Menghitung persentase utilisasi
    (used_mandays / allocated_mandays) \* 100 AS utilization_percentage
    FROM
    Mandays_Allocation_Role;

### Query Section 2: Distribusi Mandays per SoW
   
    SELECT
    sow_name,
    SUM(allocated_mandays) AS total_mandays_per_sow
    FROM
    Mandays_Allocation_Person_SoW
    GROUP BY
    sow_name
    ORDER BY
    total_mandays_per_sow DESC;

### Query Section 3: Beban Kerja Individu
   
    SELECT
    team_member_name,
    SUM(allocated_mandays) AS total_mandays_allocated
    FROM
    Mandays_Allocation_Person_SoW
    GROUP BY
    team_member_name
    ORDER BY
    total_mandays_allocated DESC;

``` ```
