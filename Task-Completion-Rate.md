## 3. PROJECT MANAGEMENT MODULE

**3.1 Project Structure**

| Tabel | Deskripsi |
| --- | --- |
| **projects** | Menyimpan informasi utama proyek seperti nama, klien, manajer proyek, status, dan progres. |
| **project_teams** | Menyimpan daftar anggota tim proyek dan peran mereka. |
| **project_sow** | Menyimpan lingkup kerja (Scope of Work) setiap proyek. |
| **project_milestones** | Menyimpan target pencapaian (milestone) proyek yang berelasi dengan SoW. |

**3.2 Task Management**

| Tabel | Deskripsi |
| --- | --- |
| **tasks** | Menyimpan daftar tugas dalam proyek, termasuk PIC, prioritas, status, dan progres. |
| **task_dependencies** | Menyimpan hubungan ketergantungan antar tugas. |
| **task_comments** | Menyimpan komentar dan diskusi dalam setiap tugas. |
| **task_attachments** | Menyimpan file atau lampiran terkait tugas. |
| **task_time_logs** | Mencatat waktu kerja anggota tim terhadap tugas tertentu. |

**3.3 Document & Risk Management**

| Tabel | Deskripsi |
| --- | --- |
| **project_documents** | Menyimpan dokumen proyek seperti kontrak, proposal, laporan, dsb. |
| **project_risks** | Menyimpan risiko-risiko yang mungkin terjadi dalam proyek, tingkat keparahan, dan rencana mitigasinya. |
| **project_budgets** | Menyimpan data anggaran proyek, estimasi, dan realisasi pengeluaran. |

**4. PROJECT STRUCTURE (DETAIL)**

1. Tabel: projects
  
  | Kolom | Tipe Data | Keterangan |
  | --- | --- | --- |
  | id  | UUID (PK) | ID unik proyek |
  | name | VARCHAR(200) | Nama proyek |
  | project_code | VARCHAR(20) | Kode proyek unik |
  | client_name | VARCHAR(100) | Nama klien |
  | project_manager_id | VARCHAR(20) FK → employees | Manajer proyek |
  | department_id | UUID FK → departments | Departemen bertanggung jawab |
  | status | ENUM(&#39;planning&#39;,&#39;active&#39;,&#39;on_hold&#39;,&#39;completed&#39;,&#39;cancelled&#39;) | Status proyek |
  | priority | ENUM(&#39;low&#39;,&#39;medium&#39;,&#39;high&#39;,&#39;critical&#39;) | Prioritas proyek |
  | start_date | DATE | Tanggal mulai |
  | target_end_date | DATE | Target selesai |
  | actual_end_date | DATE | Realisasi selesai |
  | progress_percentage | INTEGER (0–100) | Progres proyek |
  | created_by | UUID FK → users | Pembuat data |
  | created_at | TIMESTAMP | Waktu dibuat |
  | updated_at | TIMESTAMP | Waktu terakhir diubah |
  
2. Tabel: project_teams
  
  | Kolom | Tipe Data | Keterangan |
  | --- | --- | --- |
  | id  | UUID (PK) | ID unik |
  | project_id | UUID FK → projects | Proyek yang diikuti |
  | employee_id | VARCHAR(20) FK → employees | Anggota tim |
  | role_in_project | VARCHAR(100) | Peran (Developer, Tester, dsb.) |
  | assigned_date | DATE | Tanggal bergabung |
  | removed_date | DATE | Tanggal keluar |
  | assigned_by | VARCHAR(20) FK → employees | Penanggung jawab penugasan |
  | is_active | BOOLEAN | Status aktif/tidak |
  
3. Tabel: project_sow
  
  | Kolom | Tipe Data | Keterangan |
  | --- | --- | --- |
  | id  | UUID (PK) | ID SoW |
  | project_id | UUID FK → projects | Proyek induk |
  | sow_code | VARCHAR(50) UNIQUE | Kode SoW |
  | title | VARCHAR(200) | Nama lingkup kerja |
  | description | TEXT | Deskripsi |
  | deliverables | TEXT | Output yang dihasilkan |
  | estimated_budget | DECIMAL(18,2) | Estimasi biaya |
  | actual_budget | DECIMAL(18,2) | Biaya aktual |
  | start_date | DATE | Mulai |
  | end_date | DATE | Target selesai |
  | progress_percentage | INTEGER | Progres SoW |
  | status | ENUM(&#39;draft&#39;,&#39;in_progress&#39;,&#39;completed&#39;,&#39;cancelled&#39;) | Status |
  | responsible_manager | VARCHAR(20) FK → employees | PIC |
  | created_at | TIMESTAMP | Dibuat kapan |
  | updated_at | TIMESTAMP | Diubah kapan |
  
4. Tabel: project_milestones
  
  | Kolom | Tipe Data | Keterangan |
  | --- | --- | --- |
  | id  | UUID (PK) | ID milestone |
  | project_id | UUID FK → projects | Proyek terkait |
  | sow_id | UUID FK → project_sow | SoW terkait |
  | name | VARCHAR(200) | Nama milestone |
  | description | TEXT | Deskripsi milestone |
  | target_date | DATE | Target waktu |
  | actual_date | DATE | Realisasi |
  | progress_percentage | INTEGER | Progres milestone |
  | status | ENUM(&#39;pending&#39;,&#39;in_progress&#39;,&#39;completed&#39;,&#39;delayed&#39;) | Status milestone |
  | created_at | TIMESTAMP | Dibuat kapan |
  | updated_at | TIMESTAMP | Diubah kapan |
  
5. Tabel: tasks
  
  | Kolom | Tipe Data | Keterangan |
  | --- | --- | --- |
  | id  | UUID (PK) | ID task |
  | project_id | UUID FK → projects | Proyek terkait |
  | milestone_id | UUID FK → project_milestones | Milestone terkait |
  | parent_task_id | UUID FK → tasks | Subtask dari |
  | title | VARCHAR(200) | Nama tugas |
  | description | TEXT | Deskripsi |
  | task_code | VARCHAR(20) | Kode task |
  | assigned_to | VARCHAR(20) FK → employees | Penanggung jawab |
  | priority | ENUM(&#39;low&#39;,&#39;medium&#39;,&#39;high&#39;,&#39;critical&#39;) | Prioritas |
  | status | ENUM(&#39;todo&#39;,&#39;in_progress&#39;,&#39;review&#39;,&#39;completed&#39;,&#39;closed&#39;,&#39;cancelled&#39;) | Status |
  | start_date | DATE | Mulai |
  | due_date | DATE | Tenggat waktu |
  | completed_date | TIMESTAMP | Selesai |
  | progress_percentage | INTEGER | Progres |
  | created_at | TIMESTAMP | Dibuat kapan |
  | updated_at | TIMESTAMP | Diubah kapan |
  
6. Tabel: task_dependencies
  
  | Kolom | Tipe Data | Keterangan |
  | --- | --- | --- |
  | id  | UUID (PK) | ID unik |
  | project_id | UUID FK → projects | Proyek |
  | predecessor_task_id | UUID FK → tasks | Task sebelumnya |
  | successor_task_id | UUID FK → tasks | Task sesudahnya |
  | dependency_type | ENUM(&#39;finish_to_start&#39;,&#39;start_to_start&#39;,&#39;finish_to_finish&#39;,&#39;start_to_finish&#39;) | Jenis hubungan |
  | lag_days | INTEGER | Jeda hari antar task |
  | created_at | TIMESTAMP | Waktu dibuat |
  
7. Tabel: task_comments
  
  | Kolom | Tipe Data | Keterangan |
  | --- | --- | --- |
  | id  | UUID (PK) | ID komentar |
  | task_id | UUID FK → tasks | Task terkait |
  | employee_id | VARCHAR(20) FK → employees | Pengirim |
  | comment | TEXT | Isi komentar |
  | parent_comment_id | UUID FK → task_comments | Balasan komentar |
  | created_at | TIMESTAMP | Dibuat kapan |
  
8. Tabel: task_attachments
  
  | Kolom | Tipe Data | Keterangan |
  | --- | --- | --- |
  | id  | UUID (PK) | ID file |
  | task_id | UUID FK → tasks | Task terkait |
  | uploaded_by | VARCHAR(20) FK → employees | Pengunggah |
  | file_name | VARCHAR(255) | Nama file |
  | file_path | VARCHAR(500) | Lokasi file |
  | mime_type | VARCHAR(100) | Jenis file |
  | file_size | BIGINT | Ukuran file |
  | created_at | TIMESTAMP | Waktu upload |
  
9. Tabel: project_documents
  
  | Kolom | Tipe Data | Keterangan |
  | --- | --- | --- |
  | id  | UUID (PK) | ID dokumen |
  | project_id | UUID FK → projects | Proyek terkait |
  | uploaded_by | VARCHAR(20) FK → employees | Pengunggah |
  | file_name | VARCHAR(255) | Nama file |
  | file_path | VARCHAR(500) | Lokasi file |
  | document_type | VARCHAR(100) | Jenis dokumen |
  | created_at | TIMESTAMP | Tanggal upload |
  
10. Tabel: task_time_logs
  
  | Kolom | Tipe Data | Keterangan |
  | --- | --- | --- |
  | id  | UUID (PK) | ID log |
  | task_id | UUID FK → tasks | Task terkait |
  | employee_id | VARCHAR(20) FK → employees | Pegawai |
  | start_time | TIMESTAMP | Mulai kerja |
  | end_time | TIMESTAMP | Selesai kerja |
  | duration | DECIMAL(6,2) | Durasi jam |
  | note | TEXT | Catatan |
  | created_at | TIMESTAMP | Waktu dicatat |
  
11. Tabel: project_risks
  
  | Kolom | Tipe Data | Keterangan |
  | --- | --- | --- |
  | id  | UUID (PK) | ID risiko |
  | project_id | UUID FK → projects | Proyek terkait |
  | description | TEXT | Deskripsi risiko |
  | severity | ENUM(&#39;low&#39;,&#39;medium&#39;,&#39;high&#39;,&#39;critical&#39;) | Tingkat keparahan |
  | mitigation_plan | TEXT | Rencana mitigasi |
  | status | ENUM(&#39;open&#39;,&#39;mitigated&#39;,&#39;closed&#39;) | Status risiko |
  | created_at | TIMESTAMP | Dibuat kapan |
  | updated_at | TIMESTAMP | Terakhir diubah |
  
12. Tabel: project_budgets
  
  | Kolom | Tipe Data | Keterangan |
  | --- | --- | --- |
  | id  | UUID (PK) | ID budget |
  | project_id | UUID FK → projects | Proyek terkait |
  | budget_amount | DECIMAL(18,2) | Anggaran total |
  | spent_amount | DECIMAL(18,2) | Pengeluaran aktual |
  | variance | DECIMAL(18,2) | Selisih |
  | created_at | TIMESTAMP | Dibuat kapan |
  | updated_at | TIMESTAMP | Diubah kapan |