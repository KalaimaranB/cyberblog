---
title: "Software 💻"
intro: |
  # My Software Journey
  I first got into programming through curiosity rather than formal instruction. Back in grade 4 or 5, I was exploring Khan Academy and discovered the Computer Programming in JavaScript tutorials. I spent hours experimenting, debugging (often chasing down a missing bracket or semicolon), and creating small projects. This curiosity soon turned into a passion I wanted to share, leading me to start my first coding club in grade 6 to teach my peers the basics of programming.

  As I went through high school, I began applying my software skills to classwork. I built tools like Atoms 2! and Meiosis Explainer to automate repetitive assignments and visualize biological processes. Through these early projects, I learned the importance of writing modular, reusable code using object‑oriented principles—often after having to completely rebuild inefficient first attempts. Over time, I expanded my skills into Unity, Blender, and basic game design, which set me up for more ambitious projects.

  Now at UBC as a Biomedical Engineering student, I continue to integrate programming into my studies and work. Protein Analyzer was one of my first projects to support biomedical research, automating parts of the manual research we performed in BMEG courses. I also completed my first formal computer engineering courses, APSC 160 and CPEN 221, where I gained a strong foundation in software design, documentation, and optimization. I then applied these skills at the MEDIC Foundation, developing a web application to connect volunteers with seniors in the Lower Mainland, bridging my passion for software and biomedical impact.

  Since then my work has grown well past class projects. In March 2026 I founded **Karcytics**, a lab-data analysis platform that is now used in a UBC lab course, and in September 2026 I started an eight-month software engineering co-op at **Amgen**. Both are built the way I now work: I direct AI coding agents to write the code, and I hold their output to a high bar with tests, linters and review. My recent work is first below, followed by projects from early high school onward.

  
featured:
  - title: "Karcytics"
    meta: "Founder & Lead Developer · March 2026 – present"
    link: "https://karcytics.ca"
    description: |
      [**Karcytics**](https://karcytics.ca) is a cross-platform desktop suite (Python, PySide6/Qt) for analysing biology lab data without the learning curve of commercial tools: a hub app with installable analysis modules, a plugin store, a public website and documentation. It is used in UBC's Molecular Immunology and Virology Laboratory course, and a University of Toronto course is considering adopting it. I lead a small team of 2–4 people across 9 repositories (~230k lines of Python and ~3,200 automated tests), all built through AI coding agents.

      - **Flow cytometry module (my main one):** reads FCS 2.0–3.1 files, computes compensation from single-stain controls, applies Logicle transforms and supports hierarchical gating. FlowSOM, PhenoGraph and UMAP find cell populations; *Sample Lens* checks a student's gates against those clusters; *Auto Gating* places editable gates and records why; and six guided *Academy* courses check each step a student takes.
      - **SDK and trust chain:** plugins run in isolated processes and are signed with Ed25519 over Merkle-tree hashes. A conformance linter, `doctor`, runs in pre-commit, in CI and as a hook on the coding agent itself, and every release is signed.
      - **Backend on Cloudflare:** three TypeScript Workers (licensing, an admin portal and a file service) over a D1 database. The admin portal sits behind Cloudflare Access with server-side token checks, per-page roles and an audit log. Storage sits behind a usage meter that fails closed. A scheduled Workflow pulls GitHub, Sentry and Cloudflare data every 15 minutes, and a Slack bot keeps the team on track.

  - title: "Amgen"
    meta: "Software Engineer Co-op, Large Molecule Discovery · Burnaby, BC · September 2026 – April 2027"
    description: |
      I'm one of two co-ops who are the primary developers on my team's Dash web apps, which help scientists get at instrument data after it has been processed in Benchling and loaded into Amgen's Databricks warehouse. I co-built a chromatogram viewer (optimizing its SQL and adding image and PowerPoint exports), turned the team's design kit into one shared component library across 7–8 repositories, and own the migration of all of the team's apps to AWS (ECS, CloudFormation and GitLab CI) through dev, test and prod. We work in two-week agile sprints with scientists, a product owner and a business analyst.

  - title: "CyberCouncil"
    meta: "Personal project · October – December 2025"
    link: "https://github.com/KalaimaranB/CyberCouncil"
    description: |
      [**CyberCouncil**](https://github.com/KalaimaranB/CyberCouncil) is an AI assistant for security work that routes tasks between local Ollama models and hosted API models, keeps long-session memory in a ChromaDB vector database, and maps attack surfaces as NetworkX graphs.

languages:
  - id: "javascript"
    name: "JavaScript"
    icon: "/images/software/javascript-logo.png"
    projects:
      - title: "Atoms 2!"
        image: "/images/software_projects/Atoms2-draft.png"
        position: "left"
        description: |
          This JavaScript program, [**Atoms 2!**](https://www.khanacademy.org/computer-programming/atoms-2/4806615009820672), was built by me in grade 9 during our chemistry unit in high school. Many of the homework assignments were quite repetitive and so I thought it would be useful to create a tool that could automate some of my work. This project is able to draw an animated Bohr model for many elements, and provide detailed information on each. It can also generate the proper formula for 2 element compounds. As this project is relatively old, it does not follow best principles, but demonstrates my strong understanding of logic, efficient data storage and passion for automation. 

      - title: "Tanks!"
        image: "/images/software_projects/Tank-Game.png"
        position: "left"
        description: |
          This was one of my final javasript programming projects, [**Tanks!**](https://www.khanacademy.org/computer-programming/tank-game/5479020008800256). The previous version had many repetitive components and started to lag after the LOC reached 2k. This edition is far more eficient as it uses OOP principles and modular functions allowing for more complex gameplay. There are multiple game modes within it as well as upgrades that can be performed on your own units. After completion of this, I moved onto learning C# and developing Unity games. 

  - id: "csharp"
    name: "C#"
    icon: "/images/software/csharp-logo.png"
    projects:
      - title: "Rescue Helicopter!"
        description: |
          This is one of my early Unity games, [**Rescue Helicopter**](https://github.com/KalaimaranB/RescueHelicopter), developed in C# during high school. I self‑taught Unity, Blender, and C# through online tutorials, and designed this 2D game to follow object‑oriented programming principles such as class inheritance and the use of static objects. The project is modular, allowing new levels to be added with minimal additional programming. Only a few levels were implemented as a demonstration. All scripts can be found in the Assets/KeyAssets/Scripts directory of the GitHub repository. This project demonstrates my early understanding of modular game architecture and OOP in Unity.

      - title: "Meiosis Explainer"
        description: |
          This project, [**Meiosis Explainer**](https://github.com/KalaimaranB/meiosis-explainer), was developed in C# during grade 11. It visually demonstrates the two phases of meiosis, helping me better understand the process while showcasing how technology can be used to explain biomedical concepts—an early reflection of my interest in biomedical engineering. The project is not highly complex but demonstrates clean organizational structure, efficient communication between objects, and a clear modular approach to scene transitions. The main scripts can be found in the Assets/Scripts directory of the repository.
  
  
  - id: "python"
    name: "Python"
    icon: "/images/software/python-logo.png"
    projects:
      - title: "Protein Analyzer"
        description: |
          This is one of my Python projects, [**Protein Analyzer**](https://github.com/KalaimaranB/Protein_Analayzer), developed in 2024. I was inspired to create this tool after a first‑year BMEG course project that required extensive, repetitive manual research across multiple bioinformatics sites. My goal was to explore how free, publicly available AI models (LLMs) could accelerate this process. Through this project, I discovered a key limitation of LLMs at the time: while they could generate functional code quickly, they often failed to identify the correct APIs or construct proper requests without guidance. I had to manually review documentation, find the correct endpoints, and then pass that information to the model to produce working scripts. Most of the final code was generated with LLM assistance, demonstrating how AI can significantly reduce development time when paired with human knowledge of API integration and project architecture. Below is an autogenerated PDF report, produced as an example output of the script.




  - id: "java"
    name: "Java"
    icon: "/images/software/java-logo.png"
    projects:
      - title: "Buffers, Concurrency and Wikipedia"
        image: "/images/software_projects/CPEN-221-MP3.jpeg"
        description: |
          This is one of my Java projects that I completed in CPEN 221 (Software Design) in my 2nd year at UBC. The project involved building a concurent & secure backend service for interacting with wikipedia. We were instructed to implement a custom FSFT Buffer to handle caching and ensuring it is thread safe by using Java's built in concurrency types. I designed a mediator that acted as a central hub to make requests to, which utilized the buffer and collect statistics for zeitgeist & peakLoad. I then created a server (and client for testing) that worked tasks concurrently using thread pools. For security, user authentication was implemented using salted passwords & utilizing a shared symmetric key. As a final challenge, I utilized ANTLR to parse a defined grammar that would allow more custom queries against Wikipedia data. As this is a course project, the code can not be published, but private access can be granted upon request. This project showcases many of programming concepts including: working with external libraries, caching, safe & secure concurrent operations and secure programming princples. 


  - id: "medic"
    name: "Medic"
    icon: "/images/software/medic-logo.png"
    projects:
      - title: "MEDIC Application"
        description: |
          As IT Director and later Co‑IT Director at [**MEDIC Foundation**](https://medicfoundation.org), a UBC‑based non‑profit, I led the design and development of a new web application to connect volunteers with seniors in the Lower Mainland. Our platform allows users to register online and automatically matches volunteers with seniors based on location, personality, and interests. This project is a full‑stack build from scratch, leveraging Supabase for the backend and Next.js for the frontend. While we used LLMs to accelerate raw code generation, my responsibilities included: System architecture & design; Code review, debugging, and security hardening; Implementing security practices like CORS policies and least‑privilege access; Stakeholder communication to align technical features with community needs. Through this project, I’ve applied cybersecurity knowledge from hands‑on training directly to a real‑world deployment, while deepening my experience in web development, cloud storage efficiency & performance optimizations, and engineering project management. Due to major changes in the target design specifications this version was not used directly by MEDIC, but an archival version is available [**here**](https://medic-application-seven.vercel.app/). I served on MEDIC's IT team from September 2024 to May 2026.
---
