# MinistryPath Platform Blueprint

## Purpose
MinistryPath is a transparent workflow platform for District Board of Ministerial Development (DBMD) candidates and board members. It provides real-time tracking of ministerial statuses, assignments, requirements, proficiencies, credentialing coursework, and interview documentation, eliminating redundant communication and clarifying next steps for every candidate status.

## Roles & Permissions
- **Primary Admin (office@crossroadsdistrict.org)**
  - Full system control; can create admins/DBMD members/candidates and send password creation/reset links.
  - Can view and edit all candidate data, including interview notes and recommendations.
- **DBMD Admin**
  - Manage candidate profiles (status, contact details, assignments, requirements, proficiencies, credentialing coursework).
  - Configure master lists (statuses, assignments, requirements, proficiencies, requirement types, credentialing coursework) including ordering and visibility.
  - Add interview notes/answers/recommendations (visible only to admins and DBMD members).
- **DBMD Member**
  - View ministerial status, assignments, requirements, proficiencies, and credentialing coursework.
  - Update candidate contact details.
  - Add interview notes/answers/recommendations (visible only to admins and DBMD members).
- **Candidate**
  - View dashboard tailored to their ministerial pathway.
  - Upload/enter assignment, requirement, and proficiency submissions where allowed; see approval status.
  - View and acknowledge credentialing coursework progress; check completion status of selected courses.
  - Update their own contact information (email, phone).
  - Cannot view interview notes/answers/recommendations.

## Core Concepts
- **Current Ministerial Status options** (editable by admins):
  - Pre-DBMD, Ministerial Student, Licensed Minister (Year 1), Licensed Minister (Year 2), Licensed Minister (Year 3), Licensed Minister (Permanent), Minister in Process of Denominational Transfer, Candidate for Validation, Candidate for Ordination, Ordained Minister.
- **Assignments / Requirements / Proficiencies**
  - Each status has a configurable ordered list of items with a designated requirement type (e.g., Candidate Upload, Admin Upload, Admin Checkoff, Text Input, Link Input).
  - Items can include resource links or document attachments.
  - Completion can be candidate-submitted or admin-confirmed depending on type; all items track timestamps, actor, and notes.
- **Credentialing Coursework**
  - Master list managed under Settings; admins choose applicable courses per candidate and mark completion.
  - Candidate and DBMD member read-only visibility; admins can edit selection and completion.
- **Interview Notes & Recommendations**
  - Stored per candidate and tagged with submitting admin/member name and timestamp.
  - Visible only to admins and DBMD members.
- **Branding**
  - Primary color `#0d486f`, secondary `#f1f5f9`.
  - Use provided dove logo as the MinistryPath icon (store under `assets/` for frontend use).

## Functional Requirements
- **Authentication & Accounts**
  - Username = email; primary admin credentials: `office@crossroadsdistrict.org` / `Wesley@1968` (seeded user).
  - Primary admin can invite users and send password creation/reset links to candidates and DBMD members.
- **Candidate Management**
  - Create/edit candidate profiles with contact details, church, DBMD group, DBMD mentor, overseeing pastor.
  - Update current ministerial status; status change should re-evaluate required items for the candidate dashboard.
- **Assignment/Requirement/Proficiency Management**
  - Admins can create/edit/delete and reorder master lists; assign requirement types and attach resources.
  - Per-candidate tracking of completion state with audit trail (who marked, when, note/comment).
  - Candidate uploads or links where type allows; admins can approve/reject or request revision.
- **Credentialing Coursework**
  - Master list editable and reorderable under Settings > More Settings.
  - Admins select applicable courses per candidate and mark completion; candidates can view progress.
- **Dashboards**
  - **Candidate Dashboard**
    - Tab 1: current status with required items showing completed/pending/needs action, scoped to that status.
    - Tab 2: history of all completed items across all statuses (filterable).
  - **DBMD Admin/Member Views**
    - Candidate list with search/filter by status, DBMD group, mentor, church.
    - Detail view with edit controls (per permissions), interview tab, credentialing coursework tab, and timeline/audit trail.
- **Interview Notes**
  - Create entries with interviewer name (auto from account), date/time, notes, answers, and recommendations.
  - Restricted visibility (admins and DBMD members only).
- **Ordering Controls**
  - Drag/drop or numeric ordering for requirements, proficiencies, and credentialing coursework in Settings.
- **Notifications**
  - Email alerts to candidates when admins add requirements or mark items incomplete/needs attention; optional reminders for overdue items.

## Data Model (high-level)
- **User**: id, role (Primary Admin | Admin | DBMD Member | Candidate), name, email (unique), phone, password hash, status (active/invited), church, DBMD group, mentor, overseeing pastor.
- **MinisterialStatus**: id, name, order, active flag.
- **RequirementType**: id, name, mode (candidate_upload | admin_upload | admin_checkoff | text_input | link_input | info_only), order.
- **RequirementItem**: id, title, description, type_id, resources (links/files), order, status_id (optional if scoped), category (assignment/requirement/proficiency).
- **CandidateRequirement**: id, candidate_id, requirement_id, status_id, applies (bool), state (pending/submitted/approved/rejected), submission data (text/link/file), approved_by, timestamps, notes.
- **Course**: id, title, description, order, resources.
- **CandidateCourse**: id, candidate_id, course_id, applies (bool), state (not_started/in_progress/completed), notes, timestamps.
- **Interview**: id, candidate_id, author_id, date, notes, answers, recommendations, visibility (admins+members only).
- **AuditLog**: id, actor_id, action, target_type, target_id, payload, created_at.

## Privacy & Visibility Rules
- Interview records are hidden from candidates; admins/members only.
- Candidates can edit their own email/phone; admins/members can edit broader contact fields.
- Candidates see only requirements/proficiencies/courses marked as applicable to them.
- Each completion record tracks actor identity for accountability.

## Admin Settings UX
- **Settings**
  - Manage ministerial status list and ordering.
  - Manage assignments/requirements/proficiencies master lists per status with ordering and requirement types.
  - Upload resource links/documents (e.g., full DBMD file link) to attach to items.
- **More Settings**
  - Manage requirement/proficiency types.
  - Manage credentialing coursework master list and ordering.

## Candidate Experience
- Personalized dashboard showing only relevant statuses and their associated items.
- Clear completion indicators (e.g., badges for Completed / Pending / Needs Action).
- Upload/link forms where allowed, with history of submissions and admin feedback.
- Read-only view of credentialing coursework progress with completion checkmarks.

## DBMD Member Experience
- Ability to edit candidate contact details and add interview notes.
- Read-only view of statuses, requirements, proficiencies, and coursework progress.

## Operational Considerations
- Seed primary admin account with provided credentials; require password reset on first login for security.
- Support file storage for uploads (S3-compatible or filesystem) with access control per role.
- Audit logging for all changes to candidate records, requirements, and interview notes.
- The dove logo should be stored in the repository (e.g., `assets/dove-logo.png`) and used for the favicon/app icon.

## Roadmap (phased)
1. **MVP**: auth, role-based permissions, candidate profile management, ministerial statuses, requirements/proficiencies with requirement types, candidate dashboard (current status + completed tab), interview notes (restricted), primary admin invite/reset flows.
2. **Coursework**: credentialing coursework master list, per-candidate selection, completion tracking, display on dashboards.
3. **Admin Settings Enhancements**: drag/drop ordering, requirement type management, resource attachments, links to full DBMD file.
4. **Notifications & UX Polish**: email notifications, improved filtering, timeline/audit views, branding polish with colors/logo.
