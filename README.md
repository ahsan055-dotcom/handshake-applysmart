# ApplySmart — A Smarter Way to Apply

An unofficial Handshake student prototype designed to make job applications more transparent, efficient, and organized.

## Live Demo

**[Launch ApplySmart — Interactive Prototype](https://ahsan055-dotcom.github.io/handshake-applysmart/)**

## Problem Statement

As a university student navigating internship applications, I have experienced several challenges:

- Inactive or questionable job postings.
- Limited visibility into employer responsiveness.
- Difficulty tracking applications submitted through external websites.
- Time-consuming resume and cover letter preparation, even for Quick Apply positions.

I prioritized these problems because they directly affect students' time, confidence, and trust in the application process.

## Proposed Solution

ApplySmart integrates an application assistant directly into Handshake's existing job-detail experience.

### Key Features

- **Job Insights:** Displays simulated posting activity, employer response rates, and response times.
- **Application Documents:** Provides job-specific resume suggestions and editable cover letter templates.
- **Application Tracking:** Records external applications and suggests follow-up dates.
- **Job Discovery:** Supports job searching, sorting, and saving.
- **Persistent State:** Preserves application information and drafts using browser local storage.

## Design Approach

The prototype follows Handshake's existing student interface, including its navigation sidebar, search experience, job listings, application buttons, and job-detail layout.

Rather than introducing a separate platform, ApplySmart places relevant information directly within the student's existing application workflow.

Handshake's Jobs Toolkit already addresses aspects of resume preparation. ApplySmart focuses on combining application transparency, document preparation, and external application tracking within individual job listings.

## AI Collaboration

**AI tool used:** ChatGPT.

I identified the student problems and selected the feature direction. ChatGPT assisted with implementation, interface development, and documentation.

### AI Development Guidelines

- Use fictional employers, job listings, and metrics.
- Avoid inventing applicant qualifications.
- Maintain consistency with Handshake's existing interface.
- Keep the prototype focused on a single application workflow.
- Review generated functionality before submission.

### AI Output and Product Decision

An initial AI-generated concept proposed a fake-job detection feature. The implementation instead uses posting activity and employer responsiveness indicators.

This change was made because posting activity alone cannot establish whether a job is legitimate. Providing transparent signals is more responsible than making unsupported claims about employers.

## Technical Implementation

- HTML5
- CSS3
- Vanilla JavaScript
- Browser localStorage
- GitHub Pages

Plain HTML, CSS, and JavaScript were selected to minimize dependencies, simplify deployment, and make the prototype accessible directly through a browser.

Cover letters use deterministic templates rather than a live AI API. Application states, drafts, and submission dates are stored locally.

## Run Locally

Clone the repository:

```bash
git clone https://github.com/ahsan055-dotcom/handshake-applysmart.git
cd handshake-applysmart
```

Open `index.html` directly in a browser or start a local server:

```bash
python -m http.server 8000
```

Visit http://localhost:8000.

No API keys or additional dependencies are required.

## Assumptions and Limitations

- All employers, job listings, and responsiveness metrics are fictional.
- Posting activity indicators do not guarantee job legitimacy.
- No real Handshake account or employer systems are connected.
- No real applications are submitted.
- Follow-up dates are suggestions rather than scheduled notifications.
- Surrounding navigation and some filter controls provide visual context.
- Production implementation would require verified employer data, privacy safeguards, and backend integration.

## Future Improvements

- Verified employer activity and responsiveness data.
- Automatic external application synchronization.
- Personalized document recommendations.
- Application follow-up reminders.
- Integration with Handshake's existing application infrastructure.

## Disclaimer

ApplySmart is an independent student prototype created for the Handshake feature-building challenge. It is not an official Handshake product.
