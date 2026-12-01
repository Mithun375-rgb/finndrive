# FinDrive — Student Financial Literacy & Scholarship Intelligence Platform 🎓💸

> **FinDrive** was built with a clear mission: **Every student must know the fundamental knowledge of Finance and Management, and never miss out on eligible scholarships due to lack of awareness or clunky portals.**

FinDrive 2.0 elevates the project from an early prototype into a production-grade, fast, modular web application equipped with an intelligent eligibility radar, a 50/30/20 student budgeting suite, and an interactive financial academy.

---

## 🌟 Key Pillars & What's New in 2.0

### 1. 🎯 Intelligent Scholarship Radar & Dynamic Match Scoring
- **Dynamic Eligibility Engine**: Computes custom **Match Scores (0–100%)** calibrated directly against the student's profile (Education Level, Field of Study, CGPA, Annual Household Income, and Category/Gender).
- **Clear Match & Mismatch Reasons**: Tells students *exactly why* they qualify or which criteria need attention (e.g. *"CGPA 8.4 meets minimum 7.5 requirement"*).
- **Verified National & Global Grants**: Features verified schemes (Reliance Foundation, Adobe India Women-in-Technology, NSP Central Sector, Tata Trusts, HDFC Badhte Kadam, Narotam Sekhsaria).
- **Urgency Radar**: Real-time days remaining countdown with visual closing-soon alerts.
- **Direct Official Portal Integration**: Zero middlemen; directs students straight to authentic application forms.

### 2. 📋 Scholarship Kanban Pipeline & Document Vault
- **5-Stage Application Kanban**: Move opportunities through *Shortlisted → Preparing Documents → Submitted → Interview/Review → Awarded 🎉*.
- **Interactive Document Checklist**: Tracks essential paperwork (Marksheets, Income Certificate, Bonafide Letter, Dean Recommendation, SOP) per scholarship so applications never get disqualified on technicalities.
- **Persistent Notes**: Store references, application numbers, and submission dates.

### 3. 📚 Student Finance & Management Academy
- **4 Structured Real-World Tracks**:
  1. *Foundations of Student Money & Smart Budgeting* (The 50/30/20 rule, plugging invisible UPI leaks, building a ₹10,000 emergency buffer).
  2. *Student Loans, Credit Scores & Debt Traps* (Moratorium mechanics, compound vs. simple interest, avoiding predatory BNPL/loan apps).
  3. *Investing 101 & The Miracle of Compounding* (Index funds, SIP mechanics, beating 6% inflation, starting with just ₹500/month).
  4. *Salary Slips, Taxes & Financial Governance* (Decoding CTC vs. Take-home pay, Nil-ITR filing benefits for study abroad visas, PAN setup).
- **Interactive Gamified Quizzes**: Instant answer feedback with senior-developer conceptual explanations and student XP rewards.

### 4. 💰 Student Cashflow & 50/30/20 Budget Planner
- **Student Allowance & Inflow Tracker**: Monitor monthly pocket money, freelancing, and stipend cashflows.
- **Visual 50/30/20 Rule Comparison**: Real-time visual comparison between ideal allocations and actual student living expenses.
- **Instant Health Score (0–100)**: Dynamic financial wellness evaluation with actionable advisor recommendations.
- **Expense Logger**: Quick-log expenses with categorization (Food & Mess, Transit, Books, Tech Subscriptions, Outings).

### 5. 🧮 Student Financial Calculator Suite
- **Pocket SIP & Compounding Simulator**: Visualizes how small monthly student investments scale over 1–30 years.
- **Education Loan EMI & Moratorium Calculator**: Shows how paying simple monthly interest during college saves lakhs in capitalized compound interest.
- **50/30/20 Quick Calculator**: Instantly splits any allowance into Needs, Wants, and Savings buckets.

### 6. 🔒 General Authentication & Security Subsystem
- **Full Auth Gate**: Sign In, Student Registration, and Password Reset / Recovery.
- **Interactive Password Strength Meter**: Live evaluations of password complexity (length, uppercase, digits, symbols) with visual progress bars.
- **Tokenized 7-Day Sessions**: Persistent session management backed by encrypted tokens in local storage.
- **Instant Demo Student Sign-In**: 1-click test button for instant review (`Mithun • NIT`).
- **Security & 2FA Settings Modal**: Manage active sessions, change passwords, and simulate Two-Factor Authentication.

### 7. ⚡ Supabase Cloud Database Integration
- **Live Supabase Endpoint**: Connected to `https://dyzrqahgctjkzeebommc.supabase.co`.
- **Supabase Auth Engine**: Real `signUp`, `signInWithPassword`, session restoration via `@supabase/supabase-js`.
- **Database Schema**: Full PostgreSQL migration in `supabase/schema.sql` for:
  - `public.profiles` (Student profile, CGPA, income tier)
  - `public.tracked_applications` (Kanban pipeline & documents checklist)
  - `public.transactions` (Cashflow ledger entries)
  - `public.course_progress` (Academy XP and module quiz scores)
  - Row Level Security (RLS) policies for complete student data isolation.

---

## 🛠️ Architecture & Tech Stack

| Layer | Technology |
|---|---|
| **Framework** | React 18 + TypeScript (Strict Type Safety) |
| **Bundler & Build Tool** | Vite 5 (Sub-second HMR & optimized production rollup) |
| **Styling & Design System** | Tailwind CSS 3.4 with custom FinTech color palette |
| **Icons & Micro-interactions**| Lucide React |
| **State & Persistence** | React Context + Reactive LocalStorage Engine |
| **Eligibility Math** | Custom multi-factor weighted matching algorithm |

---

## 🚀 Getting Started

### 1. Development Server
To start the live development server with Hot Module Replacement (HMR):
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser.

### 2. Production Build
To run a strict TypeScript check and compile the production bundle:
```bash
npm run build
```

### 3. Production Preview
To preview the generated production build locally:
```bash
npm run preview
```

---

## 📁 Clean Codebase Organization

```
FinDrive/
├── src/
│   ├── types/
│   │   └── index.ts                 # Clean TypeScript models
│   ├── data/
│   │   ├── scholarshipsData.ts      # Curated, verified national/global scholarships
│   │   ├── coursesData.ts           # 4 practical student finance tracks & quizzes
│   │   └── mockBudgetData.ts        # Starter student profile & cashflows
│   ├── utils/
│   │   ├── eligibilityMatcher.ts    # Multi-variable eligibility calculation engine
│   │   ├── calculators.ts          # SIP, Education Loan EMI & 50/30/20 math
│   │   ├── formatters.ts           # INR currency, date countdowns
│   │   └── storage.ts              # Robust LocalStorage engine
│   ├── context/
│   │   └── AppContext.tsx          # Central state management & hooks
│   ├── components/
│   │   ├── layout/                 # Navbar, responsive Sidebar & Mobile Drawer
│   │   ├── dashboard/              # Student Hub Overview & Deadline Alerts
│   │   ├── scholarships/          # Scholarship List, Card, Modal & Kanban Tracker
│   │   ├── finance/                # 50/30/20 Budget Planner & Expense Logger
│   │   ├── academy/                # Course Catalog, Lesson Viewer & Interactive Quiz
│   │   ├── calculators/            # SIP, Loan EMI & Budget Calculators
│   │   └── profile/                # Calibration Modal for GPA, Degree & Income
│   ├── App.tsx                     # Main layout & router orchestration
│   ├── main.tsx                    # React DOM entrypoint
│   └── index.css                   # Tailwind styles & theme variables
├── package.json
├── tsconfig.json
├── vite.config.ts
└── tailwind.config.js
```

---

## 🔮 Future Scalability Roadmap (Backend Ready)
- **Supabase / PostgreSQL Integration**: App state is decoupled so switching from `localStorage` to Supabase Auth and database tables requires zero UI refactoring.
- **Automated Web Scraper / RSS Pipeline**: Regularly update scholarship deadlines from government portals (NSP, Buddy4Study, university boards).
- **Direct PDF/Bonafide OCR Scanner**: Auto-extract GPA and income from marksheets and certificates.

