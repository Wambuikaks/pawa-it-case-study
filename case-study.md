# Technical Product Manager Case Study – Pawa IT

## 1. High-Level Review
- **Code Quality Score:** 6/10  
  The project demonstrates working knowledge of FastAPI, Next.js, and TailwindCSS. However, the codebase lacks unit tests, detailed documentation, and consistent error handling. Folder structure is functional but not fully production-ready.

- **Production Readiness:** Needs Work  
  The application can run locally but would require significant improvements (tests, CI/CD, better error handling, monitoring setup) before being safe for production.

- **Technical Strengths:**
  1. Correct use of FastAPI for backend routing and LLM integration.
  2. Clear separation of frontend (Next.js + Tailwind) and backend services.
  3. Demonstrates understanding of async API calls and modern frameworks.

- **Technical Concerns:**
  1. No automated testing or CI/CD pipelines to ensure reliability.
  2. Error handling is minimal – failed LLM calls may crash or return unclear errors.
  3. Lack of documentation, making onboarding for other developers harder.

---

## 2. Backend Review (FastAPI)
- **Code Quality:** Generally readable and uses FastAPI idioms correctly, but lacks docstrings, comments, and modular organization for scalability.
- **Adherence to Stack Requirements:** Met. Backend uses Python with FastAPI; frontend uses Next.js and TailwindCSS as specified.
- **Technical Implementation:** LLM integration is working, but the abstraction is limited (no provider-agnostic design). Backend and frontend communicate, but without strong validation.
- **Error Handling:** Very minimal. Errors from the LLM are not gracefully handled or logged for debugging.

---

## 3. Product Management Perspective

### Improvement 1: Input Validation
- **Technical Issue:** API accepts empty or malformed queries without validation.  
- **Product Impact:** Poor UX and unnecessary LLM costs.  
- **Implementation:** Add Pydantic models to validate requests in FastAPI and return clear errors.  
- **Priority:** High – directly affects usability and operational costs.

### Improvement 2: Logging & Monitoring
- **Technical Issue:** No structured logging or monitoring for API/LLM usage.  
- **Product Impact:** Makes debugging issues difficult and prevents cost tracking.  
- **Implementation:** Integrate logging libraries (e.g., Python’s `logging`) and add basic metrics tracking (response time, errors, token usage).  
- **Priority:** High – essential for production reliability.

### Improvement 3: Testing Coverage
- **Technical Issue:** No automated tests or CI/CD pipeline.  
- **Product Impact:** Higher risk of introducing bugs when scaling or refactoring.  
- **Implementation:** Introduce pytest unit tests for API endpoints and GitHub Actions for CI/CD.  
- **Priority:** Medium – not blocking MVP, but necessary for scaling.

---

## 4. Production Deployment Planning

- **Scalability Concerns:** At 1000+ concurrent users, the application would face LLM rate limits, API bottlenecks, and possible backend performance degradation due to lack of caching and load balancing.

- **Cost Optimisation:**
  - Cache repeated queries/responses.
  - Limit maximum input length to reduce token costs.
  - Explore fine-tuning or smaller open-source LLMs for common queries.

- **Monitoring & Analytics:**
  - Request latency and error rates.
  - Token usage and associated costs.
  - User retention and conversation completion rate.

---

## 5. Developer Feedback (150–200 words)

Hi NM, thank you for your submission and solid effort on this task. You demonstrated strong technical ability in setting up a full-stack project with FastAPI, Next.js, and TailwindCSS, as well as successfully integrating an LLM. The separation between backend and frontend is clear, and your use of modern frameworks shows you are comfortable with current development practices.

That said, there are areas that need improvement to bring this closer to production quality. The main gaps are around error handling, testing, and documentation. For example, failed LLM calls should be caught and surfaced as user-friendly error messages, while input validation will prevent poor queries from consuming tokens. Automated tests and CI/CD integration will help catch issues early and give confidence as we scale the product. Adding structured logging and basic analytics will also make the application much easier to operate in production.

Next steps for your professional development would be to strengthen your skills in production-readiness practices: testing, monitoring, and system design for scale. Overall, this is a strong foundation that aligns with our product goals of delivering reliable, cost-efficient, and user-friendly AI-powered applications.

---

## 6. Sprint Planning

**Chosen Task: Option B – Refactor and optimize the existing AI product backend APIs.**

**Justification:** NM has shown strong ability in setting up backend services and integrating with an LLM, but needs to improve in robustness, scalability, and production best practices. By assigning him to refactor and optimize backend APIs, he can strengthen skills in validation, error handling, logging, and testing. This task matches his current skill level (familiarity with FastAPI and API design) while pushing him toward best practices needed for production systems. Once he demonstrates confidence here, he can move on to leading larger features such as customer-facing chatbots or external integrations.
