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
    
<img width="669" height="167" alt="image" src="https://github.com/user-attachments/assets/fd9e479c-8efc-4422-9453-4fa8c1a80972" />


### Tabel 2: sow

Kegunaan: Menyimpan data master untuk semua kategori pekerjaan (SoW).

<img width="742" height="129" alt="image" src="https://github.com/user-attachments/assets/f3c45aeb-71b6-48dc-af38-5642cbe63985" />

### Tabel 3: positions

Kegunaan: Menyimpan data master untuk semua peran/jabatan. Ini adalah dasar untuk Section 1 (Utilisasi per Peran).

<img width="741" height="132" alt="image" src="https://github.com/user-attachments/assets/88195d66-3c3e-4e6a-a10f-5f25ef0f9b23" />

    
### Tabel 4: employees

Kegunaan: Menyimpan data master untuk semua sumber daya manusia (karyawan).

<img width="738" height="183" alt="image" src="https://github.com/user-attachments/assets/e07c0a86-802b-4ca3-8663-19df6af48e73" />


### Tabel 5: tasks

Kegunaan: Menyimpan data master untuk semua item pekerjaan (tugas). Setiap tugas terhubung ke 1 Project dan 1 SoW.

<img width="743" height="205" alt="image" src="https://github.com/user-attachments/assets/c03fde55-a1bb-40fd-9769-8ed79560e6e0" />


### Tabel 6: task_assignments

Kegunaan: Ini adalah "tabel penghubung" yang mencatat SIAPA (employee_id) mengerjakan APA (task_id) dan BERAPA LAMA (mandays).

<img width="867" height="208" alt="image" src="https://github.com/user-attachments/assets/e0dda650-42e7-499a-83b1-b1c858417cc8" />

## 3.  Query Report

Parameter [Selected_Project_ID] adalah UUID yang didapat dari dropdown filter. Jika nilainya NULL, query akan otomatis mencari project terbaru.

Untuk Mengisi Filter Dropdown Query ini mengambil semua project, dengan yang terbaru di paling atas, untuk mengisi pilihan filter Anda.

    SELECT
    id,
    name
    FROM projects
    WHERE
    status = 'In Progress' -- (Opsional: Hanya tampilkan project aktif)
    ORDER BY
    start_date DESC;

### Query Section 1: Ringkasan Utilisasi Mandays per Peran (Role)

Utilisasi Mandays per Peran (Role) Query ini mengambil data peran HANYA untuk project yang dipilih (atau default).
   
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

### Query Section 2: Distribusi Beban Kerja per Scope of Work (SoW)
Distribusi Beban Kerja per SoW Query ini mengambil data SoW HANYA untuk project yang dipilih (atau default).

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

### Query Section 3: Beban Kerja & Utilisasi Individu

Beban Kerja & Utilisasi Individu Query ini mengambil data individu HANYA untuk project yang dipilih (atau default).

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


