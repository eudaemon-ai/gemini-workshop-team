# Gemini CLI Advanced Workshop: Collaborative Web Development

## 1. Workshop Overview

Welcome, team! In this advanced workshop, we'll simulate a real-world development team project. Each of you will take ownership of a specific component, and at the end, we will integrate them into a single, cohesive product: a website for the fictional space exploration company, "ExoVentures."

This workshop emphasizes collaboration, structured file management, and the power of AI in generating specialized content.

*   **Workshop Title:** Gemini CLI Advanced Workshop: Collaborative Web Development
*   **Target Audience:** Users comfortable with the Gemini CLI basics (file creation, content generation, editing).
*   **Workshop Duration:** Approximately 2 hours.

---

## 2. Learning Objectives

By the end of this workshop, you will be able to:

*   Work independently on a component within a shared project structure.
*   Use Gemini to generate structured HTML content based on specific requirements.
*   Understand the importance of consistent styling and shared resources.
*   Integrate individual components into a larger, functional whole.
*   Collaboratively manage a project using Git for version control.

---

## 3. The Scenario: Building the ExoVentures Website

We are the web development team for ExoVentures, a cutting-edge space exploration company. Our mission is to build a new website. The project has been divided into 10 key pages, and each of you has been assigned one. Your task is to use the Gemini CLI, your AI "Junior Developer," to generate the content for your assigned page.

---

## 4. Workshop Modules

### Module 1: Mission Briefing (20 mins)

*   **Concept:** Project setup and understanding the collaborative workflow.
*   **Steps:**
    1.  **Clone the Repository:** Get the project files from GitHub. `git clone <repository-url>`
    2.  **Project Tour:** Use `ls -R` to explore the structure. Note the `pages/`, `styles/`, and the main `index.html`.
    3.  **Shared Styling:** Open `styles/main.css`. This is a shared stylesheet. All pages will use it to ensure a consistent look and feel.
    4.  **Your Assignment:** In the `pages/` directory, you will find 10 placeholder files, from `student-01-home.md` to `student-10-contact.md`. **Find the file that corresponds to your assigned number.** This is your mission.

### Module 2: Individual Development (45 mins)

*   **Concept:** Using Gemini to generate the HTML content for your assigned page.
*   **Analogy:** Each team member writing their chapter of a book.
*   **Steps:**
    1.  **Read Your Briefing:** Your markdown file contains a prompt for Gemini. Read it to understand the requirements for your page.
        *   **Prompt:** `gemini file read pages/student-XX-your-page.md`
    2.  **Generate the Page Content:** Use the prompt in your file to ask Gemini to generate the HTML. The prompt is designed to create content that fits the shared CSS.
        *   **Prompt:** `gemini "Generate the HTML content for the 'About Us' page..." > pages/about.html`
        *   **IMPORTANT:** Save the output to a new `.html` file with the correct name (e.g., `about.html`, `fleet.html`).
    3.  **Review Your Work:** Open the generated HTML file in a web browser to ensure it looks correct.
    4.  **Refine if Necessary:** If the content isn't quite right, ask Gemini for a revision. For example: `gemini "Regenerate the HTML for the 'About Us' page, but make the tone more adventurous." > pages/about.html`

### Module 3: Integration & Assembly (35 mins)

*   **Concept:** Linking all the individual pages together into a unified website.
*   **Analogy:** Assembling the chapters into a finished book.
*   **Steps:**
    1.  **The Central Hub:** The main `index.html` file is our website's homepage. It contains a navigation menu.
    2.  **The Task:** We need to edit `index.html` to link to all the new pages your team has created.
    3.  **Edit the Links:** This is a collaborative effort. The project lead will use `gemini file replace` to update the navigation links in `index.html` from `href="#" ` to `href="pages/about.html"`, `href="pages/fleet.html"`, etc.
    4.  **Verify Integration:** Open the main `index.html` in a browser. Click the navigation links to ensure they all lead to the correct pages.

### Module 4: Mission Debrief (20 mins)

*   **Concept:** Committing the final, integrated project and deploying it.
*   **Steps:**
    1.  **Commit Your Work:** Use `git add .` and `git commit -m "Add and integrate all team pages"` to save the final project.
    2.  **Push to GitHub:** `git push` to share the completed website.
    3.  **Deploy to Vercel:** As a final step, publish your team's creation to the web.
        *   **Command:** `vercel --prod`
    4.  **Celebrate:** Your team has successfully launched the ExoVentures website!

---

## 5. Student Assignments

*   **Student 01:** `student-01-home.md` -> `index.html` (You will replace the original)
*   **Student 02:** `student-02-about.md` -> `pages/about.html`
*   **Student 03:** `student-03-missions.md` -> `pages/missions.html`
*   **Student 04:** `student-04-fleet.md` -> `pages/fleet.html`
*   **Student 05:** `student-05-destinations.md` -> `pages/destinations.html`
*   **Student 06:** `student-06-technology.md` -> `pages/technology.html`
*   **Student 07:** `student-07-careers.md` -> `pages/careers.html`
*   **Student 08:** `student-08-investors.md` -> `pages/investors.html`
*   **Student 09:** `student-09-press.md` -> `pages/press.html`
*   **Student 10:** `student-10-contact.md` -> `pages/contact.html`
