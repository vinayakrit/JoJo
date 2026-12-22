# JoJo – AI-Powered Personal Note Taker & Productivity Assistant

> **Tagline:** You speak. JoJo organizes. You ask. JoJo remembers.
- Voice-based commands.
- Meeting summarization.
- Automatic action-item extraction.
- Long-term memory and context retrieval.
- AI agents that can perform tasks.
- MCP integration.

## 1. Project Overview

### 1.1 What is JoJo?

JoJo is a personal AI-powered productivity assistant designed to reduce context switching and prevent users from forgetting important information, tasks, discussions, and commitments throughout the day.

In a typical workday, a software engineer may attend 8–10 meetings, discuss different features, investigate production issues, receive action items, review pull requests, and communicate with multiple people.

Remembering all these details and manually organizing them into a task management application is time-consuming.

JoJo solves this problem by allowing users to capture their thoughts through natural voice commands or text.

The AI understands the user's input, identifies its intent, extracts relevant information, organizes it into structured notes, tasks, reminders, and meeting discussions, and stores it for future retrieval.

Users can later ask JoJo questions about anything they previously discussed.

### 1.2 Core Philosophy

The user should not have to organize information manually.

- The user speaks naturally.
- AI understands the context.
- JoJo organizes the information.
- JoJo remembers previous discussions.
- The user can retrieve information whenever required.

**The goal is to make capturing information effortless and retrieving it intelligent.**

---

## 2. Problem Statement

People working in dynamic environments frequently experience context switching.

Examples:

- Attending multiple meetings with different people.
- Receiving multiple action items during discussions.
- Remembering technical investigation tasks.
- Following up with colleagues.
- Tracking client requests.
- Remembering completed and pending work.
- Recalling what was discussed in previous meetings.

Traditional task management applications require users to manually create tasks, enter descriptions, select dates, categorize information, and maintain everything.

This creates additional work.

JoJo aims to eliminate this friction through voice-first AI interaction.

---

## 3. Core Use Cases

### 3.1 Capture a Quick Task

User:

"Hey JoJo, note down I have to review this PR by the end of the day."

Expected behaviour:

- Identify intent as task creation.
- Extract task title.
- Identify deadline as end of the current day.
- Create a pending task.
- Save it in today's task list.

### 3.2 Capture a Meeting Discussion

User:

"Hey JoJo, I just finished a meeting with Parag regarding the email flow in the return delivery feature. I need to check whether any background job, trigger, or Service Bus is responsible for regenerating the delivery invoice if document upload to Azure Blob fails."

Expected behaviour:

Extract:

**Meeting:** Return Delivery Email Flow

**Person:** Parag

**Discussion:**
- Return delivery email flow.
- Delivery invoice regeneration.
- Azure Blob document upload failure.

**Action Items:**
- Check background jobs.
- Investigate triggers.
- Check Azure Service Bus.
- Verify invoice regeneration when document upload fails.

Save the meeting note and associated action items.

### 3.3 Capture a Client Request

User:

"Hey JoJo, I had a call with the client. They want me to investigate whether any suspicious user made payments in production during the last six months."

Expected behaviour:

- Category: Client Discussion.
- Topic: Production Payment Investigation.
- Action: Investigate suspicious user payments.
- Time range: Previous six months.
- Status: Pending.

### 3.4 Capture Multiple Reminders

User:

"Hey JoJo, I have to give Workday feedback to Gaurav and Amit. Remind me later."

Expected behaviour:

- Create two related reminder items.
- Associate them with the respective people.
- Save them as unscheduled reminders.
- Ask the user for a reminder time when scheduling becomes necessary.

### 3.5 Retrieve Previous Information

User:

"Hey JoJo, Parag's team is asking for an update, but I forgot what they asked me to investigate."

Expected behaviour:

- Search historical meeting notes.
- Identify relevant discussions with Parag.
- Retrieve associated action items.
- Summarize the original request.
- Display the source date and related tasks.

---

## 4. Application Features

### 4.1 Dashboard

The dashboard is the primary interface.

It should contain:

| Section | Description |
|---|---|
| Today | Today's tasks, notes and reminders |
| Yesterday | Previous day's activities |
| This Week | Weekly overview |
| Calendar/History | Navigate to previous dates |
| All Notes | Browse all historical notes |
| All Tasks | View pending and completed tasks |
| Ask JoJo | Conversational AI interface |

### 4.2 Voice Input

Voice should be the primary input mechanism.

Requirements:

- Microphone button.
- Start and stop recording.
- Speech-to-text conversion.
- Display transcription before or after processing.
- AI intent extraction.
- Save structured information.
- Provide processing confirmation.

Initial version should use a push-to-talk approach rather than always-listening wake-word detection.

### 4.3 Text Input

Users should also be able to type naturally.

Example:

"Investigate why invoice regeneration is failing after Azure Blob upload failure."

The same AI processing pipeline should handle both voice and text inputs.

### 4.4 Intelligent Note Classification

JoJo should classify captured information into the following categories:

| Category | Purpose |
|---|---|
| Task | Something that needs to be done |
| Meeting Note | Information discussed during a meeting |
| Reminder | Something to remember at a particular time |
| Decision | An agreement or decision |
| Investigation | Something requiring technical research |
| Update | Information about completed work |
| General Note | Information worth remembering |

One input may generate multiple related records.

### 4.5 Conversational Memory

Users should be able to ask questions about previous notes and discussions.

Examples:

- What did Parag ask me to investigate?
- What are my pending tasks from yesterday?
- What did the client discuss last week?
- Did I complete the invoice regeneration investigation?
- Show all discussions related to Azure Service Bus.
- What work did I complete today?
- What are my pending commitments this week?

JoJo should retrieve relevant historical information and answer using actual stored notes.

### 4.6 Task Management

Every extracted task should support:

- Title.
- Description.
- Category.
- Creation date.
- Due date.
- Priority.
- Status.
- Related meeting.
- Related person.
- Source note.
- Completion date.

Supported statuses:

- Pending
- In Progress
- Completed
- Cancelled

### 4.7 People-Based Memory

JoJo should maintain relationships between people and discussions.

Example:

**Parag**
- Return delivery email flow.
- Invoice regeneration investigation.
- Related meeting discussions.
- Pending action items.

This makes it easier to retrieve information based on people rather than remembering exact keywords.

### 4.8 Weekly Summary

JoJo should generate a weekly summary containing:

- Meetings attended.
- Major discussions.
- Tasks created.
- Tasks completed.
- Pending tasks.
- Overdue tasks.
- Important decisions.
- Unresolved investigations.

---

## 5. Proposed Application Architecture

### 5.1 High-Level Architecture

```text
                 USER
                   |
          Voice Input / Text Input
                   |
                   v
             FRONTEND
          React + TypeScript
                   |
                   v
          ASP.NET CORE WEB API
                   |
          Request Processing
                   |
                   v
            AI PROCESSING
                   |
          +--------+--------+
          |        |        |
          v        v        v
       Speech    Intent   Memory
       To Text   Detection Retrieval
                   |
                   v
            STRUCTURED DATA
                   |
              Validation
                   |
                   v
             STORAGE LAYER
                   |
          +--------+--------+
          |        |        |
          v        v        v
       Markdown  JSON     SQLite
          |
          v
      DAILY NOTES
```

### 5.2 Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React + TypeScript |
| Backend | ASP.NET Core Web API |
| Programming Language | C# |
| Voice Capture | Browser MediaRecorder API |
| Speech Recognition | Speech-to-Text API |
| AI Processing | LLM API |
| AI Output | Structured JSON |
| Primary Notes | Markdown |
| Structured Storage | JSON initially |
| Database | SQLite |
| Semantic Search | Embeddings + Vector Search |
| Notifications | Browser Notifications API |

---

## 6. Data Storage Strategy

### 6.1 Initial Approach: Local-First

Initially, JoJo should store information locally rather than requiring a cloud database.

Proposed directory structure:

```text
JoJo/
|
|-- data/
|   |
|   |-- daily/
|   |   |-- 2026-12-18.md
|   |   |-- 2026-12-19.md
|   |   |-- 2026-12-20.md
|   |
|   |-- tasks/
|   |   |-- tasks.json
|   |
|   |-- people/
|   |   |-- parag.md
|   |   |-- gaurav.md
|   |
|   |-- index/
|       |-- memory-index.json
|
|-- src/
|-- README.md
```

### 6.2 Markdown Note Structure

Example: `2026-12-20.md`

```markdown
# December 20, 2026

## Tasks

- [ ] Review PR by EOD

## Meeting Notes

### Parag - Return Delivery Email Flow

Discussion:
Return delivery email flow and invoice regeneration.

Action Items:
- [ ] Check background jobs.
- [ ] Check triggers.
- [ ] Check Azure Service Bus.
- [ ] Verify invoice regeneration.

## Client Discussions

### Production Payment Investigation

Action:
- [ ] Investigate suspicious user payments
      from the previous six months.

## Reminders

- [ ] Give feedback to Gaurav.
- [ ] Give feedback to Amit.
```

### 6.3 Storage Responsibilities

| Storage | Responsibility |
|---|---|
| Markdown | Human-readable daily notes |
| JSON | Structured tasks and metadata |
| SQLite | Searching, filtering and relationships |
| Vector Index | Semantic retrieval |

Important: Markdown should not become the only source of truth for structured application data. Tasks should have stable IDs and structured metadata so they can be updated without losing their history.

For the first MVP, Markdown + JSON is sufficient. SQLite and vector search can be introduced later.

---

## 7. AI Processing Pipeline

This is the most important technical component.

The application should never blindly save an entire voice transcription as a note.

Instead, use a processing pipeline.

### 7.1 Processing Flow

```text
User Voice / Text
       |
       v
Speech-to-Text (if voice)
       |
       v
Original Transcription
       |
       v
LLM Processing
       |
       v
Intent Classification
       |
       v
Entity and Information Extraction
       |
       v
Structured JSON
       |
       v
Backend Validation
       |
       v
Storage
       |
       v
Dashboard Update
```

### 7.2 Example AI Output

Input:

"Hey JoJo, remind me to review the PR by EOD."

Expected JSON:

```json
{
  "intent": "create_task",
  "title": "Review PR",
  "description": "Review the pending pull request",
  "dueDate": "2026-12-20",
  "priority": "normal",
  "status": "pending",
  "source": "voice"
}
```

### 7.3 AI Intent Types

Initially support:

```text
CREATE_TASK
CREATE_NOTE
CREATE_MEETING_NOTE
CREATE_REMINDER
UPDATE_TASK
COMPLETE_TASK
SEARCH_MEMORY
ASK_QUESTION
CREATE_DECISION
```

### 7.4 AI Processing Rules

1. Never invent missing information.
2. Preserve the original user transcription.
3. Do not assume an unspecified deadline.
4. Extract multiple action items from a single input.
5. Associate people and topics when identifiable.
6. Link new discussions with existing related topics.
7. Ask clarification questions when required.
8. Validate AI-generated JSON before saving.
9. Never mark a task completed unless the user indicates completion.
10. Maintain references between tasks and their original notes.

---

## 8. Conversational Memory and Retrieval

This feature differentiates JoJo from ordinary note-taking applications.

### 8.1 Example Scenario

Day 1:

User discusses invoice regeneration with Parag.

Day 2:

User investigates Azure Service Bus.

Day 3:

User discovers the background job responsible for regeneration.

JoJo should understand that these discussions are related.

### 8.2 Retrieval Pipeline

```text
User Question
      |
      v
Intent Detection
      |
      v
Identify Entities
(People, Topics, Dates)
      |
      v
Search Historical Notes
      |
      v
Retrieve Related Tasks
      |
      v
Build Relevant Context
      |
      v
LLM Answer Generation
      |
      v
Answer + Source References
```

### 8.3 Search Strategy

Use a combination of:

- Exact keyword search.
- Person-based filtering.
- Date-based filtering.
- Topic-based filtering.
- Semantic vector search.

Start with keyword and structured searches. Introduce embeddings and vector search when the amount of stored information grows.

The AI should always cite the original note date or source when answering historical questions.

---

## 9. Development Roadmap

Development should be incremental. Avoid building the complete AI assistant in the first iteration.

### Phase 1: Basic Application and Note Management

Goal: Build the foundation.

Features:

- React application.
- ASP.NET Core Web API.
- Daily dashboard.
- Text input.
- Create and view notes.
- Save Markdown files.
- Today / Yesterday / Previous dates.
- Basic task extraction using AI.

Deliverable: A working application that accepts text and saves organized notes.

### Phase 2: Voice Integration

Goal: Enable natural voice-based capture.

Features:

- Microphone integration.
- Audio recording.
- Speech-to-text.
- Transcription display.
- AI processing.
- Structured task extraction.
- Voice input confirmation.

Deliverable: Users can speak naturally and JoJo automatically creates notes and tasks.

### Phase 3: Task Management

Goal: Manage commitments.

Features:

- Task list.
- Due dates.
- Priority.
- Task status.
- Edit and delete.
- Mark as completed.
- Filter by date and category.
- Link tasks with meeting notes.

Deliverable: Complete daily task management.

### Phase 4: Intelligent Memory

Goal: Make historical information searchable.

Features:

- Ask JoJo interface.
- Historical note search.
- Person-based retrieval.
- Topic-based retrieval.
- Related task retrieval.
- Conversational answers.
- Source references.

Deliverable: Users can ask questions about previous discussions and retrieve accurate information.

### Phase 5: Reminders and Summaries

Goal: Improve productivity.

Features:

- Scheduled reminders.
- Browser notifications.
- Overdue task detection.
- Daily summary.
- Weekly summary.
- Pending task overview.

Deliverable: JoJo becomes an active productivity assistant.

### Phase 6: Advanced Integrations

Potential future features:

- Microsoft Teams.
- Outlook.
- Google Calendar.
- GitHub.
- Azure DevOps.
- Meeting transcription.
- Automatic meeting summaries.
- Desktop application.
- Offline AI processing.

These integrations are optional and should not delay the initial MVP.

---

## 10. Initial API Design

Proposed ASP.NET Core endpoints:

### Notes

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/notes` | Create a note |
| GET | `/api/notes` | Get notes |
| GET | `/api/notes/{id}` | Get a specific note |
| PUT | `/api/notes/{id}` | Update a note |
| DELETE | `/api/notes/{id}` | Delete a note |

### Tasks

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/tasks` | Create task |
| GET | `/api/tasks` | Get tasks |
| GET | `/api/tasks/today` | Today's tasks |
| PUT | `/api/tasks/{id}` | Update task |
| PATCH | `/api/tasks/{id}/complete` | Complete task |
| DELETE | `/api/tasks/{id}` | Delete task |

### AI

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/ai/process` | Process text input |
| POST | `/api/ai/transcribe` | Transcribe voice input |
| POST | `/api/ai/ask` | Ask questions about memory |
| POST | `/api/ai/summarize` | Generate summaries |

### Search

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/search` | Search all notes |
| GET | `/api/search/people/{name}` | Search by person |
| GET | `/api/search/topics/{topic}` | Search by topic |

These are proposed API contracts; request and response DTOs will be finalized during implementation.

---

## 11. Suggested Frontend Screens

### Screen 1: Dashboard

- Today's date.
- Quick voice input.
- Today's tasks.
- Recent notes.
- Pending reminders.
- Completed tasks.

### Screen 2: Historical Timeline

- Yesterday.
- Previous days.
- Weekly overview.
- Date navigation.
- Daily activity history.

### Screen 3: All Tasks

- Pending.
- In Progress.
- Completed.
- Overdue.
- Filter by priority and date.

### Screen 4: Ask JoJo

- Conversational input.
- Voice question support.
- Historical context retrieval.
- Source-linked answers.

### Screen 5: Note Details

- Original transcription.
- AI-generated summary.
- Meeting information.
- Extracted action items.
- Related people.
- Related discussions.

---

## 12. Non-Functional Requirements

### Performance
- Fast dashboard loading.
- Asynchronous AI processing.
- Efficient note retrieval.
- Avoid unnecessary LLM calls.

### Reliability
- Preserve original transcriptions.
- Validate AI-generated data.
- Avoid duplicate task creation.
- Maintain stable record identifiers.
- Handle failed AI requests gracefully.

### Privacy and Security
- Local-first data storage.
- No automatic sharing of notes.
- Secure API keys.
- Protect confidential client information.
- Encrypt sensitive stored data.
- Obtain user permission before accessing microphone.

### Maintainability
- Separate AI processing from business logic.
- Keep storage implementation independent.
- Use interfaces for external AI providers.
- Maintain structured DTOs.
- Keep the architecture extensible.

---

## 13. Future Vision

JoJo should eventually become a personal AI assistant that understands the user's professional activities.

Imagine opening your computer in the morning:

**JoJo:**

"Good morning! Here is your overview:

- 4 pending tasks from yesterday.
- 2 new meeting discussions.
- 1 overdue investigation.
- 3 reminders scheduled for today.

You also have an unresolved invoice regeneration investigation from your discussion with Parag."

You can then ask:

"JoJo, what should I focus on today?"

JoJo can prioritize tasks using deadlines, importance and existing commitments.

This is the long-term vision: a personal assistant that maintains continuity across your workday.

---

## 14. MVP Scope – What We Should Actually Build First

To avoid overengineering, the first version should include only:

1. React + TypeScript frontend.
2. ASP.NET Core Web API.
3. Voice and text input.
4. Speech-to-text integration.
5. LLM-based intent detection.
6. Automatic task and note extraction.
7. Markdown + JSON local storage.
8. Today / Yesterday / This Week dashboard.
9. Basic task management.
10. Historical keyword-based search.

Do not implement initially:

- Always-listening wake word.
- Automatic meeting recording.
- Multiple external integrations.
- Complex agent orchestration.
- Distributed architecture.
- Cloud synchronization.
- Advanced vector database.

Add these only when the basic application works reliably.

---

## 15. Project Success Criteria

The MVP will be considered successful when:

- A user can capture a thought without manually creating a task.
- Voice input can generate multiple structured action items.
- Notes are automatically organized by date.
- Users can view previous days and weekly activities.
- Tasks can be updated and marked completed.
- Users can search previous notes.
- JoJo can answer questions using previously saved information.
- Historical answers reference their original notes.
- The original transcription is preserved.

## Final Product Vision

JoJo is not intended to replace a traditional task manager or note-taking application.

It is intended to eliminate the mental effort required to remember, organize and retrieve information.

**Capture everything. Remember anything. Never lose context.**

*Project: JoJo – AI-Powered Personal Productivity Assistant*  
*Initial Architecture: Local-First Web Application*  
*Backend: ASP.NET Core Web API*  
*Frontend: React + TypeScript*  
*AI: Speech-to-Text + LLM + Conversational Memory*
