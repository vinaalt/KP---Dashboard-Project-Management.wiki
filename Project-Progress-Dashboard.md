## Project Progress Dashboard

Dashboard ini bertujuan untuk memudahkan manajemen dalam memantau seluruh project yang sudah, akan atau sedang dikerjakan

1. Project Progress Dashboard
   - Filter Rentang Tanggal
   - Perbandingan progress seluruh project saat ini
    
   - Top 10 Project Incomplete yang mendekati deadline
    
   - Top 10 Project Incomplete yang sudah melebihi deadline
    
2. Data yang diperlukan:
  
   - Projects = data proyek yang dikerjakan oleh Amal Solution
    
   - Project Milestone = data Milestone proyek (target tanggal, status, progress)
    
3. Rancang Data Structure
   - Tabel 1  
     data yang dibutuhkan:
  
     ```
     projects {
       id: UUID PRIMARY KEY
       name: VARCHAR(200) NOT NULL
       status: ENUM('planning', 'active', 'on_hold', 'completed', 'cancelled') DEFAULT 'planning'
       priority: ENUM('low', 'medium', 'high', 'critical') DEFAULT 'medium'
       target_end_date: DATE
       progress_percentage: INTEGER DEFAULT 0 CHECK (progress_percentage >= 0 AND progress_percentage <= 100)
      }
      ```

4. Query Report
   - Jumlah proyek berdasarkan status
  
     ```sql
     SELECT name, COUNT(*) AS quantity, status
     FROM projects WHERE status = $status;
     ```
  
   - Perbandingan progress seluruh project saat ini
  
     ```sql
     SELECT name, progress_percentage, status
     FROM projects WHERE status = 'active';
     ```
  
   - Top 10 Project Incomplete yang Mendekati Deadline
  
     ```sql
     SELECT name, target_end_date
     FROM projects WHERE status = 'active' AND target_end_date > CURRENT_DATE
     ORDER BY target_end_date ASC
     LIMIT 10;
     ```
  
   - Top 10 Project Incomplete yang Melewati Deadline
     
     ```sql
     SELECT name, target_end_date, CURRENT_DATE - target_end_date AS days_overdue
     FROM projects WHERE status = 'active' AND target_end_date < CURRENT_DATE
     ORDER BY days_overdue DESC
     LIMIT 10;
     ```