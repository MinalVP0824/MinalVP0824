<div align="center">

<!-- ═══════════════════ HEADER ═══════════════════ -->

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B0905,50:241A05,100:6B4F0A&height=200&section=header&text=Minal%20Venkatesha%20Poppur&fontSize=44&fontColor=FFF3B0&animation=twinkling&fontAlignY=36&desc=AI%2FML%20%7C%20Full-Stack%20Development&descAlignY=58&descSize=18&descColor=FFD54A" />

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=21&pause=1000&color=FFD54A&center=true&vCenter=true&width=650&lines=AIML+Student+%40+CMRIT;Aspiring+AI%2FML+Engineer;Full-Stack+Developer+in+Progress;Building+Projects+%26+Learning+Every+Day" />

<br>

<a href="https://www.linkedin.com/in/minal-venkatesha-b45805388">
<img src="https://img.shields.io/badge/LinkedIn-Connect-FFD54A?style=flat-square&logo=linkedin&logoColor=111111"/>
</a>

<a href="mailto:minal.aiml24@cmrit.ac.in">
<img src="https://img.shields.io/badge/Email-Contact-FFB300?style=flat-square&logo=gmail&logoColor=111111"/>
</a>

<a href="https://leetcode.com/u/MinalVP/">
<img src="https://img.shields.io/badge/LeetCode-Profile-FFD54A?style=flat-square&logo=leetcode&logoColor=111111"/>
</a>

<a href="https://github.com/MinalVP0824">
<img src="https://img.shields.io/badge/GitHub-Profile-FFF3B0?style=flat-square&logo=github&logoColor=111111"/>
</a>

</div>

---

## About

B.E. student specializing in **Artificial Intelligence and Machine Learning** at CMR Institute of Technology, with a strong interest in **AI/ML and Full-Stack Development**.

I enjoy learning by building practical applications and exploring how different parts of a system work together, from machine learning pipelines to frontend interfaces, REST APIs, databases and backend services.

- Strong foundation in **C, Python, Java, and core programming concepts**
- Experience building applications with **React, Node.js, Express.js, and MongoDB**
- Built an end-to-end ML pipeline with **LightGBM and Transformers** for the **Amazon ML Challenge 2026**, ranking **4th of 49 teams** in college
- Currently exploring **MERN Stack, JavaScript, DBMS, Algorithms, and DSA**
- Interested in combining **AI/ML with modern web applications**
- Current CGPA: **9.14**

---

## Tech Stack

### Languages

<p>
<img src="https://skillicons.dev/icons?i=c,python,java,js&theme=dark" />
</p>

### Frontend

<p>
<img src="https://skillicons.dev/icons?i=html,css,react,vite&theme=dark" />
</p>

![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-FFD54A?style=for-the-badge&logo=tailwindcss&logoColor=111111)
![DaisyUI](https://img.shields.io/badge/DaisyUI-FFB300?style=for-the-badge&logo=daisyui&logoColor=111111)

### Backend & Databases

<p>
<img src="https://skillicons.dev/icons?i=nodejs,express,fastapi,mongodb,mysql&theme=dark" />
</p>

### Machine Learning

<p>
<img src="https://skillicons.dev/icons?i=pytorch,sklearn&theme=dark" />
</p>

![Pandas](https://img.shields.io/badge/Pandas-FFD54A?style=for-the-badge&logo=pandas&logoColor=111111)
![NumPy](https://img.shields.io/badge/NumPy-FFB300?style=for-the-badge&logo=numpy&logoColor=111111)
![LightGBM](https://img.shields.io/badge/LightGBM-FFD54A?style=for-the-badge&logoColor=111111)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFB300?style=for-the-badge&logo=huggingface&logoColor=111111)
![Kaggle](https://img.shields.io/badge/Kaggle-FFD54A?style=for-the-badge&logo=kaggle&logoColor=111111)

### Tools

<p>
<img src="https://skillicons.dev/icons?i=git,github,vscode,eclipse&theme=dark" />
</p>

---

## Featured Projects

### Afterword

Afterword is an **agentic AI meeting assistant** that turns a meeting transcript into a summary, the decisions that were made, tasks with owners and deadlines, and follow-up points. Instead of guessing when something is left vague, the agent checks its own output: tasks with no clear owner ("someone should..."), fuzzy deadlines ("soon") or unclear actions ("look into it") become clarification questions, and if an answer is still vague, it asks again. It runs a **five-step loop** (extract, validate, clarify, update, reflect), converts spoken deadlines like "by Friday" into real dates, and crosses off follow-up points automatically once new answers settle them. The app includes JWT-based accounts with hashed passwords, private per-user meeting history, Markdown and PDF export, and a custom editorial-style interface with its own landing page.

**Tech Stack:** `Python` `FastAPI` `Pydantic` `Groq API (LLM)` `React` `Vite` `Tailwind CSS` `MongoDB Atlas` `JWT` `PBKDF2` `dateparser` `Vercel` `Render`

**Links:** [GitHub Repository](https://github.com/MinalVP0824/Afterword) | [Live Demo](https://afterword-nine.vercel.app)

### PantryPal

PantryPal is a full-stack **AI-powered recipe generator and meal planning app**. Users enter the ingredients they have on hand along with cuisine and dietary preferences, and an LLM (via the Groq API) generates a complete, structured recipe in real time, scaled dynamically to any serving size. Logged-in users can save recipes, build a weekly meal plan across breakfast, lunch and dinner, and get an automatically merged grocery list from everything they've planned. The app features a custom hand-built design system (vintage recipe-card aesthetic with hand-drawn SVG illustrations, custom typography and a full light/dark theme), JWT-based authentication with soft-gating (guests can generate freely; an account is only required to save or plan), and is deployed as a single unified service.

**Tech Stack:** `React` `Vite` `React Router` `Tailwind CSS` `Node.js` `Express.js` `MongoDB` `Mongoose` `JWT` `bcrypt` `Groq API (LLM)` `Axios` `React Hot Toast`

**Links:** [GitHub Repository](https://github.com/MinalVP0824/PantryPal) | [Live Demo](https://pantrypal-17ve.onrender.com)

### Business Entity Resolution (Amazon ML Challenge 2026)

A machine learning pipeline that finds which business records from three independent, noisy data sources refer to the same real-world business, across **10M+ records** with typos, abbreviations, Indian scripts, missing addresses and an unseen country in the test set. It combines rule-based text normalization, **9 complementary blocking passes**, a **two-stage LightGBM model** that also filters candidates down to about **5 per business at 96% recall**, and a **fine-tuned MiniLM cross-encoder** that re-ranks the top matches.

**Result:** F0.5 score improved from **0.909 to 0.951**; ranked **4th of 49 teams** in college (team Pink Pixels, with Manvitha Suresh).

**Tech Stack:** `Python` `Pandas` `NumPy` `LightGBM` `PyTorch` `Hugging Face Transformers` `RapidFuzz` `Kaggle GPUs`

**Links:** [GitHub Repository](https://github.com/MinalVP0824/Business-Entity-Resolution)

### ThinkBoard

ThinkBoard is a modern **MERN-based note management application** built to provide a simple and intuitive way to create, view, edit, and delete personal notes. It uses a React frontend connected to a RESTful Express.js backend, with MongoDB and Mongoose handling persistent data. The application also includes responsive UI components, toast notifications, and **Upstash Redis-powered rate limiting** for improved API reliability.

**Tech Stack:** `React` `Vite` `React Router` `Tailwind CSS` `DaisyUI` `Node.js` `Express.js` `MongoDB` `Mongoose` `Axios` `Upstash Redis`

**Future Improvements:** User authentication, personalized note collections, note search and filtering, tags and categories, pinned and archived notes, rich-text editing, and AI-powered features.

**Links:** [GitHub Repository](https://github.com/MinalVP0824/ThinkBoard) | [Live Demo](https://thinkboard-d9wd.onrender.com/)

---

## Certifications

| Certification | Platform |
|---|---|
| **Industrial Certified Internship in Artificial Intelligence** | AICTSD |
| **Learn Python Programming Masterclass** | Udemy |
| **Master Java Programming: Complete Beginner to Advanced** | Udemy |
| **EF SET English Proficiency Certificate: C2** | EF SET |

---

## Currently

```text
Learning     → MERN Stack, JavaScript, DBMS, DSA
Building     → Full-Stack Applications and ML Pipelines
Exploring    → Artificial Intelligence & Machine Learning
Improving    → Problem Solving & Software Development
Goal         → AI/ML Engineer + Full-Stack Developer
```
