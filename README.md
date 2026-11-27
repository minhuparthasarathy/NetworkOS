# NetWorkOS — AI-Powered Collaborator Memory

**Turn conversations into connections, and connections into knowledge.**

NetWorkOS is an AI-powered collaborator memory system built using **Antigravity CLI** and **Obsidian**. It transforms natural-language descriptions of people and professional interactions into a structured, searchable engineering knowledge graph.

Instead of losing valuable connections in scattered notes, NetWorkOS helps you remember people, their skills, projects, technologies, interests, and the events where you met them.

You can describe someone in plain English, let AI organize the information into Markdown notes, and later ask questions to discover relevant people and connections.

## Key Features

- **Natural-Language Capture:** Describe people and interactions in plain English.
- **Automatic Note Creation:** Generate structured Markdown profiles for collaborators.
- **Profile Updates:** Add new information to existing profiles instead of creating duplicates.
- **Structured Collaborator Profiles:** Organize education, skills, technologies, interests, projects, events, and collaboration history.
- **Obsidian Wiki Links:** Connect related people, skills, technologies, projects, and events.
- **Knowledge Graph:** Visualize relationships between different entities.
- **Natural-Language Queries:** Find people based on skills, interests, previous meetings, or project requirements.
- **Local Markdown Storage:** Keep your knowledge base human-readable and under your control.

## How NetWorkOS Works

1. **Capture:** Describe a person or professional interaction in natural language.
2. **Extract:** Antigravity identifies relevant information.
3. **Organize:** It creates or updates the appropriate Markdown notes.
4. **Connect:** Related people, skills, projects, technologies, and events are connected using Obsidian wiki links.
5. **Discover:** Ask questions and search your knowledge base to find useful connections.

---

# Getting Started

This guide walks you through setting up NetWorkOS from scratch on Windows using PowerShell.

## 1. Prerequisites

Install the following tools before proceeding.

| Tool | Purpose | Installation |
|---|---|---|
| Git | Clone the repository | [Git](https://git-scm.com/downloads) |
| Obsidian | Store and visualize the knowledge base | [Obsidian](https://obsidian.md/) |
| Antigravity | AI-assisted development environment | [Antigravity](https://antigravity.google/) |
| Antigravity CLI | Interact with the AI from your terminal | Configure through your Antigravity installation |

You will also need an account and access to the AI capabilities required by your Antigravity setup.

**Important:** Installing the Antigravity application and having its CLI available in PowerShell are separate things. Make sure the CLI is installed and configured.

## 2. Clone the Repository

Open PowerShell and navigate to the directory where you want to store the project.

For example, to use your Desktop:

```powershell
cd $HOME\Desktop
```

Clone the repository:

```powershell
git clone https://github.com/minhuparthasarathy/NetworkOS.git
```

Navigate into the project:

```powershell
cd NetworkOS
```

Verify that you are inside the correct directory:

```powershell
Get-Location
```

You should see a path ending in:

```text
NetworkOS
```

**Important:** Run all Antigravity CLI commands from this project directory. This ensures that the AI works with the correct files and Obsidian vault.

## 3. Set Up the Obsidian Vault

Open Obsidian.

1. Select **Open folder as vault** from the vault selection screen.
2. Navigate to the cloned `NetworkOS` directory.
3. Select the `NetworkOS` folder.
4. Open the vault.

Your repository itself is your Obsidian vault. You do not need to create a separate vault or move the Markdown files elsewhere.

Once opened, you should be able to see files such as:

```text
NetworkOS/
├── README.md
├── collaborator.md
└── LICENSE
```

As you use the system, additional collaborator and entity notes will appear in this folder.

## 4. Verify Antigravity CLI

Open a new PowerShell terminal.

Navigate to your repository again if necessary:

```powershell
cd $HOME\Desktop\NetworkOS
```

Check whether the CLI is available:

```powershell
agy --version
```

Check the available commands:

```powershell
agy --help
```

If PowerShell reports that `agy` is not recognized, the CLI is either not installed or its executable directory is not available in your PATH. Complete the CLI installation and configuration before continuing.

## 5. Start Your First NetWorkOS Conversation

This is one of the most important steps.

Antigravity CLI conversations are not automatically configured to follow the NetWorkOS instructions just because the repository is open.

You must explicitly instruct the AI to read and follow `collaborator.md`.

From your `NetworkOS` directory, run:

```powershell
agy -i "You are the AI engine powering NetWorkOS. Read README.md and collaborator.md before doing anything. This repository is my Obsidian vault. Follow collaborator.md as your primary operating instructions. Create or update collaborator profiles based on natural-language descriptions. Preserve existing information, avoid duplicates, and connect people, skills, technologies, projects and events using Obsidian wiki links. When I ask questions, search the existing Markdown notes and answer using the knowledge base. Make actual changes to files when required, not just suggestions. Do not overwrite existing information. First inspect the existing notes and confirm that you are ready."
```

This opens a new interactive Antigravity conversation with the initial instructions.

Wait for Antigravity to inspect the repository and confirm that it is ready.

**Do not skip this step.** It establishes the intended NetWorkOS workflow for that conversation.

## 6. Capture Your First Collaborator

Once Antigravity has loaded the instructions, describe a person naturally.

For example:

```text
I met Arun Kumar at the NEC Workshop.
He is a second-year CSE student at CIT.
He knows Java and Spring Boot and is interested in AI.
```

Antigravity should:

- Extract the relevant information.
- Create a Markdown profile named `Arun Kumar.md`.
- Organize the information into structured fields.
- Link related entities using Obsidian wiki links.
- Avoid storing duplicate collaborator profiles.

Open Obsidian and check the newly created note.

## 7. Update an Existing Collaborator

You do not need to create a new profile every time you learn something about someone.

For example:

```text
Update Arun Kumar's profile.

He has started learning Docker and PostgreSQL.
He is working on an AI Internship Recommendation Engine
and is collaborating with Sarah Thomas.
```

Antigravity should locate the existing profile and add the new information without removing the previously captured details.

## 8. Query Your Knowledge Base

You can now ask questions in natural language.

Try queries such as:

```text
Who knows Java and Docker?
```

```text
Who is interested in AI?
```

```text
Who did I meet at the NEC Workshop?
```

```text
Which collaborators have experience with Spring Boot?
```

```text
Who could be a suitable teammate for a hackathon?
```

Antigravity should search the existing Markdown notes and return relevant results based on the information stored in your knowledge base.

## 9. Visualize Your Knowledge Graph

Open Obsidian and use its Graph View.

You can explore connections between:

- Collaborators
- Skills and technologies
- Projects
- Events
- Other related entities

As more information is captured, the knowledge graph becomes richer and more useful.

---

# Starting a New Conversation Later

You do not need to repeat the entire setup every time.

Whenever you want to start a fresh NetWorkOS session:

**Step 1:** Open PowerShell.

**Step 2:** Navigate to the repository:

```powershell
cd $HOME\Desktop\NetworkOS
```

**Step 3:** Start a new interactive conversation using the same initialization prompt from Step 5.

You can also use this shorter prompt after you understand the workflow:

```powershell
agy -i "Start a new NetWorkOS session. Read collaborator.md and README.md, inspect the existing Obsidian vault, and follow all collaborator memory instructions. Create and update actual Markdown notes, preserve existing information, maintain wiki links, avoid duplicates, and search the knowledge base when I ask questions."
```

**Important distinction:**

- `agy -i "..."` starts a new interactive conversation.
- `agy --conversation=CONVERSATION_ID` resumes an existing conversation.
- `agy -c` continues the most recent conversation.

For a fresh session, use the first command with the initialization prompt.

Each new conversation should be initialized with the NetWorkOS instructions because you should not assume that previous conversation context carries over.

---

# Example Workflow

Here is a complete example of how you might use NetWorkOS in everyday situations.

### Initial capture

**You:**

"I met Priya Sharma at a hackathon. She knows Python, React and Firebase. She is interested in AI/ML and is working on a healthcare technology project."

**NetWorkOS:**

Creates `Priya Sharma.md` and connects the relevant technologies and project.

### Follow-up update

**You:**

"Priya has also started learning TensorFlow and is interested in participating in more hackathons."

**NetWorkOS:**

Updates her existing profile rather than creating another one.

### Knowledge discovery

**You:**

"Who in my network knows React and is interested in AI?"

**NetWorkOS:**

Searches the existing collaborator notes and identifies relevant people.

---

# Troubleshooting

Some common issues you might encounter while setting up NetWorkOS are covered below.

### 1. `agy` is not recognized

**Problem:** PowerShell displays an error such as:

```text
agy : The term 'agy' is not recognized...
```

**Solution:**

- Verify that Antigravity CLI is installed.
- Check that its executable directory is available in your system PATH.
- Restart PowerShell after configuring the installation.
- Verify again using:

```powershell
agy --version
```

### 2. Antigravity displays help instead of opening a conversation

**Problem:** Running `agy -i` alone displays usage information or exits.

**Solution:**

Provide an initial prompt when starting the interactive session:

```powershell
agy -i "Read collaborator.md and initialize the NetWorkOS workflow."
```

### 3. Antigravity does not recognize the NetWorkOS instructions

**Problem:** The AI responds without following the collaborator capture rules.

**Solution:**

Make sure:

- Your terminal is inside the `NetworkOS` directory.
- `collaborator.md` exists in the repository.
- Your initial prompt explicitly tells Antigravity to read and follow `collaborator.md`.

You can verify your current directory using:

```powershell
Get-Location
```

### 4. New notes do not appear in Obsidian

**Problem:** Antigravity creates Markdown files, but they are not immediately visible in Obsidian.

**Solution:**

- Verify that Obsidian has opened the same `NetworkOS` folder used by Antigravity.
- Refresh the Obsidian file explorer.
- Check the repository directory in File Explorer to confirm that the Markdown files were created.

### 5. Antigravity creates duplicate collaborator notes

**Problem:** A collaborator already exists, but another profile is created.

**Solution:**

Ask Antigravity to inspect existing notes and match the collaborator before creating a new profile. Ensure that it follows the deduplication instructions in `collaborator.md`.

### 6. Antigravity only suggests changes instead of creating notes

**Problem:** The AI explains what should be created but does not modify the files.

**Solution:**

Explicitly ask it to make the actual changes:

```text
Please create or update the actual Markdown files in this
Obsidian vault. Do not just suggest the content.
Preserve existing information and show me which files changed.
```

Review any permission requests before approving file modifications.

---

# Project Structure

The repository starts with the following core files:

```text
NetworkOS/
├── collaborator.md       # Core collaborator memory instructions
├── README.md             # Project documentation
├── LICENSE               # MIT License
└── .obsidian/             # Local Obsidian vault configuration
```

As the knowledge base grows, additional Markdown notes are generated.

For example:

```text
NetworkOS/
├── README.md
├── collaborator.md
├── LICENSE
├── Arun Kumar.md
├── Priya Sharma.md
├── Java.md
├── Docker.md
├── Spring Boot.md
└── AI Internship Recommendation Engine.md
```

The exact files depend on the information you capture and the entities connected to your collaborators.

# Technology Stack

| Technology | Purpose |
|---|---|
| Antigravity CLI | AI-assisted natural-language capture and knowledge management |
| Obsidian | Local knowledge management and graph visualization |
| Markdown | Human-readable storage |
| Obsidian Wiki Links | Connections between related notes |

# Potential Use Cases

- **Hackathon Networking:** Find people with complementary skills when forming teams.
- **Developer Communities:** Remember members, their interests, and technical expertise.
- **Event Follow-Ups:** Recall people you met at workshops, conferences, and meetups.
- **Project Collaboration:** Identify people with relevant experience for a new project.
- **Personal Knowledge Management:** Build a connected record of professional relationships over time.

# Future Improvements

Potential directions for extending NetWorkOS include:

- More advanced natural-language search across collaborator notes.
- Improved duplicate detection and profile merging.
- Timeline views for meetings, events, and interactions.
- Richer relationship visualizations.
- Structured validation to keep collaborator information consistent.

# License

This project is licensed under the **MIT License**. See [LICENSE](LICENSE) for details.

---

**NetWorkOS — Turn conversations into connections, and connections into knowledge.**
