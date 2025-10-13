1. Tentukan data apa yang dibutuhkan
   - Merancang dashboard yang akan ditampilkan
   - Menentukan data apa saja yang diperlukan pada setiap section dashboard 
2. Rancang Data Structurenya (scheme sepertinya)
  
3. Buat Query untuk report yang diinginkan
  
4. Buat visualisasi
  

MODUL:

1. Project Progress Dashboard
  
2. Task Completion Rate
  
3. Resource Utilization
  
4. Timeline vs Actual
  
5. Team Performance Metrics
  

MODUL YANG AKAN DIBUATKAN REPORT:

1. Project Progress Dashboard  (manajemen melihat perbandingan perkembangan penyelesaian semua project yang ada di perusahaan)
  
   - Filter Rentang Tanggal
    
   - Progress Project (Bar Chart)
    
   - Top 10 Project Incomplete yang mendekati deadline
    
   - Top 10 Project Incomplete yang sudah melebihi deadline
    
2. Task Completion Rate (manajemen melihat report dari spesifik project)
  
   - Filter per project
    
   - Filter per SoW (sub project)
    
   - Filter rentang tanggal
    
   - SoW Completion Rate (persentase bar chart)
    
   - Milestone task (Inprogress, Complete, Closed)
    
   - Timeline vs Actual
    
3. Resource Utilization
  
   - Distribution mandays
4. Timeline vs Actual
  
5. Team Performance Metrics
  

## Project Progress Dashboard

1. Project Progress Dashboard
   - Filter Rentang Tanggal
   - Perbandingan progress seluruh project saat ini
    
   - Top 10 Project Incomplete yang mendekati deadline
    
   - Top 10 Project Incomplete yang sudah melebihi deadline
    
2. Data yang diperlukan:
  
   - Projects = data proyek yang dikerjakan oleh Amal Solution
    
   - Project Milestone = data Milestone proyek (target tanggal, status, progress)
    
3. Rancang Data Structure (schema db)