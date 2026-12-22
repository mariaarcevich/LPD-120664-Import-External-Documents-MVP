# Import External Documents · MVP (LPD-120664)

> **Concept prototype, subject to change.** This is a design exploration, not a product commitment: features, names and flows may change or never ship. All data shown is fictitious.

Clickable prototype of the MVP of the **Import External Documents** agent, part of the initiative *AI-assisted content lifecycle for marketing teams* (LPD-120660).

From the AI Assistant chat, or from **Import from Google Drive** in the New menus of Contents and Files, the person imports Google Docs and Sheets from Google Drive:

- The agent links the Google account the first time (it can be unlinked in Account Settings › Apps).
- The person selects a folder or single documents in a Google Drive selector, with search. Google Slides can't be imported.
- From a project, "Import the project's documents" opens the selector in the project's folder, with its documents already selected. From a task, the agent imports that task's documents without asking.
- It reads them and shows how they map to the content structures: the structure and the number of contents per document, and the fields that stay empty.
- A document that fits no structure: the agent proposes a new structure (Create It or Leave It Out), so everything imports as structured content.
- It always imports into **Contents** first, as drafts, in a new folder named after the Drive folder. The documents stay in Google Drive as they are.
- From a project or a task, it then adds each content to its subtask, as an asset, in a folder per task. A document for no task stays only in Contents.

Every question in the chat is a decision card: the suggested options first and, last, a field to type another answer.

Flows (Guided menu, bottom left): Import into Contents · Import into a Project · Import into a Task · Import from a New Menu.

Built with the Lexicon Vanilla kit. Open `index.html`; no server needed.
