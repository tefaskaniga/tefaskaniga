# Dokumentasi Alur Sistem Backend (`SMK3_Seminar-Be`)

Dokumen ini memetakan alur kerja seluruh sistem backend absensi & akademik sekolah berbasis **Laravel 11 + Sanctum + Spatie Permission**, mulai dari lapisan arsitektur, alur bisnis antar-role (*end-to-end*), hingga detail aksi & arah route untuk setiap role.

---

## 1. Alur Request di Dalam Kode (Arsitektur)

Setiap request ke `/api/*` melewati alur berlapis berikut:

```mermaid
flowchart LR
    Client["Client / Web / Mobile / Mesin RFID"] --> Middleware["Middleware: CORS, Throttle 60/m, auth:sanctum, role"]
    Middleware --> Route["routes/api.php"]
    Route --> FormReq["FormRequest (Validasi Input)"]
    FormReq --> Controller["Api Controller"]
    Controller --> Service["Service (Business Logic & DB Transaction)"]
    Service --> Repo["Repository (Query Eloquent)"]
    Repo --> DB["Database / Storage"]
    Service --> Helper["ResponseHelper + API Resource"]
    Helper --> Client
```

---

## 2. Alur Bisnis Utama (End-to-End)

### A. Alur Setup Awal oleh Operator Sekolah
Sebelum siswa, guru, BK, dan wali kelas bisa menggunakan sistem, `school_operator` menyiapkan data berurutan seperti berikut:

```mermaid
flowchart TD
    S1["1. Login Operator (POST /api/auth/login)"] --> S2["2. Atur Info Sekolah (POST /api/school-information/update)"]
    S2 --> S3["3. Buat & Aktifkan Tahun Ajaran (POST /api/school-years)"]
    S3 --> S4["4. Tambah Karyawan: Guru, Wali Kelas, BK (POST /api/employees atau employees-import)"]
    S4 --> S5["5. Tambah Siswa (POST /api/students)"]
    S5 --> S6["6. Buat Kelas & Tetapkan Wali Kelas (POST /api/classrooms)"]
    S6 --> S7["7. Masukkan Siswa ke Kelas (POST /api/classrooms/id/students-add atau students-import)"]
    S7 --> S8["8. Daftarkan Kartu RFID Siswa & Mastercard (POST /api/rfids & /api/attendance/mastercards)"]
    S8 --> S9["9. Buat Mapel, Jam Pelajaran, Jadwal Pelajaran, dan Aturan Jam Absen"]
```

### B. Alur Absensi Harian, Perizinan, & Cross-Check (Interaksi Antar-Role)

```mermaid
sequenceDiagram
    participant RFID as Perangkat RFID
    participant API as Backend API
    participant Siswa as Student
    participant BK as Counselor (BK)
    participant Guru as Teacher
    participant Wali as Homeroom Teacher

    Note over RFID,API: 1. Absensi Gerbang (RFID)
    RFID->>API: GET /api/attendance/rfids & /api/attendance/hours
    RFID->>API: POST /api/attendance/add (upload log tap siswa)
    API-->>API: Simpan ke attendance_rfids (present / late / alpha + checkout)

    Note over Siswa,BK: 2. Alur Izin Siswa
    Siswa->>API: POST /api/student/attendance-permissions (status: pending)
    BK->>API: GET /api/counselor/attendance-permissions/pending
    BK->>API: POST /api/counselor/attendance-permissions/{id}/approve atau reject
    API-->>API: Update status izin di attendance_permissions

    Note over Guru,Wali: 3. Alur Cross-Check Mengajar & Rekap
    Guru->>API: GET /api/teacher/dashboard/schedule-today
    Guru->>API: GET /api/teacher/attendances/form (lihat siswa + status RFID)
    Guru->>API: POST /api/teacher/attendances/submit (simpan ke attendances, is_final=true)
    Wali->>API: GET /api/homeroom-teacher/summary-class/students
    Wali->>API: GET /api/homeroom-teacher/summary-class/recap (download Excel)
```

> [!WARNING]
> Pada kode saat ini, saat BK melakukan `approve` izin, `AttendancePermissionService::approve()` belum memanggil `CounselorService::verifyPermission()`, sehingga persetujuan izin belum otomatis mengunci (`is_locked = true`) data pada tabel `attendances`.

---

## 3. Apa Saja yang Bisa Dilakukan Tiap Role & Arah Route-nya

### A. Public & Perangkat RFID (Tanpa Login)

**Bisa ngapain saja?**
- Mengambil logo sekolah untuk halaman login/tampilan publik.
- Sinkronisasi daftar kartu RFID siswa & mastercard ke alat RFID.
- Mengambil aturan jam masuk/pulang sekolah.
- Mengirim log tap RFID siswa secara massal (*bulk upload*).
- Mengelola (CRUD) & memvalidasi Mastercard.

| Aksi | Method & Route | Controller -> Service / Repo |
| :--- | :--- | :--- |
| Ambil logo sekolah | `GET /api/school-logo` | `SchoolController@publicLogo` -> `SchoolService@get` |
| Ambil semua kartu RFID & mastercard | `GET /api/attendance/rfids` | `RfidController@allCard` -> `RfidService@allCard` |
| Ambil aturan jam absen | `GET /api/attendance/hours` | `AttendanceRuleController@index` -> `AttendanceRuleService@index` |
| Kirim bulk log tap RFID siswa | `POST /api/attendance/add` | `RfidTapController@add` -> `RfidTapService@processBulkUpload` |
| Cek validitas mastercard | `POST /api/attendance/mastercards-check` | `MastercardController@check` -> `MastercardService@checkRfid` |
| CRUD Mastercard | `GET/POST /api/attendance/mastercards`, `GET/PUT/PATCH/DELETE /api/attendance/mastercards/{mastercard}` | `MastercardController` -> `MastercardService` |

---

### B. Authentication & Profile (Semua Role Setelah Login)

```mermaid
flowchart LR
    Login["POST /api/auth/login"] -->|Dapat Bearer Token| Auth["auth:sanctum"]
    Auth --> Profile["GET /api/auth/profile"]
    Auth --> Email["POST /api/auth/change-email"]
    Auth --> Pass["POST /api/auth/change-password"]
    Auth --> Photo["POST /api/auth/change-photo"]
    Auth --> Logout["POST /api/auth/logout"]
    Auth -->|Khusus school_operator| Reset["POST /api/auth/reset-password"]
```

**Catatan:**
- Email wajib berdomain `@skaniga.com` saat update email.
- Login mengembalikan `user`, `role` (role pertama user), dan `token` Sanctum (sekaligus menghapus token lama).
- Rate limit login: maksimal 5 percobaan per 30 detik per email.

---

### C. Role `student` (Siswa)

```mermaid
flowchart TD
    S["User Role: student (/api/student/*)"]
    S --> D1["Lihat Ringkasan & Grafik Absen: dashboard/attendance-summary & attendance-monthly"]
    S --> K1["Lihat Info Kelas & Wali Kelas: classroom-info"]
    S --> J1["Lihat Jadwal Pelajaran per Hari: lesson-schedule/day"]
    S --> H1["Lihat Riwayat Tap RFID: attendance-history"]
    S --> I1["Kelola Izin: attendance-permissions"]
    I1 --> I2["Ajukan Izin (POST) -> status: pending"]
    I1 --> I3["Lihat Daftar / Pending / Detail Izin (GET)"]
    I1 --> I4["Batalkan Izin Pending (DELETE)"]
```

| Fitur Siswa | Method & Route | Mengarah Ke | Keterangan |
| :--- | :--- | :--- | :--- |
| Ringkasan absen tahunan | `GET /api/student/dashboard/attendance-summary` | `StudentDashboardController@attendanceSummary` -> `AttendanceRepository@getStudentYearlySummary` | Query opsional `?year=`. |
| Grafik absen bulanan RFID | `GET /api/student/dashboard/attendance-monthly` | `StudentDashboardController@attendanceMonthly` -> `AttendanceRfidRepository@getStudentMonthlyStatistic` | Query opsional `?year=`. |
| Info kelas aktif & teman sekelas | `GET /api/student/classroom-info` | `StudentsController@getStudentClassroom` -> `StudentRepository@getClassroomInfo` | Menampilkan kelas aktif siswa. |
| Riwayat tap RFID masuk/pulang | `GET /api/student/attendance-history` | `StudentsController@getStudentHistory` -> `AttendanceRfidRepository@getStudentHistory` | Paginasi 10 per halaman. |
| Jadwal pelajaran per hari | `GET /api/student/lesson-schedule/{day}` | `StudentsController@getStudentSchedule` -> `LessonScheduleRepository@getLessonScheduleClassroomAndDay` | `{day}`: `monday` s.d. `sunday`. |
| List izin siswa | `GET /api/student/attendance-permissions` | `StudentsController@index` -> `AttendancePermissionService@studentIndex` | Filter `?status=&start_date=&end_date=`. |
| List izin pending | `GET /api/student/attendance-permissions/pending` | `StudentsController@pending` -> `AttendancePermissionService@studentIndex` | Filter otomatis `status=pending`. |
| Ajukan izin (sakit/izin/dispensasi) | `POST /api/student/attendance-permissions` | `StudentsController@store` -> `AttendancePermissionService@store` | Upload `proof` (`jpg/jpeg/png/pdf`, max 2MB). |
| Detail izin | `GET /api/student/attendance-permissions/{attendance_permission}` | `StudentsController@show` -> `AttendancePermissionService@show` | Mengembalikan detail izin + proof. |
| Hapus izin | `DELETE /api/student/attendance-permissions/{attendance_permission}` | `StudentsController@destroy` -> `AttendancePermissionService@delete` | Hanya izin berstatus `pending` milik siswa ybs. |

---

### D. Role `teacher` (Guru Pengajar)

```mermaid
flowchart TD
    T["User Role: teacher (/api/teacher/*)"]
    T --> T1["Lihat Jadwal Mengajar Hari Ini: dashboard/schedule-today"]
    T --> T2["Lihat Daftar Kelas Hari Ini: dashboard/classrooms-today"]
    T --> T3["Lihat Jadwal & Kelas per Hari: schedules/day & schedules/classrooms/day"]
    T --> T4["Buka Form Absen Cross-Check: GET attendances/form"]
    T4 --> T5["Submit Absen Kelas: POST attendances/submit -> tabel attendances"]
```

| Fitur Guru | Method & Route | Mengarah Ke | Keterangan |
| :--- | :--- | :--- | :--- |
| Jadwal mengajar hari ini | `GET /api/teacher/dashboard/schedule-today` | `TeachersController@getTodaySchedule` -> `TeacherService@getTodaySchedule` | Cek `has_cross_checked` & `can_cross_check`. |
| Daftar kelas diajar hari ini | `GET /api/teacher/dashboard/classrooms-today` | `TeachersController@getTodayClassrooms` -> `TeacherService@getTodayClassrooms` | Catatan: ada bug locale hari di `getDateFromDayName`. |
| Jadwal mengajar per hari | `GET /api/teacher/schedules/{day}` | `TeachersController@getScheduleByDay` -> `TeacherService@getScheduleByDay` | `{day}` valid: `monday` s.d. `friday`. |
| Kelas mengajar per hari | `GET /api/teacher/schedules/classrooms/{day}` | `TeachersController@getClassroomsByDay` -> `TeacherService@getClassroomsByDay` | `{day}` valid: `monday` s.d. `friday`. |
| Ambil form absensi cross-check | `GET /api/teacher/attendances/form` | `TeachersController@getAttendanceForm` -> `TeacherService@getCrossCheckData` | Wajib query `classroom_id`, `date`, `lesson_order`. |
| Simpan absensi cross-check | `POST /api/teacher/attendances/submit` | `TeachersController@submitAttendance` -> `TeacherService@submitCrossCheck` | Skip siswa yang `is_locked = true`. |

---

### E. Role `counselor` (Guru BK)

```mermaid
flowchart TD
    C["User Role: counselor (/api/counselor/*)"]
    C --> CD["Dashboard: attendance-counts & high-alpha-students"]
    C --> CM["Monitoring Global Harian: attendance/monitoring-global"]
    C --> CS["Statistik Global & Bulanan: attendance/statistic-global & statistic-monthly"]
    C --> CP["Validasi Izin Siswa: attendance-permissions"]
    CP --> CPA["POST id/approve -> Setujui Izin"]
    CP --> CPR["POST id/reject -> Tolak Izin"]
```

| Fitur BK | Method & Route | Mengarah Ke | Keterangan |
| :--- | :--- | :--- | :--- |
| Hitungan absen hari ini | `GET /api/counselor/dashboard/attendance-counts` | `CounselorDashboardController@index` -> `AttendanceRepository@countTotalStatusToday` | Total hadir, izin, sakit, alpha hari ini. |
| Siswa dengan alpha tinggi | `GET /api/counselor/dashboard/high-alpha-students` | `CounselorDashboardController@highAlphaStudents` -> `AttendanceRepository@getStudentsWithHighAlpha` | Ambang batas `>= 3` hari alpha. |
| Monitoring kehadiran global | `GET /api/counselor/attendance/monitoring-global` | `CounselorsController@attendanceMonitoringGlobal` -> `CounselorService@getGlobalDailyAttendance` | Query `?date=&search=&status=&per_page=`. |
| Statistik global keseluruhan | `GET /api/counselor/attendance/statistic-global` | `CounselorsController@attendanceGlobalStats` -> `CounselorService@getGlobalAttendanceStats` | Jumlah & persentase global. |
| Statistik kehadiran bulanan | `GET /api/counselor/attendance/statistic-monthly` | `CounselorsController@attendanceMonthlyStats` -> `CounselorService@getMonthlyAttendanceStats` | Query `?year=`. |
| List semua izin siswa | `GET /api/counselor/attendance-permissions` | `CounselorsController@index` -> `AttendancePermissionService@counselorIndex` | Filter `?search=&classroom=&type=&status=`. |
| List izin menunggu validasi | `GET /api/counselor/attendance-permissions/pending` | `CounselorsController@pending` -> `AttendancePermissionService@getPending` | Paginasi 5 per halaman. |
| Detail izin siswa | `GET /api/counselor/attendance-permissions/{attendance_permission}` | `CounselorsController@show` -> `AttendancePermissionService@show` | Detail + bukti surat. |
| Setujui izin | `POST /api/counselor/attendance-permissions/{id}/approve` | `CounselorsController@approve` -> `AttendancePermissionService@approve` | Catat `counselor_id` & `verified_at`. |
| Tolak izin | `POST /api/counselor/attendance-permissions/{id}/reject` | `CounselorsController@reject` -> `AttendancePermissionService@reject` | Catat `counselor_id` & `verified_at`. |

---

### F. Role `homeroom_teacher` (Wali Kelas)

```mermaid
flowchart TD
    H["User Role: homeroom_teacher (/api/homeroom-teacher/*)"]
    H --> HD1["Dashboard Statistik Harian Kelas: dashboard/attendance-counts"]
    H --> HD2["Dashboard Log Tap RFID Kelas: dashboard/rfid-logs"]
    H --> HS1["Header Info Kelas: summary-class/header"]
    H --> HS2["Daftar Absensi Siswa Harian: summary-class/students"]
    H --> HS3["Export Rekap Excel: summary-class/recap"]
```

| Fitur Wali Kelas | Method & Route | Mengarah Ke | Keterangan |
| :--- | :--- | :--- | :--- |
| Statistik absen kelas hari ini | `GET /api/homeroom-teacher/dashboard/attendance-counts` | `HomeroomTeacherDashboardController@indexStats` -> `HomeroomTeacherService@getDailySummary` | Gabungan data cross-check + RFID. |
| Log tap RFID kelas hari ini | `GET /api/homeroom-teacher/dashboard/rfid-logs` | `HomeroomTeacherDashboardController@rfidLogs` -> `AttendanceRfidRepository@getByClassroomAndDate` | Urut terbaru berdasarkan `checkin_time`. |
| Header info kelas perwalian | `GET /api/homeroom-teacher/summary-class/header` | `HomeroomTeachersController@getHeaderClass` -> `HomeroomTeacherService@getClassroomHeader` | Nama kelas, tahun ajaran, total siswa. |
| List kehadiran siswa di kelas | `GET /api/homeroom-teacher/summary-class/students` | `HomeroomTeachersController@getStudentAttendanceList` -> `HomeroomTeacherService@getDailyAttendance` | Query `?date=&search=&status=&per_page=`. |
| Export rekap absensi `.xlsx` | `GET /api/homeroom-teacher/summary-class/recap` | `HomeroomTeachersController@generateAttendanceRecap` -> `AttendanceRecapExport` | Download file Excel rekap harian kelas. |

---

### G. Role `school_operator` (Admin / Operator Sekolah)

| Kelompok Fitur | Endpoint Utama | Arah Controller -> Service / Repo |
| :--- | :--- | :--- |
| **Dashboard** | `GET /api/dashboard/counters`, `tap-history`, `statistic-today`, `statistic-monthly` | `OperatorDashboardController` -> `OperatorDashboardService` |
| **Profil Sekolah** | `GET /api/school-information`, `POST /api/school-information/update` | `SchoolController` -> `SchoolService` |
| **Master Referensi** | `GET /api/roles`, `religions`, `majors`, `level-classes`, `semesters/active` | `RoleController`, `ReligionController`, `MajorController`, `LevelClassController`, `SemesterController` |
| **Karyawan** | `GET/POST/PUT/DELETE /api/employees*`, `POST /api/employees-import` | `EmployeeController` -> `EmployeeService` + `EmployeeImport` |
| **Siswa** | `GET/POST/PUT/DELETE /api/students*` | `StudentController` -> `StudentService` |
| **Tahun Ajaran** | `GET/POST/DELETE /api/school-years*`, `GET /api/school-years/active`, `POST /api/school-years/{id}/activate` | `SchoolYearsController` -> `SchoolYearService` |
| **Kelas** | `GET/POST /api/classrooms`, `GET /api/classrooms/{classroom}` | `ClassroomController` -> `ClassroomService` |
| **Siswa di Kelas & Naik Kelas** | `GET /api/classrooms/{id}/students`, `students-available`, `POST students-add`, `students-import`, `DELETE student-remove/{studentId}`, `POST promote` | `ClassroomStudentsController` -> `ClassroomStudentsService` + `ClassroomStudentImport` |
| **Mata Pelajaran** | `GET/POST/PUT/DELETE /api/subjects*` | `SubjectController` -> `SubjectRepository` |
| **Jam Pelajaran** | `GET /api/lesson-hours/{day}`, `POST/PUT/DELETE /api/lesson-hours*` | `LessonHourController` -> `LessonHourService` |
| **Jadwal Pelajaran** | `GET /api/lesson-schedules/{classroomId}/schedules/{day}`, `POST/PUT/DELETE /api/lesson-schedules*` | `LessonSchedulesController` -> `LessonScheduleService` |
| **Aturan Jam Absen** | `POST /api/attendance-rules`, `GET/PUT /api/attendance-rules/{day}` | `AttendanceRuleController` -> `AttendanceRuleService` |
| **Kartu RFID & Riwayat Tap** | `GET/POST/PUT/DELETE /api/rfids*`, `GET /api/rfids/students-available`, `GET /api/rfid-tap-history` | `RfidController` -> `RfidService`, `RfidTapController@history` -> `RfidTapService` |
