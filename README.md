#SignClass

> **Never miss what's said in class.**

SignClass is an intelligent classroom companion designed to help students stay engaged during live lectures. It captures classroom speech, provides a live transcript, extracts important academic information such as assignments and exam notes, and generates structured class summaries.

The platform also includes **Indian Sign Language (ISL) learning support**, a searchable vocabulary dictionary, flashcard practice, camera practice, and a teacher companion workflow for reviewing and verifying AI-generated classroom notes.

---

##  Project Overview

SignClass connects the live classroom experience with useful academic tools.

Students can:

- Join a live class using a class code.
- Use their microphone for live classroom speech recognition.
- View a real-time spoken transcript.
- Identify important topics and key terms.
- Ask questions during the lecture.
- Catch up on missed portions of a class.
- Review assignments, deadlines, and exam notes.
- Generate and download structured class summaries.
- Learn classroom vocabulary through Indian Sign Language resources.

Teachers can:

- Monitor classroom questions.
- View live classroom information.
- Review AI-generated lecture notes.
- Edit important concepts and points.
- Verify assignments and deadlines.
- Publish verified notes for students.

---

##  Features

###  Live Classroom Transcription

SignClass can capture classroom speech through the browser microphone and display the spoken content as a live transcript.

The project supports:

- Browser-based speech recognition.
- Interim and final transcript results.
- Audio-level monitoring.
- Continuous speech recognition.
- Indian English speech recognition using `en-IN`.
- Microphone permission handling.
- Reconnection handling.

A **Demo Mode** is also available when a microphone or live speech backend is unavailable.

---

###  Live Transcript

During a live class, students can view:

- Teacher speech
- Student questions
- Timestamps
- Current lecture topic
- Earlier topics
- Key terms
- Extracted action items

The transcript updates as new speech segments are received.

---

###  Smart Academic Insights

SignClass identifies useful academic information from classroom speech.

The system can extract:

- Assignments
- Homework
- Deadlines
- Exam notes
- Important announcements
- Current topics
- Key terms

Extracted items include their source timestamp so students can connect an action item back to the original lecture segment.

---

###  Question & Answer Matching

Students can ask questions during a live class.

SignClass attempts to identify relevant teacher responses using question-answer matching based on:

- Question keywords
- Teacher transcript segments
- Demo checkpoints
- Confidence scores
- Timestamped answer quotes

This helps students identify where their question was addressed in the lecture.

---

###  Missed Moment Recap

If a student misses part of a lecture, SignClass provides a structured recap.

The recap can include:

- Where the class currently is
- Topics covered
- Important concepts
- Assignments
- Deadlines
- Exam notes

For short missed periods, recent transcript segments can be shown directly.

---

###  Class Summary

After a class, SignClass generates a structured class summary containing:

- Topics covered
- Action items and homework
- Exam notes and hints
- Questions and answers
- Full transcript

Students can:

- Copy the summary.
- Download it as `.md`.
- Download it as `.txt`.
- Edit extracted action items.
- Delete action items.

---

###  Editable Action Items

Extracted assignments and deadlines are not locked.

Students can:

- Edit an action item.
- Delete an action item.
- Review its due information.
- See its source timestamp.

This allows students to correct or personalize automatically extracted information.

---

##  Indian Sign Language Learning

SignClass includes a dedicated **Classroom ISL & Vocabulary Learning** section.

The ISL module provides:

### Searchable Dictionary

Users can search classroom vocabulary using:

- English terms
- Hindi terms
- Tags
- Descriptions

Vocabulary can also be filtered by category.

###  Flashcard Practice

Users can practice ISL vocabulary using an interactive flashcard-based learning mode.

###  Camera Practice

The platform also includes a camera practice interface for ISL learning.

---

## Teacher Companion

SignClass includes a separate teacher-facing workflow.

The teacher view provides classroom information and supports interaction with student questions.

Teachers can access a **Post-Class Verification** workflow where AI-generated notes can be reviewed before being published to students.

---

##  Teacher Verification

AI-generated classroom notes are not immediately treated as verified notes.

The teacher can review and modify:

- Class summary
- Key concepts
- Important points
- Assignments
- Deadlines

After reviewing the information, the teacher can publish the verified notes.

This creates an additional verification layer between automatically generated classroom information and the information shared with students.

---

##  Teacher–Student Synchronization

SignClass includes a synchronization service for communication between the student live-class view and teacher companion view.

The project uses:

- `BroadcastChannel`
- `localStorage` storage-event fallback

This allows events such as:

- New student questions
- Questions being seen
- Questions being answered

to be synchronized between browser contexts when supported.

---

##  Speech Processing Architecture

SignClass uses a speech-provider architecture so different speech recognition sources can be used.

### Web Speech Provider

The browser's Web Speech API is used for direct microphone-based recognition.

It supports:

- Continuous recognition
- Interim results
- Final transcript segments
- Audio-level monitoring
- Automatic restart
- `en-IN` recognition language

### Python Speech Provider

A separate Python speech backend can be connected through a WebSocket.

The frontend communicates with the speech backend using the configured STT WebSocket URL.

The provider tracks:

- Microphone connection
- Backend connection
- Listening status
- Processing status
- Transcript count
- Audio level

### Mock Speech Provider

A mock/demo speech provider is included for demonstration and testing without requiring live classroom audio.

---

##  Application Screens

| Screen | Route | Purpose |
| --- | --- | --- |
| **Join Class** | `/` | Enter class code, check microphone and join a live class |
| **Dashboard** | `/dashboard` | View classes, deadlines, assignments and announcements |
| **Live Class** | `/live` | View live transcript, insights and classroom interaction |
| **Recap** | `/recap` | Review missed portions of the lecture |
| **Class Summary** | `/summary` | Review, edit and download class information |
| **ISL Learning** | `/isl` | Search and practice Indian Sign Language vocabulary |
| **Teacher View** | `/teacher` | Teacher-facing classroom companion |
| **Teacher Verification** | `/teacher/verify` | Review and publish verified classroom notes |

---

##  Tech Stack

### Frontend

- **React 19**
- **React DOM**
- **React Router**
- **Vite**
- **JavaScript / JSX**
- **CSS**

### UI & Icons

- **Lucide React**

### Browser APIs

- Web Speech API
- Web Audio API
- MediaDevices / `getUserMedia`
- BroadcastChannel
- Local Storage

### Optional Backend Integration

- Python speech-to-text backend
- WebSocket communication
- Configurable STT backend URL

---

## Project Structure

```text
signclass/
│
├── public/
│   ├── favicon.svg
│   ├── icons.svg
│   └── pcm-capture-processor.js
│
├── src/
│   ├── assets/
│   │   ├── hero.png
│   │   ├── react.svg
│   │   └── vite.svg
│   │
│   ├── components/
│   │   ├── dashboard/
│   │   │   ├── AssignmentList.jsx
│   │   │   ├── ClassCard.jsx
│   │   │   └── DeadlinePanel.jsx
│   │   │
│   │   ├── isl/
│   │   │   ├── CameraPracticeShell.jsx
│   │   │   ├── FlashcardPractice.jsx
│   │   │   └── SignCard.jsx
│   │   │
│   │   ├── layout/
│   │   │   ├── SettingsModal.jsx
│   │   │   └── TopHeader.jsx
│   │   │
│   │   └── live/
│   │       ├── AnswerCard.jsx
│   │       ├── AskBackComposer.jsx
│   │       ├── CaptionBlock.jsx
│   │       ├── CaptionStream.jsx
│   │       ├── DemoPresenterBar.jsx
│   │       ├── InsightCard.jsx
│   │       ├── InsightsPanel.jsx
│   │       ├── MissedMomentModal.jsx
│   │       └── TopicDivider.jsx
│   │
│   ├── context/
│   │   ├── DashboardContext.jsx
│   │   ├── SessionContext.jsx
│   │   └── SettingsContext.jsx
│   │
│   ├── mock/
│   │   ├── islEntries.js
│   │   ├── lectureScript.js
│   │   ├── mockDashboard.js
│   │   └── mockInsights.js
│   │
│   ├── screens/
│   │   ├── ClassSummary.jsx
│   │   ├── Dashboard.jsx
│   │   ├── ISLLearning.jsx
│   │   ├── JoinScreen.jsx
│   │   ├── LiveClass.jsx
│   │   ├── RecapScreen.jsx
│   │   ├── TeacherVerifyScreen.jsx
│   │   └── TeacherView.jsx
│   │
│   ├── services/
│   │   ├── ai/
│   │   │   ├── extractInsights.js
│   │   │   ├── matchAnswer.js
│   │   │   └── summarizeMissed.js
│   │   │
│   │   ├── speech/
│   │   │   ├── MockSpeechProvider.js
│   │   │   ├── PythonSpeechProvider.js
│   │   │   ├── SpeechProvider.js
│   │   │   ├── WebSpeechProvider.js
│   │   │   └── sttConfig.js
│   │   │
│   │   └── sync/
│   │       └── teacherSync.js
│   │
│   ├── styles/
│   │   ├── components.css
│   │   ├── dashboard.css
│   │   ├── index.css
│   │   ├── isl.css
│   │   ├── live.css
│   │   └── tokens.css
│   │
│   ├── App.css
│   ├── App.jsx
│   └── main.jsx
│
├── package.json
├── package-lock.json
└── vite.config.js
```

---

##  How It Works

The application starts at the Join Class screen.

### Step 1 — Join a Class

The student enters a class code such as:

```text
CS204A
```

SignClass checks microphone availability and displays an audio-level indicator.

If microphone access is unavailable, the application can automatically switch to Demo Mode.

---

### Step 2 — Start the Live Session

The Live Class screen starts the selected speech provider.

The speech pipeline produces transcript segments containing information such as:

```text
speaker
text
timestamp
isFinal
```

These segments are passed into the session state.

---

### Step 3 — Extract Insights

Transcript segments are processed to identify useful academic information.

The insight system can identify:

- Current topics
- Earlier topics
- Assignments
- Deadlines
- Exam notes
- Announcements
- Key terms

Duplicate action items are prevented using an internal item map.

---

### Step 4 — Student Interaction

Students can interact with the live classroom interface through features such as:

- Asking back
- Viewing transcript segments
- Checking insights
- Reviewing missed moments
- Changing caption settings

Keyboard shortcuts are also supported in the Live Class interface:

- **A** — Ask Back
- **M** — What Did I Miss?

---

### Step 5 — Class Summary

When the session ends, SignClass can generate a structured class report.

The report contains the topics, assignments, exam notes, questions and full transcript.

The report can then be copied or downloaded.

---

### Step 6 — Teacher Verification

Teachers can review automatically generated notes before they are published.

After verification, the teacher can publish the final classroom information.

---

##  Privacy & Audio Handling

The Join Class interface states that classroom audio is processed live in memory and is not recorded by the frontend interface.

Microphone access is requested through the browser's media APIs.

The Python speech provider can additionally connect to an external/local speech backend through WebSocket when configured.

---

##  Getting Started

### Prerequisites

Make sure you have:

- **Node.js**
- **npm**
- A modern browser with microphone and Web Speech API support for live browser speech recognition

---

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd signclass
```

---

### 2. Install Dependencies

```bash
npm install
```

---

### 3. Start the Development Server

```bash
npm run dev
```

Vite will start the development server and provide a local URL.

Open that URL in your browser.

---

### 4. Build for Production

```bash
npm run build
```

---

### 5. Preview the Production Build

```bash
npm run preview
```

---

##  Available Scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run Oxlint |

---

##  Speech Backend Configuration

SignClass contains a Python speech provider that communicates with a speech-to-text backend through WebSocket.

The project uses environment-based configuration through its STT configuration module.

For live Python speech processing, the required backend must be running and its WebSocket/health URLs must be configured appropriately.

If the backend is unavailable, the application contains fallback behavior and Demo Mode support.

---

##  Design

SignClass uses a dark, classroom-focused interface designed around readability during live lectures.

The UI emphasizes:

- Live information visibility
- Clear transcript hierarchy
- Academic action items
- High-contrast controls
- Compact information cards
- Real-time status indicators
- Accessible classroom interaction

The application uses reusable CSS tokens and component-specific styles to maintain visual consistency across the different screens.

---

##  Future Scope

Possible future improvements include:

- More advanced AI-powered lecture summarization.
- More accurate speaker identification.
- Improved multilingual speech recognition.
- Expanded Indian Sign Language vocabulary.
- Real-time ISL recognition through computer vision.
- Persistent student accounts and class history.
- Cloud-based classroom synchronization.
- Advanced student performance analytics.
- Teacher analytics dashboards.
- Integration with existing learning-management systems.

---

##  Project Information

**Project Name:** SignClass  
**Type:** Intelligent Classroom Companion  
**Frontend:** React + Vite  
**Language:** JavaScript / JSX  
**Speech:** Web Speech API + optional Python STT backend  
**Routing:** React Router  
**UI Icons:** Lucide React

---

##  Team

**SignClass** is developed as a project focused on improving accessibility, classroom engagement, and academic information management through speech technology and learning tools.

---

> **Listen less. Understand more. Never miss what's said in class. **
