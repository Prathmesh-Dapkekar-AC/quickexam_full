QuickExam — Online Examination & Auto-Grading Platform | MongoDB, Express.js, React.js, Node.js, Tailwind CSS, JWT, Zod

* Built a full-stack online assessment portal featuring role-based access (Admin, Teacher, Student) and real-time anti-cheating checks using Page Visibility and Fullscreen APIs to detect tab switches and fullscreen exits, trigger warnings, log violation timestamps for faculty review, and strip answer keys from client responses.
* Enforced server-authoritative deadlines (HTTP 403 on expired updates) paired with a node-cron background job to auto-submit and grade abandoned or timed-out attempts, preventing client-side clock manipulation.
* Implemented debounced PATCH auto-save with state recovery across page reloads and network drops, per-student question shuffling, and a 3-mode automated grading engine (negative marking, zero penalty, and per-question custom scoring) bounded by a zero-floor score rule.
* Hardened APIs and data integrity with JWT/bcrypt authentication, Zod input validation, attempt-ownership checks, compound MongoDB indexes, and Helmet/rate-limiting middleware.


