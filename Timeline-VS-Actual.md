### Langkah 1: Tentukan Data Apa yang Dibutuhkan

#### A. Rancangan Dashboard: "Timeline vs Actual Dashboard"

**Filter Global:**

- **Filter Project:** Dropdown untuk memilih `projects.name` (default ke project terbaru berdasarkan `start_date`).

#### B. Data yang Diperlukan per Section

**Section 1: Ringkasan Variansi Project (KPI Cards)**

- **Tujuan:** Memberikan gambaran level atas tentang kesehatan jadwal project yang dipilih.

- **Data:**
  
  - Project Planned End Date (Deadline): `projects.end_date`
  
  - Project Actual/Forecasted End Date: `MAX(tasks.actual_end_date)`
  
  - **Project Variance (Days):** Perbedaan hari antara `actual_end` dan `planned_end`.

**Section 2: Timeline per SoW (Gantt Chart)**

- **Tujuan:** Memvisualisasikan perbandingan timeline per SoW. SoW mana yang berkontribusi pada keterlambatan?

- **Data:**
  
  - `sow.name`
  
  - SoW Planned Start: `MIN(tasks.planned_start_date)`
  
  - SoW Planned End: `MAX(tasks.planned_end_date)`
  
  - SoW Actual Start: `MIN(tasks.actual_start_date)`
  
  - SoW Actual End: `MAX(tasks.actual_end_date)`

**Section 3: Detail Variansi Tugas (Tabel)**

- **Tujuan:** Menampilkan daftar tugas yang terlambat atau selesai lebih cepat.

- **Data:**
  
  - `tasks.task_name`
  
  - `sow.name` (untuk konteks)
  
  - `tasks.status`
  
  - `tasks.planned_end_date`
  
  - `tasks.actual_end_date`
  
  - **Variance (Days):** `DATEDIFF(actual_end_date, planned_end_date)` (Perbedaan dalam hari).

### Langkah 2: Rancang Data Structure (Struktur Data)

**1. Tabel: `projects`**

- **Kegunaan:** Menyimpan data master project, termasuk *rencana* tanggal mulai dan selesai project secara keseluruhan.

- **Kolom Penting:**
  
  - `id` (PK)
  
  - `name`
  
  - `start_date` (Ini adalah **Planned Start Date** project)
  
  - `end_date` (Ini adalah **Planned End Date** project)

**2. Tabel: `sow` (Scope of Work)**

- **Kegunaan:** Mengelompokkan tugas-tugas.

- **Kolom Penting:**
  
  - `id` (PK)
  
  - `name`

**3. Tabel: `tasks` (Tabel Paling Penting untuk Modul 4)**

- **Kegunaan:** Menyimpan setiap item pekerjaan. Di sinilah kita akan membandingkan "Planned" vs "Actual".

- **Kolom yang Diperbarui:**

| **Nama Kolom**           | **Tipe Data**  | **Contoh Value**                | **Keterangan**                                                                                        |
| ------------------------ | -------------- | ------------------------------- | ----------------------------------------------------------------------------------------------------- |
| **`id`**                 | `UUID`         | `'d4e5f6a7-...'`                | **Primary Key (PK)**.                                                                                 |
| **`project_id`**         | `UUID`         | `'a1b2c3d4-...'`                | **Foreign Key (FK)** ke `projects.id`.                                                                |
| **`sow_id`**             | `UUID`         | `'b2c3d4e5-...'`                | **Foreign Key (FK)** ke `sow.id`.                                                                     |
| `task_name`              | `VARCHAR(255)` | `'Analisis Kebutuhan Awal ISR'` | Nama tugas.                                                                                           |
| `status`                 | `VARCHAR(50)`  | `'Completed'`                   | Status tugas: 'To Do', 'In Progress', 'Completed'.                                                    |
| **`planned_start_date`** | `DATE`         | `'2024-10-05'`                  | **BARU:** (Sebelumnya `start_date`) Tanggal *rencana* tugas dimulai.                                  |
| **`planned_end_date`**   | `DATE`         | `'2024-10-10'`                  | **BARU:** (Sebelumnya `end_date`) Tanggal *rencana* tugas selesai (Deadline).                         |
| **`actual_start_date`**  | `DATE`         | `'2024-10-06'`                  | **REKOMENDASI BARU:** Tanggal *aktual* tugas *pertama kali* dimulai (saat status jadi 'In Progress'). |
| **`actual_end_date`**    | `DATE`         | `'2024-10-12'`                  | **REKOMENDASI BARU:** Tanggal *aktual* tugas *selesai* (saat status jadi 'Completed').                |
| `created_at`             | `TIMESTAMP`    | ...                             | ...                                                                                                   |
| `updated_at`             | `TIMESTAMP`    | ...                             | ...                                                                                                   |

*(**Catatan:** Mengganti nama `start_date` menjadi `planned_start_date` dan `end_date` menjadi `planned_end_date` membuat tujuannya jauh lebih jelas.)*

### Langkah 3: Buat Query untuk Report

Query ini akan menggunakan parameter `[Selected_Project_ID]` dari filter Anda, dengan logika `COALESCE` untuk default ke project terbaru.

**Query Section 1: Ringkasan Variansi Project (KPI Cards)** Query ini mengambil 1 baris ringkasan untuk project yang dipilih.

SQL

```
SELECT
  p.end_date AS project_planned_end,

  -- Jika semua tugas selesai, ambil tanggal selesai aktual terakhir.
  -- Jika belum, tampilkan NULL (belum selesai).
  CASE
    WHEN COUNT(t.id) = COUNT(t.actual_end_date) THEN MAX(t.actual_end_date)
    ELSE NULL
  END AS project_actual_end,

  -- Menghitung variansi (penyimpangan)
  -- Membandingkan deadline (planned_end) dengan tanggal selesai aktual (atau HARI INI jika belum selesai)
  DATEDIFF(
    COALESCE(MAX(t.actual_end_date), CURDATE()), -- Tanggal aktual, atau HARI INI jika belum selesai
    p.end_date -- Deadline project
  ) AS project_variance_days
FROM
  projects p
  LEFT JOIN tasks t ON p.id = t.project_id
WHERE
  p.id = COALESCE(
    [Selected_Project_ID],
    (SELECT id FROM projects ORDER BY start_date DESC LIMIT 1)
  )
GROUP BY
  p.id, p.name, p.start_date, p.end_date;
```

- `project_variance_days > 0` = Terlambat (misal: +10 hari)

- `project_variance_days <= 0` = Tepat waktu / Lebih cepat (misal: -5 hari)



**Query Section 2: Timeline per SoW (Gantt Chart)** Query ini mengagregasi tanggal mulai dan selesai untuk setiap SoW.

SQL

```
SELECT
  s.name AS sow_name,
  MIN(t.planned_start_date) AS sow_planned_start,
  MAX(t.planned_end_date) AS sow_planned_end,
  MIN(t.actual_start_date) AS sow_actual_start,
  -- Jika SoW belum selesai, gunakan HARI INI sebagai tanggal akhirnya
  MAX(COALESCE(t.actual_end_date, CURDATE())) AS sow_actual_end
FROM
  tasks t
  JOIN sow s ON t.sow_id = s.id
WHERE
  t.project_id = COALESCE(
    [Selected_Project_ID],
    (SELECT id FROM projects ORDER BY start_date DESC LIMIT 1)
  )
GROUP BY
  s.name
ORDER BY
  sow_planned_start;
```

**Query Section 3: Detail Variansi Tugas (Tabel)** Query ini mengambil daftar semua tugas untuk ditampilkan dalam tabel.

SQL

```
SELECT
  t.task_name,
  s.name AS sow_name,
  t.status,
  t.planned_end_date,
  t.actual_end_date,

  -- Hitung variansi. Jika belum selesai (actual_end_date IS NULL),
  -- bandingkan deadline (planned_end_date) dengan HARI INI.
  DATEDIFF(
    COALESCE(t.actual_end_date, CURDATE()),
    t.planned_end_date
  ) AS variance_days
FROM
  tasks t
  JOIN sow s ON t.sow_id = s.id
WHERE
  t.project_id = COALESCE(
    [Selected_Project_ID],
    (SELECT id FROM projects ORDER BY start_date DESC LIMIT 1)
  )
ORDER BY
  variance_days DESC; -- Tampilkan yang paling terlambat di atas
```

### Langkah 4: Buat Visualisasi

Berikut adalah visualisasi yang direkomendasikan untuk Modul 4.

#### **Section 1: Ringkasan Variansi Project (KPI Cards)**

- Gunakan 3 "Kartu KPI" atau "Scorecard" di bagian atas dashboard untuk menampilkan hasil dari **Query Section 1**.
  
  - **Kartu 1:** "Project Planned End" (Menampilkan `project_planned_end`)
  
  - **Kartu 2:** "Project Actual/Forecasted End" (Menampilkan `project_actual_end`, atau "In Progress" jika NULL)
  
  - **Kartu 3:** "Project Variance" (Menampilkan `project_variance_days`. Beri warna **Merah** jika > 0, **Hijau** jika <= 0).

#### **Section 2: Timeline per SoW (Gantt Chart)**

- Gunakan data dari **Query Section 2** untuk membuat `Gantt Chart`.

- **Sumbu Y (Baris):** `sow_name`

- **Batang 1 (Rencana):** Buat batang yang dimulai dari `sow_planned_start` dan berakhir di `sow_planned_end`. (Contoh: Warna abu-abu atau biru muda)

- **Batang 2 (Aktual):** Buat batang yang *menimpa* di atasnya, dimulai dari `sow_actual_start` dan berakhir di `sow_actual_end`. (Contoh: Warna biru tua atau hijau)

- **Tujuan:** Anda dapat secara visual melihat SoW mana yang "melebar" (terlambat) dari jadwal rencananya.

#### **Section 3: Detail Variansi Tugas (Tabel)**

- Gunakan data dari **Query Section 3** untuk membuat `Tabel`.

- **Kolom:** `task_name`, `sow_name`, `status`, `planned_end_date`, `actual_end_date`, `variance_days`.

- **Conditional Formatting:** Berikan warna latar belakang pada sel di kolom `variance_days`:
  
  - **Merah Terang:** jika `variance_days > 0` (Terlambat)
  
  - **Hijau Terang:** jika `variance_days < 0` (Lebih Cepat)
  
  - **Abu-abu:** jika `status != 'Completed'` (Masih In Progress)

- **Tujuan:** Memberikan daftar yang dapat ditindaklanjuti (actionable list) tentang tugas-tugas spesifik yang menyebabkan keterlambatan.
