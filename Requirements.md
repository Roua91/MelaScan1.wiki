# Medical Clinic Management System – Tabular Requirements

| **Section** | **Feature** | **Details** |
|-------------|-------------|-------------|
| **1. User Roles & Authentication** | User Types | - System Admin<br>- Local Clinic Admin<br>- Doctors |
|  | Authentication System | - Email/password login<br>- Temporary passwords<br>- Password change on first login<br>- Flask-Login for session management<br>- Password hashing via Werkzeug |
|  | Access Control | - Route-based permission<br>- Function-level Flask decorators<br>- Clinic-based data isolation |
| **2. Clinic Registration & Onboarding** | Application Process | - Collect detailed clinic info<br>- Multi-doctor registration<br>- License upload<br>- Application status tracking |
|  | Application Review | - Admin dashboard for pending apps<br>- Download/verify documents<br>- Approval/rejection workflow |
|  | Account Creation | - Auto-create clinic accounts<br>- Generate doctor/admin accounts<br>- Send temporary credentials via email |
| **3. Admin Functionality** | Dashboard | - Total clinics<br>- Pending/approved summaries<br>- Recent registration view |
|  | Registration Management | - View applications<br>- Download/verify licenses<br>- Approve/reject<br>- View full clinic/doctor details |
| **4. Local Admin Functionality** | Dashboard | - Doctor & patient count<br>- Recent patients<br>- Quick access tools |
|  | Doctor Management | - Add/remove doctors<br>- View doctor list<br>- Generate/share credentials |
|  | Patient Management | - Add/view/search patients<br>- Access history & reports<br>- Delete patient records |
| **5. Doctor Functionality** | Dashboard | - Assigned patients<br>- Recent report activity<br>- Quick record access |
|  | Patient Management | - View/search assigned patients<br>- Access medical history<br>- View uploaded images |
|  | Medical Imaging & Analysis | - Upload images (X-ray, scans)<br>- Choose AI model<br>- View classification/confidence<br>- Save results |
|  | Report Generation | - Create detailed reports<br>- Include findings, diagnosis, treatment<br>- Auto-generate/download PDFs<br>- View historical reports |
| **6. Patient Records** | Patient Info | - Name/contact/DOB/age<br>- History & clinic association |
|  | Report Storage | - Store findings/diagnosis/treatment<br>- Generate/store PDF<br>- Timestamp and doctor data |
|  | Image Management | - Secure storage<br>- Associate with patient<br>- Control access by clinic |
| **7. AI Integration** | Image Upload | - Support multiple formats<br>- Secure storage<br>- Metadata tracking |
|  | Model Selection | - Multiple models<br>- Interface for doctors<br>- Suggest based on image type |
|  | Image Analysis | - AI classification<br>- Confidence scores<br>- Visual highlighting<br>- Result integration |
|  | Results Management | - Store results<br>- Doctor verification<br>- Historical analysis tracking |
| **8. Technical Architecture** | App Structure | - Flask Blueprints<br>- Role-specific routes<br>- Separation of concerns |
|  | Database Schema | - Users<br>- Clinics<br>- Patients<br>- Reports & images<br>- AI results |
|  | Security | - Password hashing<br>- Role-based access<br>- Clinic data isolation<br>- Secure file access |
|  | File Management | - Organized upload dirs<br>- License/docs<br>- Patient images<br>- Reports |
