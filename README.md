# Indaphar 92 - Professional Pharmaceutical Homepage ## Project Requirements Document (PRD) 
**Project Start Date:** February 20, 2026   
**Client:** Indaphar 92, DRCongo Pharmaceutical Company   **Objective:** Build a professional, mature homepage for replication on Wix platform 
--- 
## Original Problem Statement 
Build a homepage for Indaphar 92, a pharmaceutical company based in DRCongo with the following requirements: 
-	**Primary Colors:** Navy, Red, White with Green accents - **Content:** Bilingual (French & English) with language switcher 
-	**Reference Site:** https://www.indaphar92.com (improve overall look, keep content but refine) 
-	**Platform Goal:** Built for easy copy/paste or replication on 
Wix 
--- 
## User Personas 
1.	**Healthcare Professionals** - Doctors, pharmacists looking for reliable pharmaceutical distribution 
2.	**Healthcare Facilities** - Hospitals, clinics seeking pharmaceutical suppliers 
3.	**Individual Customers** - People seeking health information and contact details 4. **Business Partners** - Potential distributors and partners 
--- 
## Core Requirements (Static) 
### Functional Requirements 
1.	**Bilingual Support:** French (default) and English with toggle button 
2.	**Responsive Design:** Mobile, tablet, and desktop optimized 
3.	**Contact Form:** With email integration capability 
4.	**Newsletter Subscription:** Email capture for marketing 
5.	**Smooth Navigation:** Scroll-to-section functionality 
### Design Requirements 
1.	**Color Scheme:**  
-	Primary: Navy (#001f3f) 
-	Accent: Red (#dc2626) 
-	Base: White (#ffffff) 
-	Secondary: Green (#16a34a) 
2.	**Professional Aesthetic:** Mature, trustworthy, clean design 
3.	**High-Quality Images:** Professional pharmaceutical imagery 4. **Modern UI:** Smooth transitions, hover effects, professional typography 
### Content Sections 
1.	**Hero Section:** Welcome message, tagline, mission statement, CTA 
2.	**About Section:** Company history (40+ years), commitment, statistics 
3.	**Products/Services:** 4 main service categories 
4.	**Testimonials:** 3 customer testimonials   
5.	**Contact Section:** Form + contact information (phones, emails, addresses, hours) 6. **Footer:** Brand info, social links, newsletter subscription 
--- 
## What's Been Implemented 
### Phase 1: Frontend with Mock Data (February 20, 2026) ✅ 
#### Components Created 
-	`Header.jsx` - Fixed navigation with language switcher + logo 
-	`Hero.jsx` - Full-screen hero with overlay and CTA 
-	`About.jsx` - Company history + statistics cards 
-	`Products.jsx` - 4-column service grid (homepage) 
-	`ProductsPage.jsx` - **NEW: Dedicated products catalog page** 
-	`Testimonials.jsx` - 3-column testimonial cards 
-	`Contact.jsx` - Contact form + info cards 
-	`Footer.jsx` - Brand info, social links, newsletter form + logo 
#### Supporting Files 
-	`contexts/LanguageContext.js` - Bilingual FR/EN toggle functionality 
-	`data/mockData.js` - All content in French & English + mock form handlers 
-	`data/productsData.js` - **NEW: 56 pharmaceutical products with categories** - `styles/indaphar.css` - Complete custom styling (2500+ lines) 
#### Features Implemented 
✅ **Logo Integration** - Official Indaphar 92 logo in header & footer   
✅ **Poppins Font** - Professional font pairing with decorative logo   
✅ **Products Catalog Page** - 56 products alphabetically sorted   
✅ **Product Filtering** - 10 category filters (Antibiotics, 
Analgesics, etc.)   
✅ **Product Search** - Real-time search functionality   
✅ **Bilingual Products** - FR/EN support for all product data   
✅ Bilingual content switching (FR/EN)   
✅ Smooth scroll navigation + React routing   
✅ Professional pharmaceutical images (5 high-quality from 
Unsplash/Pexels)   
✅ Contact form (MOCK - frontend only)   
✅ Newsletter subscription (MOCK - frontend only)   
✅ Responsive design (mobile, tablet, desktop)   
✅ Professional color scheme (Navy, Red, White, Green)   
✅ Hover effects and transitions   
✅ Social media links (Facebook, LinkedIn) 
#### Product Categories (10) 
1.	**Antibiotiques** (6 products) 
2.	**Analgésiques et Antipyrétiques** (5 products) 
3.	**Médicaments Cardiovasculaires** (7 products) 
4.	**Gastro-intestinaux** (6 products) 
5.	**Système Respiratoire** (6 products) 
6.	**Dermatologie** (5 products) 
7.	**Antidiabétiques** (4 products) 
8.	**Vitamines et Suppléments** (7 products) 
9.	**Antiparasitaires** (5 products) 
10.	**Pédiatrie** (5 products) 
**Total: 56 pharmaceutical products** 
#### Technical Stack 
-	React 19.0.0 
-	React Router DOM 7.5.1 
-	Lucide React (icons) 
-	Context API (language management) 
-	CSS3 (custom styling, no component library conflicts) 
--- 
## API Contracts & Integration Plan 
### Email Service Integration (SendGrid) 
**Endpoint:** `/api/contact`   
**Method:** POST   
**Request Body:** 
```json 
{ 
  "firstName": "string", 
  "lastName": "string", 
  "email": "string", 
  "message": "string" 
} 
``` 
**Response:** 
```json 
{ 
  "status": "success", 
  "message": "Email sent successfully" 
} 
``` 
**Endpoint:** `/api/newsletter/subscribe`   
**Method:** POST   
**Request Body:** 
```json 
{ 
  "email": "string" 
} 
``` 
### Mock Data to Remove 
-	`mockData.js` - `submitContactForm()` function 
-	`mockData.js` - `subscribeNewsletter()` function 
### Integration Playbook SendGrid integration playbook received for email functionality. --- 
## Prioritized Backlog 
### P0 - Critical (Next Phase) 
-	[ ] **Backend Development:** FastAPI endpoints for contact form 
-	[ ] **SendGrid Integration:** Email sending for contact submissions 
-	[ ] **Database Setup:** Store contact form submissions in MongoDB 
-	[ ] **Newsletter Backend:** Store email subscriptions 
### P1 - Important 
-	[ ] **Form Validation:** Server-side validation 
-	[ ] **Rate Limiting:** Prevent spam submissions 
-	[ ] **Email Templates:** Professional HTML email templates 
-	[ ] **Admin Dashboard:** View submitted contacts 
-	[ ] **Analytics Integration:** Track user interactions 
### P2 - Nice to Have 
-	[ ] **reCAPTCHA:** Bot protection 
-	[ ] **Auto-responder:** Confirmation emails to users 
-	[ ] **File Upload:** Attach files in contact form 
-	[ ] **Live Chat:** Customer support widget 
-	[ ] **Product Catalog:** Detailed pharmaceutical products page 
-	[ ] **Blog Section:** Health tips and company news 
-	[ ] **Multi-language CMS:** Easy content management 
--- 
## Known Issues & Notes 
1.	**Preview URL Issue:** The external preview URL (indaphar-92hg56.preview.emergentagent.com) shows "Preview Unavailable" due to infrastructure/routing issue. However, `localhost:3000` works perfectly. 
    
2.	**Mock Data:** Contact form and newsletter currently use mock functions with console logging. Backend integration needed for production. 
3.	**Wix Compatibility:** Code is structured in clean, sectionbased components for easy Wix migration. CSS uses standard properties compatible with Wix. 
--- 
## Next Action Items 
1.	**Immediate:** User should verify design on localhost:3000 or resolve preview URL issue 
2.	**Phase 2:** Implement backend (FastAPI + MongoDB + SendGrid) 
3.	**Phase 3:** End-to-end testing with real email delivery 
4.	**Phase 4:** Optimize for Wix migration 
--- 
## Technical Notes 
### Color Variables (CSS) 
```css 
--navy: #001f3f 
--red: #dc2626 
--white: #ffffff 
--green: #16a34a 
``` 
### Professional Images Used 
1.	Hero: Laboratory professional (Unsplash) 
2.	About: Female pharmacist (Pexels) 
3.	Laboratory precision (Unsplash) 
4.	Organized medicine display (Unsplash) 
5.	Modern warehouse operations (Pexels) 
### Dependencies Added None - All required packages already in package.json 
--- 
**Last Updated:** February 20, 2026   
**Status:** Phase 1 Complete (Frontend with Mock Data)   
**Next Milestone:** Backend Development 
