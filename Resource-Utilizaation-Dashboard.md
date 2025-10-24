## 1. Data yang dibutuhkan
Rancangan Dashboard: "Resource Utilization Dashboard"

### Filter Global

* Pilih Project: Sebuah menu dropdown yang akan diisi dengan daftar nama project dari tabel projects.

* Prilaku Default: Jika tidak ada project yang dipilih (saat dashboard pertama kali dibuka), dashboard akan secara otomatis mengambil data untuk 1 project terbaru.

### Section 1: Ringkasan Utilisasi Mandays per Peran (Role)

* Tujuan: Membandingkan total mandays direncanakan (estimated) vs digunakan (actual) untuk setiap peran/jabatan di dalam project tersebut.

* Data: positions.title, SUM(estimated_mandays), SUM(actual_mandays).

### Section 2: Distribusi Mandays per Scope of Work (SoW)
    
* Tujuan: Melihat SoW mana yang paling banyak menyerap mandays di dalam project tersebut.

* Data: sow.name, SUM(estimated_mandays), SUM(actual_mandays).

### Section 3: Beban Kerja Individu (Individual Load)

* Tujuan: Mengidentifikasi alokasi (beban kerja) dan utilisasi (kinerja) untuk setiap anggota tim yang terlibat dalam project tersebut.

* Data: employees.name, positions.title, SUM(estimated_mandays), SUM(actual_mandays).

## 2.  Rancang Data Structure (Schema)

### Tabel 1: projects

Kegunaan: Menyimpan data master untuk semua project. Ini adalah entitas level tertinggi yang akan difilter.
    
| Nama Kolom | Tipe Data    | Keterangan                                             |
| ---------- | ------------ | ------------------------------------------------------ |
| id         | UUID         | Primary Key (PK). ID unik untuk project.               |
| name       | VARCHAR(255) | Nama project.                                          |
| start_date | DATE         | Tanggal mulai project.                                 |
| status     | VARCHAR(50)  | Status project: 'In Progress', 'Completed', 'On Hold'. |
| created_at | TIMESTAMP    | Kapan data project ini dibuat.                         |
| updated_at | TIMESTAMP    | Kapan data ini terakhir diubah.                        |

### Tabel 2: sow

Kegunaan: Menyimpan data master untuk semua kategori pekerjaan (SoW).

| Nama Kolom | Tipe Data    | Keterangan                                  |
| ---------- | ------------ | ------------------------------------------- |
| id         | UUID         | Primary Key (PK). ID unik untuk<br> SoW.    |
| name       | VARCHAR(255) | Nama SoW yang akan tampil di<br> dashboard. |
| created_at | TIMESTAMP    | Kapan data SoW ini dibuat.                  |
| updated_at | TIMESTAMP    | Kapan data ini terakhir diubah.             |


### Tabel 3: positions

Kegunaan: Menyimpan data master untuk semua peran/jabatan. Ini adalah dasar untuk Section 1 (Utilisasi per Peran).

| Nama Kolom | Tipe Data    | Keterangan                                      |
| ---------- | ------------ | ----------------------------------------------- |
| id         | UUID         | Primary Key (PK). ID unik untuk<br> posisi.     |
| title      | VARCHAR(100) | Nama jabatan yang akan tampil di<br> dashboard. |
| created_at | TIMESTAMP    | Kapan data posisi ini dibuat.                   |
| updated_at | TIMESTAMP    | Kapan data ini terakhir diubah.                 |
    
### Tabel 4: employees

Kegunaan: Menyimpan data master untuk semua sumber daya manusia (karyawan).

| Nama Kolom  | Tipe Data    | Keterangan                                                       |
| ----------- | ------------ | ---------------------------------------------------------------- |
| employee_id | VARCHAR(20)  | Primary Key (PK). ID unik karyawan<br> (NIK/NIP).                |
| name        | VARCHAR(100) | Nama karyawan yang akan tampil di<br> dashboard.                 |
| position_id | UUID         | Foreign Key (FK) ke positions.id.<br> Menentukan peran karyawan. |
| is_active   | BOOLEAN      | TRUE = aktif, FALSE =<br> resign/non-aktif.                      |
| created_at  | TIMESTAMP    | Kapan data karyawan ini dibuat.                                  |
| updated_at  | TIMESTAMP    | Kapan data ini terakhir diubah.                                  |

### Tabel 5: tasks

Kegunaan: Menyimpan data master untuk semua item pekerjaan (tugas). Setiap tugas terhubung ke 1 Project dan 1 SoW.

| Nama Kolom | Tipe Data    | Keterangan                                             |
| ---------- | ------------ | ------------------------------------------------------ |
| id         | UUID         | Primary Key (PK). ID unik untuk<br> tugas.             |
| project_id | UUID         | Foreign Key (FK) ke projects.id.                       |
| sow_id     | UUID         | Foreign Key (FK) ke sow.id.                            |
| task_name  | VARCHAR(255) | Nama/deskripsi singkat tugas.                          |
| status     | VARCHAR(50)  | Status tugas: 'To Do', 'In<br> Progress', 'Completed'. |
| created_at | TIMESTAMP    | Kapan data tugas ini dibuat.                           |
| updated_at | TIMESTAMP    | Kapan data ini terakhir diubah.                        |

### Tabel 6: task_assignments

Kegunaan: Ini adalah "tabel penghubung" yang mencatat SIAPA (employee_id) mengerjakan APA (task_id) dan BERAPA LAMA (mandays).

| Nama Kolom        | Tipe Data    | Keterangan                                                                    |
| ----------------- | ------------ | ----------------------------------------------------------------------------- |
| id                | UUID         | Primary Key (PK). ID unik untuk<br> penugasan.                                |
| task_id           | UUID         | Foreign Key (FK) ke tasks.id.                                                 |
| employee_id       | VARCHAR(20)  | Foreign Key (FK) ke<br> employees.employee_id.                                |
| estimated_mandays | DECIMAL(5,2) | Alokasi/Rencana mandays untuk<br> orang ini di tugas ini (Contoh: 5 hari).    |
| actual_mandays    | DECIMAL(5,2) | Realisasi/Penggunaan mandays<br> (Contoh: 3.5 hari). Di-update saat log work. |
| created_at        | TIMESTAMP    | Kapan data penugasan ini dibuat.                                              |
| updated_at        | TIMESTAMP    | Kapan data ini terakhir diubah.                                               |

## 3.  Query Report

Parameter [Selected_Project_ID] adalah UUID yang didapat dari dropdown filter. Jika nilainya NULL, query akan otomatis mencari project terbaru.

Untuk Mengisi Filter Dropdown Query ini mengambil semua project, dengan yang terbaru di paling atas, untuk mengisi pilihan filter Anda.

```sql
    SELECT
    id,
    name
    FROM projects
    WHERE
    status = 'In Progress' -- (Opsional: Hanya tampilkan project aktif)
    ORDER BY
    start_date DESC;
```
### Query Section 1: Ringkasan Utilisasi Mandays per Peran (Role)

Utilisasi Mandays per Peran (Role) Query ini mengambil data peran HANYA untuk project yang dipilih (atau default).

```sql
    SELECT
    p.title AS role_name,
    SUM(ta.estimated_mandays) AS total_estimated_mandays,
    SUM(ta.actual_mandays) AS total_actual_mandays,
    -- Persentase Utilisasi (Aktual / Estimasi)
    CASE
    WHEN SUM(ta.estimated_mandays) > 0 THEN (SUM(ta.actual_mandays) * 100.0 / SUM(ta.estimated_mandays))
    ELSE 0
    END AS utilization_percentage
    FROM
    task_assignments ta
    JOIN employees e ON ta.employee_id = e.employee_id
    JOIN positions p ON e.position_id = p.id
    JOIN tasks t ON ta.task_id = t.id
    WHERE
    t.project_id = COALESCE(
    [Selected_Project_ID], -- Gunakan ID dari filter (contoh: 'a1b2c3d4-...')
    (SELECT id FROM projects ORDER BY start_date DESC LIMIT 1) -- Atau gunakan ID default jika [Selected_Project_ID] IS NULL
    )
    GROUP BY
    p.title
    ORDER BY
    total_estimated_mandays DESC; 
```

### Query Section 2: Distribusi Beban Kerja per Scope of Work (SoW)
Distribusi Beban Kerja per SoW Query ini mengambil data SoW HANYA untuk project yang dipilih (atau default).

```sql
    SELECT
    s.name AS sow_name,
    SUM(ta.estimated_mandays) AS total_estimated_mandays,
    SUM(ta.actual_mandays) AS total_actual_mandays
    FROM
    task_assignments ta
    JOIN tasks t ON ta.task_id = t.id
    JOIN sow s ON t.sow_id = s.id
    WHERE
    t.project_id = COALESCE(
    [Selected_Project_ID],
    (SELECT id FROM projects ORDER BY start_date DESC LIMIT 1)
    )
    GROUP BY
    s.name
    ORDER BY
    total_estimated_mandays DESC;
```

### Query Section 3: Beban Kerja & Utilisasi Individu

Beban Kerja & Utilisasi Individu Query ini mengambil data individu HANYA untuk project yang dipilih (atau default).

```sql
    SELECT
    e.name AS employee_name,
    p.title AS role_name, -- Menampilkan peran untuk konteks
    SUM(ta.estimated_mandays) AS total_estimated_mandays,
    SUM(ta.actual_mandays) AS total_actual_mandays
    FROM
    task_assignments ta
    JOIN employees e ON ta.employee_id = e.employee_id
    JOIN positions p ON e.position_id = p.id
    JOIN tasks t ON ta.task_id = t.id
    WHERE
    t.project_id = COALESCE(
    [Selected_Project_ID],
    (SELECT id FROM projects ORDER BY start_date DESC LIMIT 1)
    )
    GROUP BY
    e.name, p.title
    ORDER BY
    total_estimated_mandays DESC;
```

