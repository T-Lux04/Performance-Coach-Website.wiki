# 📄 Feature: Personalized Dashboard

## 1. Overview
- **Feature Name:** Personalized Dashboard
- **Owner:** Ewan Hughes
- **Date Created / Updated:** [16/09/2025]
- **Purpose:** To reduce Ewan's work load and centralize his admin work into one place.
- **Expected Impact:** This will help automate and reduce admin work which was previous delt with emails and third-party resources. Creating business value by reducing time-consuming work which can be delegated into more valuable sectors of the business.

---

## 2. Feature Description
- **Summary:** Ewan would like his clients to login and see a personalized dashboard with their training programs and schedule with a calendar showing upcoming lessons. Ewan would also like an admin dashboard which will allow him to drag and drop pdf's into a selected client for training programs. He would also like to add and alter lessons/sessions for each client. 
- **Key Capabilities:**  
  - Client can view training programs on/off court.
  - Client can view their session/lesson schedule via a calendar  
  - Admin can alter and add PDF training programs into on/off court training program section
  - Admin can alter and add lessons/sessions to clients schedule on specific dates
- **Scope:**  
  - **In Scope:** [What’s included] TBC 
  - **Out of Scope:** [What’s excluded] TBC

---

## 3. User Flow
- **Entry Points:**  
  - TBC through discussion between teams and Ewans input. Potentials:
     - From navigation/menu  
     - Via CTA/button  

- **Step-by-Step Journey:**  
  1. User does logs in 
  2. System responds with authentication and then appropriate redirect to personal dashboard or incorrect credentials 
  3. User proceeds to view training programs and schedule. 

- **Flow Diagram:**  
  > To be Created...
---

## 6. Acceptance Criteria
- **Functional Requirements:**  
  - [ ] Client can log into personal dashboard with correct credentials  
  - [ ] Client can view training programs via PDFs in the on/off section
  - [ ] Client can view training schedule via a calendar  
  - [ ] Admin can view each client's schedule and training programs
  - [ ] Admin can Add/Alter client's schedule and training programs


- **Non-Functional Requirements:**  
  - Performance: 
      - [ ] Response time for requests in under 200ms
      - [ ] PDF upload in less than 10 seconds
  - Security:
      - [ ] Authorization required to access dashboard
      - [ ] JWT Cookies required
      - [ ] Bycrypt for encrypted passwords
      - [ ] Injection prevention
      - [ ] CSRF prevention
      - [ ] 2FA
      - [ ] Back-up database weekly/monthly
  - Accessibility:
      - [ ] Use dyslexic safe font
      - [ ] Readable font size for impaired vision
      - [ ] Coherent colors for readability
      - [ ] Ensure image/button descriptions

---

## 7. Risks 
- **Known Risks/Limitations:**  
  - unauthorized access 
  - GDPR regulations
  - Leakage of personal data
  - loss of database

---

## 8. Rollout Plan
- **Release Strategy:** [Beta, staged rollout, full launch]  
- **Monitoring & Analytics:** [How success will be measured]  
- **Training/Docs:** [Any internal or external documentation needed]  

---

## 9. Open Questions
- [ ] How will we connect the login page to the home page? 
- [ ] How many sections will be on the dashboard?
- [ ] How will clients have an account? Register or account given by admin and password change required?

---

## 10. Next Steps
- **Action Items:** Split feature into small issues  
- **Milestones:** Deadline: 30th October 2025   
- **Owners:** TBD
