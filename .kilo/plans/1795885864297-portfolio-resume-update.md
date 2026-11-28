# Portfolio Website Update Plan

## Goal
Update the portfolio website (index.html) to match the latest resume (Resume_v2) exactly, discarding any extra content not in the resume.

---

## Required Changes

### 1. Hero Section (lines 105-115)
- **Current**: "Shamim Al Mamun" with no subtitle
- **New**: Add subtitle "Software Engineer | AI/ML & Backend Engineer" below name

### 2. About Section (lines 118-164)
- **Summary paragraph** (line 122-124): Replace with new resume summary emphasizing Backend Systems, AI/ML, Computer Vision, scalable enterprise platforms, production-grade AI models, CV optimization, Samsung patent co-inventor, AI & Software Architecture certifications
- **Profile description** (lines 135-137): Update to match new summary
- **Personal info**: Keep existing (birthday, website, phone, city, age, degree, email, consultancy)
- **Longer bio** (lines 156-158): Replace with updated version reflecting AI/ML focus

### 3. Skills Section (lines 213-293) - **MAJOR RESTRUCTURE**
**Current structure**: Progress bars with percentages for HTML/CSS, JavaScript, ReactJS, Java/Kotlin, NodeJS/Express, Python/Django, Database, Git/Linux

**New structure** (4 categories from resume):
- **Languages**: Python, Kotlin, C++, Java, JavaScript, SQL
- **AI/ML & CV**: PyTorch, OpenCV, FastSAM, NLP, Transformers
- **Backend & Web**: Spring Boot, Django, FastAPI, Next.js, Vue.js, React
- **Databases & Tools**: PostgreSQL, MongoDB, Oracle, Docker, Git

**Decision needed**: Keep progress bars or switch to tag/cloud format? Resume doesn't show proficiency percentages.

**Recommendation**: Replace progress bars with categorized skill tags (more modern, matches resume format). Remove percentage claims not in resume.

### 4. Resume Section (lines 297-395)

#### Summary (lines 313-323)
- Update to new resume summary with AI/ML focus, patent, certifications

#### Education (lines 325-346)
- BUET: Add "RISE Research Award for undergrad thesis on Computer vision" (already partially there)
- Rajshahi Cadet College: Keep as-is (matches)

#### Professional Experience (lines 350-388) - **UPDATE ALL THREE ROLES**
**Samsung R&D** (lines 352-360): Replace bullets with:
- Architected scalable backend services & web apps for SmartThings platforms (SmartThings Pro, LoungeX) using Kotlin, Spring Boot, Next.js, and Vue.js
- Co-invented patent "Lightweight and efficient way of portrait photography" (awarded A1 rating by Samsung Research IP HQ) focused on mobile CV optimization
- Developed AI PoCs & conversational chatbots; passed Samsung AI Foundational Skill Exam and Samsung Software Professional Test

**Apploye Ltd** (lines 362-370): Replace bullets with:
- Engineered full-stack features and REST APIs for workforce management software using Django and ReactJS

**Peytosoft** (lines 372-380): Replace bullets with:
- Built responsive client dashboards integrated with Spring Boot microservices

#### Community Involvement (lines 382-388)
- Update to match resume: "BAGG — Public Library: Founder of this public library to facilitate education, having more than 500 members"

#### **ADD NEW: Thesis Section**
- Add after Education or Professional Experience: "Leveraging Quantitative Analysis for Severity Assessment of Knee Osteoarthritis (2023–24)"

### 5. Portfolio Section (lines 399-488)
**Update existing projects:**
- **DisasterShield**: Update tech to "FastAPI & Angular" (currently says AngularJS and FastAPI)
- **Vitti360**: Keep as-is
- **JMMS**: Keep as-is
- **Institutional Library**: Keep as-is
- **Sorboraho**: Keep as-is
- **Public Library Initiative**: Update description to match resume: "BAGG — Public Library: Founder of this public library to facilitate education, having more than 500 members"

**Add new project:**
- **Machine Learning from Scratch**: K-Rank Approximation, Logistic Regression and Adaboost, Feed forward neural network implementation, Dimensionality reduction & EM algorithm [GitHub link]

### 6. Services Section (lines 494-564)
Consider updating to reflect AI/ML specialization. Current services are generic.

**Recommendation**: Update service descriptions to include AI/ML, Computer Vision, Backend Architecture

### 7. Documents/Navigation (lines 74-76)
- Update resume link from `Resume_Shamim_Al_Mamun.pdf` to `Resume_v2_Shamim_Al_Mamun.pdf`

---

## Implementation Order
1. Hero section subtitle
2. About section (summary + bio)
3. Skills section (complete restructure)
4. Resume section (experience bullets + thesis)
5. Portfolio section (update + add ML project)
6. Services section (refresh)
7. Navigation document link

---

## Decisions Confirmed

1. **Skills format**: ✅ Replace progress bars with categorized skill tags (4 categories from resume)
2. **Thesis placement**: ✅ Separate "Thesis" subsection after Education in Resume section
3. **GitHub links**: ✅ Use placeholder links for thesis and ML projects (user will provide later if needed)
4. **Patent detail**: ✅ Include full patent name in Samsung experience
5. **Services section**: Light update to reflect AI/ML & Backend specialization

---

## Validation
- Verify all resume content is represented
- Check no old/extra content remains
- Test responsive layout after skills restructure
- Ensure document link works