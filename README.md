
# Bifurcated Context AI Chatbot & Dynamic Plugin Architecture

A highly specialized Streamlit web application designed to solve the problem of context drift during complex research and troubleshooting sessions. This project serves a dual purpose: it implements a **Bifurcated Context Management System** that allows users to branch conversations into isolated sub-topics while preserving parent context, and it uses a **hot-swappable plugin architecture** to dynamically manage UI themes without modifying the base runtime.

## Key Features

* **Bifurcated Context Management (Conversation Branching):** Toggle branching mid-conversation to dive deep into a specific point. The backend harvests ancestral conversation nodes to create a focused chain of inference, allowing you to explore sub-problems without polluting the main conversation thread.
* **Token-Optimized Context Pipeline:** Backend prompts are engineered to extract only relevant ancestral nodes, aggressively cutting API token consumption while maintaining deep contextual relevancy.
* **Dynamic Plugin System (Hot-Swappable Themes):** Features are discovered and loaded dynamically from external directories. The application scans the designated folder, registers available modules, and dynamically imports theme assets at runtime.
* **Visualized Chat Trees:** Includes a sidebar utility that renders your dynamic context tree structure in real-time, helping you track your train of thought down complex analytical rabbit holes.

---

##  System Architecture

The project splits responsibilities cleanly between the frontend interface, tree management utilities, and external plugin classes:

```text
├── app.py                # Main Streamlit application and layout engine
├── Backend/
│   ├── LLM.py            # Token optimization and inference pipeline
│   └── chat_tree.py      # Real-time tree structure visualization generator
└── Themes/               # Plugin directory for hot-swappable custom themes
    ├── default.py
    └── custom_theme_one.py

```

### The Plugin Pattern

Rather than hardcoding theme properties, the application uses Python's `importlib` and `sys.path` manipulation to discover standalone modules at runtime. New themes can be dropped into the `Themes/` directory dynamically:

```python
# Expected structure inside a theme plugin file
class Plugin:
    def __init__(self):
        self.primary_color = "#HEXCODE"
        self.background_color = "#HEXCODE"
        self.secondary_background_color = "#HEXCODE"
        self.text_color = "#HEXCODE"

```

---

##  Technical Deep Dive

### 1. Cached Resource Discovery

To avoid expensive disk I/O operations on every Streamlit state rerun, available plugins are discovered and cached using the `@st.cache_resource` decorator. The runtime strips the file extensions, builds clean metadata titles, and prepares them for the select box.

### 2. Conversational State Machine

The core engine manages conversation graphs using tracking structures:

* `chat_tree_dict`: Tracks node IDs, parent relationships, and short text snippets for the sidebar tree visualization.
* `messages`: Houses raw payloads for the user and AI, tracking chronological context strings.
* `new_line` & `parent_id`: Governs whether new prompts should continue the master thread line or append themselves to a specific ancestral node branch.

---

##  Prerequisites & Installation

1. Clone the repository and navigate into the root folder:
```bash
git clone https://github.com/ChikamsoChidi/Bifurcated-Chatbot
cd Bifurcated-Chatbot

```


2. Install the necessary dependencies:
```bash
pip install streamlit groq python-dotenv

```


3. Run the application:
```bash
streamlit run app.py

```



---

##  Roadmap: Local Edge AI Migration

The next phase of this project involves moving away from cloud-hosted model dependencies toward a localized, privacy-first deployment:

* **Local LLM Integration:** Transition from remote APIs to an on-device deployment running an efficient local model like Gemma 4.
* **Hardware Resource Optimization:** Shift optimization strategies from API token cost-cutting to local hardware orchestration. This includes fine-tuning parameters to balance VRAM usage, CPU offloading, and quantization metrics to maintain real-time response speeds on local machines.
