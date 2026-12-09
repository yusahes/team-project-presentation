# B03 & B05 – Modern Web Application Architecture: MVC, Layered Design, and Supabase (BaaS)

## Authors & Team Members
- **Daria Dolzhenko** - Student ID: `79825` (Proposed Topic: `B03 – MVC and Layered Architecture`)
- **Andrii Kryvonosiuk** - Student ID: `79756` (Proposed Topic: `B05 – Supabase and Backend-as-a-Service`)

## Submission Links
- **GitHub Repository:** `https://github.com/yusahes/team-project-presentation`
- **YouTube Recording:** `https://youtu.be/TODO_ADD_YOUTUBE_LINK`
- **PowerPoint Presentation (.pptx):** `https://github.com/yusahes/team-project-presentation/blob/main/MVC-Layered-Architecture-and-Supabase.pptx`

## Overview & Learning Objectives
This presentation combines two foundational software engineering topics (**B03: MVC and Layered Architecture** and **B05: Supabase and Backend-as-a-Service**) to explain how modern web applications are structured, built, and scaled.

By the end of this presentation, learners will be able to:
1. Explain the principle of **Separation of Concerns (SoC)** and how **Model–View–Controller (MVC)** divides UI, request handling, and domain data.
2. Design a clean **4-Layer Backend Architecture** (Controller/Presentation, Service/Business Logic, Repository/Persistence, and Database) using DTOs and dependency rules.
3. Identify common architectural anti-patterns (such as Fat Controllers and leaking database entities) and refactor them cleanly.
4. Understand **Backend-as-a-Service (BaaS)** concepts and core **Supabase** components (Managed PostgreSQL, PostgREST auto-generated APIs, Authentication, Row Level Security, Storage, and Realtime).
5. Compare a custom layered backend with a BaaS approach and choose the right architecture for real-world scenarios.

## Presentation Outline
- **Part 1 — MVC and Layered Architecture (Daria Dolzhenko, ID: 79825)**
  1. Title Slide & Team Identification
  2. Agenda & Learning Objectives
  3. Why Software Architecture Matters (Spaghetti Code vs. Separation of Concerns)
  4. Model–View–Controller (MVC): Roles & Data Flow Diagram
  5. Server-Side MVC vs. Modern REST API + SPA Frontend
  6. Layered Architecture Overview (4-Tier Design)
  7. Deep Dive into Layers: Controller, Service, Repository & Database
  8. Practical Task & Code Walkthrough: Creating a Task (`POST /api/tasks`) with DTOs
  9. MVC vs. Layered Architecture: Comparison Matrix
  10. Common Anti-Patterns & Refactoring Exercise
- **Part 2 — Supabase and Backend-as-a-Service (Andrii Kryvonosiuk, ID: 79756)**
  11. Transition: From Custom Backend Layers to Backend-as-a-Service (BaaS)
  12. What is BaaS? Traditional Backend vs. BaaS Responsibility Split
  13. Introduction to Supabase: Open-Source Firebase Alternative on PostgreSQL
  14. Supabase Architecture & Core Modules Overview
  15. Database & Auto-Generated REST API (PostgREST) with Practical Examples
  16. Authentication & Row Level Security (RLS) Policies Explained
  17. Storage, Realtime Subscriptions & Edge Functions
  18. Practical Task Walkthrough: Building a Task Manager Flow with Supabase
  19. Architecture Decision Matrix: Custom Layered Backend vs. Supabase BaaS
  20. Summary, Key Takeaways & References

## Individual Contributions
- **Daria Dolzhenko (79825):** Designed Part 1 covering MVC and Layered Architecture (Slides 1–10), created architectural flow diagrams, prepared Java/REST layered code examples and refactoring tasks, wrote Speaker Notes for Part 1, set up the main GitHub repository, and recorded Part 1 of the video presentation.
- **Andrii Kryvonosiuk (79756):** Designed Part 2 covering Supabase and Backend-as-a-Service (Slides 11–20), prepared SQL/RLS policy examples, REST API request/response walkthroughs, and architecture comparison scenarios, wrote Speaker Notes for Part 2, and recorded Part 2 of the video presentation.

## Repository Structure
- `MVC-Layered-Architecture-and-Supabase.pptx` — Complete editable PowerPoint presentation with detailed speaker notes.
- `README.md` - Team information, student IDs, outline, individual contributions, and submission links.

## Sources & References
- Martin Fowler, *Patterns of Enterprise Application Architecture* (Addison-Wesley).
- Mark Richards, *Software Architecture Patterns* (O'Reilly Media).
- Spring Framework Documentation - *Web MVC & Layered Design*: https://docs.spring.io/
- Supabase Official Documentation - *Architecture, Auth, RLS & PostgREST*: https://supabase.com/docs
- PostgreSQL Official Documentation - *Row Security Policies*: https://www.postgresql.org/docs/

## Video Presentation (40+ min)
- **Watch on YouTube:** https://youtu.be/ВАШ_ID_ВИДЕО
- **Slides file:** [MVC-Layered-Architecture-and-Supabase-v4.pptx](./MVC-Layered-Architecture-and-Supabase-v4.pptx)
