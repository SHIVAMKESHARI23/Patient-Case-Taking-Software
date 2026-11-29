# PatientCare: Patient Case Taking and Medical Record Management System (MRCMS)
## Final Project Documentation & Technical Report

---

## 1. Project Introduction

**PatientCare** is an enterprise-grade **Medical Record Management and Clinical Case Taking System (MRCMS)** architected on Python 3.12 and Django 6.1. Developed to modernize healthcare information workflows, PatientCare bridges the communication gap between patients, attending doctors, and hospital administrators.

The platform provides a centralized, secure clinical management solution covering:
- **Patient Registration & Self-Service**: Demographic profiling, emergency contacts, allergy tracking, and historical medical conditions.
- **Unified 9-Section Clinical Case Taking**: Standardized consultation capture replicating real-world clinical examination protocols.
- **Smart Appointment Scheduling**: Conflict-free booking engine preventing double-booking and slot clashes.
- **Diagnostic & Prescription Engine**: Multi-item electronic prescriptions (e-Rx) with ICD-10 coding and printable hospital Rx formats.
- **Analytical Dashboards**: Real-time role-based analytics utilizing Django ORM aggregations.
- **Session & Cookie Telemetry**: Non-sensitive UI preference cookies and session lifetime management.

---

## 2. Problem Statement

Traditional outpatient departments (OPDs) and private clinics frequently struggle with fragmented patient documentation:
1. **Paper-Based Record Degradation**: Physical case papers are easily misplaced, damaged, and difficult to search during follow-up consultations.
2. **Clinical Data Overwriting**: Overwriting past notes leads to medical history loss, increasing diagnostic error risks.
3. **Appointment Scheduling Conflicts**: Manual booking ledgers cause overlapping appointments and prolonged patient waiting times.
4. **Legibility & Prescription Errors**: Illegible handwritten prescriptions can cause medication dispensing errors in pharmacies.
5. **Security & Privacy Breaches**: Uncontrolled paper filing systems fail to ensure role-based patient privacy compliance.

PatientCare solves these issues by establishing a digital, auditable, and immutable clinical repository where consultation records are preserved chronologically and guarded by strict role-based access control.

---

## 3. Project Objectives

- **Digitize Case Taking**: Provide doctors with a structured 9-section clinical case-taking workflow (Chief Complaints, HPI, Past History, Family History, Personal History, Allergies/Medications, Physical Examination & Vitals, Assessment, and Prescriptions).
- **Ensure Historical Integrity**: Maintain immutable chronological consultation histories where previous consultation notes are never overwritten.
- **Eliminate Booking Conflicts**: Enforce database constraints and validation logic preventing double-booking for any doctor within the same time slot.
- **Standardize Digital Prescriptions**: Generate clean, professional, printable digital prescriptions with dosage, frequency, duration, route, and doctor licensing details.
- **Implement Strict Role Boundaries**: Differentiate system permissions among **Superuser/Admin**, **Attending Doctor**, and **Registered Patient**.
- **Demonstrate Core Django Concepts**: Fulfill and exceed university syllabus benchmarks covering MVT architecture, ORM queries/aggregations, ModelForms, Inline Formsets, Cookies, Sessions, and Automated Testing.

---

## 4. Technology Stack

| Layer | Technology | Details |
| :--- | :--- | :--- |
| **Backend Framework** | Django 6.1.3 | High-level Python Web Framework (MVT Architecture) |
| **Programming Language** | Python 3.12 | Strongly typed, object-oriented language |
| **Database** | SQLite 3 | Relational database with ForeignKeys, OneToOne, and unique constraints |
| **Frontend Styling** | Bootstrap 5.3.3 | Responsive mobile-first CSS framework |
| **Iconography** | Bootstrap Icons 1.11 | Modern vector icon set |
| **Typography** | Google Fonts (Poppins) | Clean healthcare UI typography |
| **Session & Auth** | Django Built-in Auth | PBKDF2 with SHA-256 password hashing & DB session storage |
| **Testing** | Django TestCase & Client | Unit, integration, and security test runner |

---

## 5. System Modules

```
                    ┌─────────────────────────────────┐
                    │      PatientCare MRCMS          │
                    └────────────────┬────────────────┘
                                     │
    ┌────────────────┬───────────────┼───────────────┬────────────────┐
    ▼                ▼               ▼               ▼                ▼
[Authentication] [Patient Mgmt]  [Case Taking]  [Appointments]  [Prescriptions]
• Django Login   • Demographics  • 9 Sections   • Slot Engine   • Multi-Item Rx
• Registration   • Emergency info• Vitals & BMI • Conflict Check• ICD-10 Diagnosis
• Role Redirect  • Allergies     • Draft / Save • Doctor Status • Printable Rx
• Session Telemetry              • Chronological• Patient Cancel
```

1. **Authentication & Authorization Module**:
   - Manages user login, registration, and role-based routing (`_redirect_by_role`).
   - Stores non-sensitive session telemetry (`login_time`, `user_role`, `session_page_views`).
   - Flushes session on logout (`request.session.flush()`).
2. **Patient Management Module**:
   - Full CRUD operations for clinical staff and self-service profile management for patients.
   - Comprehensive contact, demographic, allergy, and chronic disease tracking.
3. **Clinical Case Taking Module (Core Engine)**:
   - 9-section standardized consultation form.
   - Auto-calculates BMI from height and weight.
   - Preserves historical consultations chronologically. Supports Draft and Completed states.
4. **Appointment Management Module**:
   - Booking engine with past-date blocking and slot collision prevention.
   - Workflow statuses: `Pending` ➔ `Approved` / `Rejected` ➔ `Completed` / `Cancelled`.
5. **Diagnosis & Digital Prescription Module**:
   - Inline formset medication builder (`PrescriptionItemFormSet`).
   - Clean printable prescription format with `@media print` CSS.
6. **Telemetry & Dashboard Reporting Module**:
   - Real-time aggregations (total patients, doctors, appointments, pending requests).
   - Theme preference cookie management (`set_theme_cookie`, `delete_theme_cookie`).

---

## 6. Database Model Explanation

The database schema consists of **14 interconnected models** in `myapp/models.py`:

```mermaid
erDiagram
    User ||--o| Doctor : "has profile"
    User ||--o| Patient : "has profile"
    Patient ||--o{ PatientCase : "has many cases"
    Doctor ||--o{ PatientCase : "attends"
    PatientCase ||--o| VitalSigns : "contains vitals"
    PatientCase ||--o{ ChiefComplaint : "logs complaints"
    PatientCase ||--o{ Diagnosis : "linked to"
    PatientCase ||--o| Prescription : "issues"
    Prescription ||--o{ PrescriptionItem : "contains items"
    Patient ||--o{ Appointment : "books"
    Doctor ||--o{ Appointment : "scheduled with"
    Patient ||--o{ MedicalHistory : "has past"
    Patient ||--o{ Allergy : "has allergy"
```

1. **`User` (Django Built-in)**: Core authentication entity storing username, email, hashed password, and staff flags.
2. **`Doctor`**: OneToOne extension of `User`. Stores `specialization`, `qualification`, `license_number`, `phone`, and `consultation_fee`.
3. **`Patient`**: OneToOne extension of `User`. Stores `date_of_birth`, `gender`, `blood_group`, `phone`, `address`, and `emergency_contact`.
4. **`PatientCase`**: Primary clinical consultation entity. Links `Patient` and `Doctor`. Stores `case_number`, `case_date`, `status` (`Draft`/`Completed`), `presenting_complaint`, `history_of_present_illness`, `examination_findings`, `treatment_plan`, and `follow_up_date`.
5. **`VitalSigns`**: ForeignKey to `PatientCase`. Captures `blood_pressure_systolic`, `blood_pressure_diastolic`, `temperature`, `pulse_rate`, `respiratory_rate`, `height`, and `weight`. Includes `@property def bmi` which dynamically calculates Body Mass Index.
6. **`ChiefComplaint`**: ForeignKey to `PatientCase`. Details `complaint`, `location`, `duration`, `severity`, `frequency`, and `onset`.
7. **`Diagnosis`**: ForeignKey to `PatientCase`. Stores `diagnosis_text`, `icd_code` (e.g. `I10`), `diagnosis_type` (`Primary`, `Secondary`, `Provisional`), and clinical notes.
8. **`Prescription`**: OneToOne relationship with `PatientCase`. Stores `prescription_date`, `general_instructions`, and `follow_up_in`.
9. **`PrescriptionItem`**: ForeignKey to `Prescription`. Represents individual medication line items (`medicine_name`, `dosage`, `frequency`, `duration`, `route`, `instructions`).
10. **`Appointment`**: Connects `Patient` and `Doctor`. Captures `appointment_date`, `appointment_time`, `reason`, and `status` (`Pending`, `Approved`, `Rejected`, `Completed`, `Cancelled`).
11. **`MedicalHistory`**: Chronic health conditions linked to `Patient`.
12. **`Allergy`**: Allergen and reaction severity linked to `Patient`.
13. **`FamilyHistory`**: Hereditary risk factors.
14. **`MedicationHistory`**: Past medication history and sensitivities.

---

## 7. Project Folder Structure

```
Project/
├── myproject/                   # Django Project Root
│   ├── manage.py                # Command-line administrative utility
│   ├── db.sqlite3               # SQLite database
│   ├── myproject/               # Project Configuration
│   │   ├── __init__.py
│   │   ├── settings.py          # App configs, middleware, auth validators
│   │   ├── urls.py              # Root routing, error handlers (404/500)
│   │   ├── wsgi.py              # WSGI entrypoint
│   │   └── asgi.py              # ASGI entrypoint
│   └── myapp/                   # Primary Application
│       ├── models.py            # 14 Relational Database Models
│       ├── views.py             # Function-Based Views (FBVs)
│       ├── forms.py             # ModelForms & Inline Formsets
│       ├── urls.py              # App-level URL routes
│       ├── tests.py             # 13 Automated Test Cases
│       ├── static/              # Static Assets
│       │   ├── css/style.css    # Custom styling
│       │   └── js/main.js       # Client-side scripts
│       └── templates/           # Django HTML Templates
│           ├── myapp/           # Base, Auth, Dashboards, Error pages
│           │   ├── base.html
│           │   ├── home.html
│           │   ├── login.html
│           │   ├── register.html
│           │   ├── admin_dashboard.html
│           │   ├── doctor_portal.html
│           │   ├── patient_portal.html
│           │   ├── 404.html
│           │   └── 500.html
│           ├── patients/        # Patient CRUD & Medical History
│           │   ├── patient_list.html
│           │   ├── patient_form.html
│           │   ├── patient_detail.html
│           │   ├── my_profile.html
│           │   └── medical_history.html
│           ├── case_taking/     # Case Taking System
│           │   ├── case_list.html
│           │   ├── case_form.html
│           │   └── case_detail.html
│           ├── appointments/    # Appointment Engine
│           │   ├── book_appointment.html
│           │   ├── patient_appointments.html
│           │   ├── doctor_appointments.html
│           │   └── admin_appointments.html
│           ├── diagnosis/       # Diagnostic Management
│           │   └── diagnosis_manage.html
│           └── prescriptions/   # Digital Prescriptions
│               ├── prescription_create.html
│               ├── prescription_detail.html
│               └── prescription_list.html
└── venv/                        # Python Virtual Environment
```

---

## 8. Important Django Concepts Used

1. **MVT Architecture**: Clean division between Database Models (`models.py`), HTML Templates (`templates/`), and Controller Logic (`views.py`).
2. **Function-Based Views (FBVs)**: Transparent, explicit request/response flow utilizing `@login_required` decorators and role verification helpers (`_is_doctor`, `_is_patient`, `_is_admin`).
3. **Django ModelForms & Formsets**:
   - `ModelForm` usage for automatic field generation and validation.
   - `inlineformset_factory` for managing dynamic multi-row medication items linked to prescriptions.
4. **Django ORM Aggregations & Query Optimization**:
   - `select_related()` for OneToOne and ForeignKey single-object lookups (e.g. `patient__user`, `doctor__user`).
   - `prefetch_related()` for many-to-one reverse lookups (e.g. `diagnoses`, `prescription__items`).
   - Aggregate functions: `.count()`, `.distinct()`, and `Q()` complex queries.
5. **Cookie Management**:
   - `response.set_cookie('user_theme', theme, max_age=...)`
   - `request.COOKIES.get('user_theme', 'light')`
   - `response.delete_cookie('user_theme')`
6. **Session Framework**:
   - Storage of non-sensitive telemetry (`request.session['login_time']`, `request.session['session_page_views']`).
   - Session invalidation on logout via `request.session.flush()`.
7. **Security & CSRF Protection**:
   - Cross-Site Request Forgery tokens (`{% csrf_token %}`) on all POST forms.
   - Passwords securely hashed with PBKDF2/SHA-256.
   - Cross-patient authorization safeguards preventing unauthorized IDOR (Insecure Direct Object Reference) access.

---

## 9. Installation and Execution Steps

### Prerequisites
- Python 3.10+ installed
- Git installed (optional)

### Setup Instructions
```bash
# 1. Navigate to project root
cd c:\Users\SHIVAM\OneDrive\Desktop\SEM-7\int253\Project

# 2. Activate virtual environment
.\venv\Scripts\activate

# 3. Navigate into Django project directory
cd myproject

# 4. Run database migrations
python manage.py migrate

# 5. Run Django system check
python manage.py check

# 6. Execute automated test suite
python manage.py test myapp

# 7. Start development server
python manage.py runserver
```

Open `http://127.0.0.1:8000/` in any modern web browser.

---

## 10. Testing Details

The system includes an automated test suite in `myapp/tests.py` covering 13 functional test cases:

```bash
python manage.py test myapp
```

**Results**:
```
Ran 13 tests in 96.942s
OK (13 tests passed, 0 failures, 0 errors)
```

| Test Name | Focus Area | Status |
| :--- | :--- | :--- |
| `test_homepage` | Public availability and routing | **PASSED** |
| `test_patient_registration` | Self-registration, User creation, PBKDF2 hashing | **PASSED** |
| `test_login_and_logout` | Session creation, telemetry, and `flush()` on logout | **PASSED** |
| `test_role_based_dashboard_access` | Strict permission boundaries for Admin/Doctor/Patient | **PASSED** |
| `test_patient_creation` | Clinical staff adding a patient with demographic validation | **PASSED** |
| `test_patient_profile_updates` | Patient self-service profile updating | **PASSED** |
| `test_case_taking_form_submission` | 9-section case taking form, vitals, and complaints | **PASSED** |
| `test_case_record_editing` | Editing consultation cases without history loss | **PASSED** |
| `test_appointment_booking` | Slot booking with validation and 'Pending' state | **PASSED** |
| `test_appointment_approval_and_rejection` | Doctor appointment approval/rejection cycle | **PASSED** |
| `test_diagnosis_creation` | Diagnosis recording with ICD-10 codes | **PASSED** |
| `test_prescription_creation` | Digital prescription with multi-item medicines formset | **PASSED** |
| `test_patient_specific_record_access` | IDOR prevention; Patient B blocked from Patient A records | **PASSED** |

---

## 11. Future Enhancements

1. **REST API Integration**: Introduce Django REST Framework (DRF) endpoints to power native Android/iOS patient apps.
2. **Teleconsultation Video Calls**: WebRTC integration allowing doctors and patients to hold remote video consultations.
3. **Automated SMS & Email Notifications**: Celery + Redis background worker for appointment reminders and Rx email delivery.
4. **Pharmacy & Inventory Module**: Real-time hospital pharmacy inventory tracking and automated stock deduction upon prescription fulfillment.
5. **AI Clinical Assistant**: Integration with Gemini Medical API for automated drug-drug interaction alerts and diagnostic differential recommendations.

---

## 12. Conclusion

The **PatientCare MRCMS** project successfully delivers a secure, accessible, and comprehensive clinical record management solution. By consolidating patient demographics, consultation history, conflict-free scheduling, and digital prescriptions into an intuitive interface, the system eliminates paper record dependency and minimizes clinical errors.

Built strictly adhering to Django's best practices, robust security standards, and clean Model-View-Template architecture, the project satisfies all functional requirements and demonstrates comprehensive mastery of advanced web engineering concepts.
