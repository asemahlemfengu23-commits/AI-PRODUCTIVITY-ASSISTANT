

# AI Workplace Productivity Assistant

A modern AI-powered workplace productivity platform built as part of the **AI Skill Accelerator Programme**.

The application helps professionals automate common workplace tasks using Artificial Intelligence. Users can generate professional emails, summarize meeting notes, create task plans, conduct research, and interact with an AI assistant through a responsive SaaS-style dashboard.

All AI-generated content remains editable before use, ensuring a human remains in control of the final output.

---

## Project Overview

AI Workplace Productivity Assistant is designed to improve workplace efficiency by transforming structured user inputs into polished AI-generated outputs.

The platform uses structured prompt engineering to improve consistency and reduce hallucinations while providing users with complete control to review, edit, copy, or download generated content.

---

## Features

### Smart Email Generator

- Generate professional emails from a short brief
- Multiple tones:
  - Professional
  - Friendly
  - Direct
  - Persuasive
  - Apologetic
  - Formal
- Adjustable length:
  - Short
  - Medium
  - Detailed
- Generates subject lines and alternative subject suggestions

### Meeting Notes Summarizer

- Convert raw meeting notes into structured summaries
- Extract key decisions
- Identify action items
- Capture owners and due dates
- Highlight risks and open questions

### AI Task Planner

- Break goals into actionable plans
- Generate task schedules
- Prioritize activities
- Track dependencies
- Create milestones and timelines

### AI Research Assistant

- Generate structured research briefings
- Provide key insights and findings
- Highlight supporting and opposing viewpoints
- Suggest areas for further investigation

### AI Chatbot

- Interactive workplace AI assistant
- Supports open-ended prompts
- Maintains conversation history
- Provides productivity-focused assistance

### Additional Features

- Responsive design for desktop, tablet, and mobile
- Sidebar navigation
- Editable AI outputs
- Copy and download functionality
- Responsible AI disclaimers
- Human review workflow

---

## Tools Used

### Frontend

- React 19
- TanStack Start
- TypeScript
- Vite 7

### Styling

- Tailwind CSS v4
- shadcn/ui
- Radix UI

### AI Integration

- Lovable AI Gateway
- AI SDK

### State Management

- React State
- TanStack Query

### Additional Libraries

- Lucide React
- Sonner

---

## Setup Instructions

### Prerequisites

Before running the project, ensure you have:

- Node.js (LTS Version Recommended)
- npm
- Lovable Cloud Account with AI enabled

### Clone Repository

```bash
git clone <repository-url>
cd ai-workplace-companion
```

### Install Dependencies

```bash
npm install
```

### Start Development Server

```bash
npm run dev
```

The application will be available at:

```text
http://localhost:8080
```

### Build for Production

```bash
npm run build
```

---

## Project Structure

```text
src/
├── components/
├── lib/
├── routes/
│   ├── __root.tsx
│   ├── index.tsx
│   ├── email.tsx
│   ├── notes.tsx
│   ├── tasks.tsx
│   ├── research.tsx
│   ├── chat.tsx
│   └── api/chat.ts
```

---

## Responsible AI

This project follows Responsible AI practices:

- Structured prompting
- Human review before use
- Editable AI-generated content
- Server-side AI requests
- No client-side exposure of API keys
- Transparency through AI disclaimers


## Team Members

### Asemahle Mfengu


## License

This project was created for educational purposes as part of the **AI Skill Accelerator Programme**
