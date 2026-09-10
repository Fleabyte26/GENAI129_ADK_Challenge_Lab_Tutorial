# GENAI129: Deploy an Agent with Agent Development Kit (ADK) — Complete Student Solution Guide

> **Difficulty Rating:** 9 / 10
> **Focus Areas:** Agent Development Kit (ADK), Vertex AI Agent Engine (Reasoning Engine), Discovery Engine, Multi-Agent Architecture, Chainlit UI
> **Lab Code:** GENAI129

---

## Why Is This Lab So Frustrating for Students?

Most Google Cloud Arcade labs are straightforward bash command copy-pastes. **GENAI129 is different.** It is easily a 9/10 difficulty lab that causes high student drop-off because:

1. **Manual Python Code Editing:** Requires inserting async Python logic, state handling, and template syntax (`{KEY?}`) into existing code files without breaking formatting or indentation.
2. **Agent Architecture Restrictions:** ADK forbids mixing Search tools directly with standard execution tools unless encapsulated in an `AgentTool`.
3. **The IAM Timing Catch-22:** If you try to grant IAM permissions before deploying, the command fails because Google Cloud only provisions the Reasoning Engine service account once deployment starts.
4. **Hidden Console Elements:** The Google Cloud Console IAM list hides Google-managed service agents by default.
5. **Strict Log Evaluation:** The lab grading engine checks Cloud Logging for specific conversation flows before awarding points.

Below is the complete walkthrough with **automated one-click terminal commands** (`cat << 'EOF'`) that patch the code files instantly without needing manual file editing in `nano` or Cloud Shell Editor.

---

## Task 1 & 2: Environment Setup & Search Engine Discovery

Run these commands in Cloud Shell to download the code and set up dependencies:

```bash
gcloud storage cp -r gs://${GOOGLE_CLOUD_PROJECT}-bucket/adk_challenge_lab .
export PATH=$PATH:"/home/${USER}/.local/bin"
python3 -m pip install -r adk_challenge_lab/requirements.txt
python3 -m pip install chainlit==2.11.1
```

### Automatically Discover Your Search Engine ID
Skip navigating through Agent Platform menus. Run this curl snippet in Cloud Shell to fetch your Search Engine ID directly:

```bash
SEARCH_ENGINE_ID=$(curl -s -X GET -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  -H "X-Goog-User-Project: $GOOGLE_CLOUD_PROJECT" \
  "https://discoveryengine.googleapis.com/v1/projects/$GOOGLE_CLOUD_PROJECT/locations/global/collections/default_collection/engines" \
  | grep -o 'paint-search_[0-9]*' | head -n 1)

echo "Discovered Search Engine ID: $SEARCH_ENGINE_ID"
```

### Generate `.env`
```bash
cd ~/adk_challenge_lab

cat << EOF > .env
GOOGLE_GENAI_USE_VERTEXAI=TRUE
GOOGLE_CLOUD_PROJECT=${GOOGLE_CLOUD_PROJECT}
GOOGLE_CLOUD_LOCATION=us-central1
RESOURCES_BUCKET=${GOOGLE_CLOUD_PROJECT}-bucket
MODEL=gemini-2.5-flash
SEARCH_ENGINE_ID=${SEARCH_ENGINE_ID}
EOF

cp .env paint_agent/.env
```

---

## Task 3: Wrap `search_agent` with `AgentTool`

### The Automated Terminal Patch
Paste this block into Cloud Shell to update `paint_agent/agent.py` automatically:

```bash
cat << 'EOF' > ~/adk_challenge_lab/paint_agent/agent.py
# Copyright 2025 Google LLC
from dotenv import load_dotenv
import google.auth
from google.adk.agents import Agent
from google.adk.tools import AgentTool
from google.adk.models import Gemini
from google.genai import types
import google.cloud.logging
import os

from .callback_logging import log_query_to_model, log_model_response
from .sub_agents.room_planner.agent import room_planner_agent
from .sub_agents.search_agent.agent import search_agent
from .tools import set_session_value

load_dotenv()

RETRY_OPTIONS = types.HttpRetryOptions(initial_delay=1, max_delay=3, attempts=30)
cloud_logging_client = google.cloud.logging.Client()
cloud_logging_client.setup_logging()

root_agent = Agent(
    name="paint_agent",
    model=Gemini(model=os.getenv("MODEL"), retry_options=RETRY_OPTIONS),
    instruction="""
    You represent the paint department of Cymbal Shops.

    Information about Cymbal Shops paint, including prices, is available to you
    through the 'search_agent' tool.

    - At the start of a conversation, let the user know you're here to
      help them find the right paint for their project. Ask them if they'd
      like to learn more about the different paint products offered by
      Cymbal Shops.
    - If they say yes, include information about all paint products including
      coverage rate and price.
    - If price and coverage rate aren't returned for some products, look them
      up individually.
    - After they have selected a paint product, use your set_session_value tool
      to  store their selection in the session dictionary with the key
      'SELECTED_PAINT', its coverage rate in 'COVERAGE_RATE', and its price
      per 2.5L container in 'PRICE'.
    - Transfer to the 'room_planner_agent'
    """,
    before_model_callback=log_query_to_model,
    after_model_callback=log_model_response,
    sub_agents=[room_planner_agent],
    tools=[
        set_session_value,
        AgentTool(
            agent=search_agent,
            skip_summarization=False,
        ),
    ],
)
EOF
```

### Verification Conversation
Run the agent:
```bash
cd ~/adk_challenge_lab
adk run paint_agent
```

When prompted by `[user]:`, send:
1. `hello`
2. `yes`
3. `What are the prices of EcoGreens and Forever Paint?`

Once it responds with `35 €` and `40 €`, exit with `Ctrl + C` (or type `exit`), wait 10 seconds, and click **Check my progress** for Task 3.

---

## Task 4: Implement Shared State and Fix Instructions

### The Automated Terminal Patch

#### 1. Overwrite `tools.py`:
```bash
cat << 'EOF' > ~/adk_challenge_lab/paint_agent/tools.py
from dotenv import load_dotenv
import os
from google.adk.tools import ToolContext

load_dotenv()

async def set_session_value(tool_context: ToolContext, key: str, value: str):
    """Sets a value in the tool_context's state dictionary."""
    tool_context.state[key] = value
    return f"stored '{value}' in '{key}'"
EOF
```

#### 2. Overwrite `coverage_calculator/agent.py` to fix the `{COVERAGE_RATE?}` and `{PRICE?}` template keys:
```bash
cat << 'EOF' > ~/adk_challenge_lab/paint_agent/sub_agents/room_planner/sub_agents/coverage_calculator/agent.py
import os
from dotenv import load_dotenv
from google.adk.agents import Agent
from google.adk.models import Gemini
from google.genai import types
from .tools import paint_coverage_calculator
from .....callback_logging import log_query_to_model, log_model_response

load_dotenv()

RETRY_OPTIONS = types.HttpRetryOptions(initial_delay=1, max_delay=3, attempts=30)

coverage_calculator_agent = Agent(
    name="coverage_calculator_agent",
    model=Gemini(model=os.getenv("MODEL"), retry_options=RETRY_OPTIONS),
    instruction="""
    - Ask the user for the following for each room:
        - The room length and width
        - The room height (a typical ceiling height is 2,4-2,7M)
        - The number of doors and windows
    -  Use the 'paint_coverage_calculator' to estimate the amount of
       coverage they will need for each coat. Let them know that two
       coats are recommended and ask them to confirm the number of
       coats they'd like to paint. Store their result as 'coats'
       (default to 2 if they respond with something like 'yes'). 
    - Talk them through the following math for each room:
        - The square meters of paint they need multiplied by
          the number of coats
        - The coverage rate of the paint they have chosen is {COVERAGE_RATE?},
          so they will need X liters.
        - The paint is sold in 2,5L buckets, so rounding up they will
          need Y buckets.
        - The price is {PRICE?} per bucket, so the total cost is:
          [provide total cost].
    - Express enthusiasm for their project and the color they chose.
      Let them know you are there if they need anything else.
    """,
    before_model_callback=log_query_to_model,
    after_model_callback=log_model_response,
    tools=[paint_coverage_calculator],
)
EOF
```

### Verification Conversation
1. Launch the UI:
   ```bash
   adk web --allow_origins "regex:https://.*\.cloudshell\.dev"
   ```
2. Click **Web Preview > Preview on port 8000** in Cloud Shell.
3. Select `paint_agent` from the list and enter this exact flow:
   - `hello`
   - `yes`
   - `I'd like to use EcoGreens`
   - `Just one room, my office`
   - `Deep Ocean`
   - `3m by 4m. 3m high. 1 door, 2 windows.`
   - `Two coats.`
4. When the agent outputs the total of 74 sq meters, close the browser preview tab, press `Ctrl + C` in Cloud Shell, and click **Check my progress** for Task 4.

---

## Task 5: Deploy to Agent Runtime & Fix the IAM Trap

> **CRITICAL TRAP:** The Reasoning Engine service account (`service-<PROJECT_NUMBER>@gcp-sa-aiplatform-re.iam.gserviceaccount.com`) is only generated once deployment kicks off. Do NOT try to run IAM commands beforehand or they will fail.

### 1. Start the Deployment in Terminal 1:
```bash
cd ~/adk_challenge_lab
adk deploy agent_engine --display_name="Paint Agent" paint_agent
```
*(Leave this running — it takes 5 to 8 minutes).* 

### 2. Open a Second Terminal Tab (`+` Icon) and Bind Roles:
In your second tab, run:
```bash
PROJECT_NUM=$(gcloud projects describe $GOOGLE_CLOUD_PROJECT --format="value(projectNumber)")
SA="service-${PROJECT_NUM}@gcp-sa-aiplatform-re.iam.gserviceaccount.com"

# Grant Discovery Engine User via CLI
gcloud projects add-iam-policy-binding $GOOGLE_CLOUD_PROJECT \
  --member="serviceAccount:${SA}" \
  --role="roles/discoveryengine.user"
```

### 3. Grant `Agent Platform User` via Google Cloud Console:
1. In the top search bar of Google Cloud Console, search for **IAM** and go to **IAM & Admin > IAM**.
2. Click **+ Grant Access** near the top.
3. Under **New Principals**, enter:
   ```text
   service-<PROJECT_NUMBER>@gcp-sa-aiplatform-re.iam.gserviceaccount.com
   ```
4. In the role filter, search for and pick **Agent Platform User**.
5. Click **Save**.

### 4. Wait for Deployment Completion
Return to your first terminal tab. Once deployment finishes, it will print:
```text
✔ Created agent engine: projects/<PROJECT_NUM>/locations/us-central1/reasoningEngines/<ENGINE_ID>
```
**Copy this entire resource name.** Then click **Check my progress** for Task 5.

---

## Task 6: Connect Chainlit Frontend & Verify Final Assessment

### 1. Automatically Inject Your Agent Resource Name:
Replace `<PASTE_RESOURCE_NAME_HERE>` with your copied string and run this command:

```bash
RESOURCE_NAME="<PASTE_RESOURCE_NAME_HERE>"

python3 -c "
import re, sys, os
path = os.path.expanduser('~/adk_challenge_lab/chainlit_ui/app.py')
with open(path, 'r') as f:
    code = f.read()
code = re.sub(r'agent = client\.agent_engines\.get\(name=.*?\)', f'agent = client.agent_engines.get(name=\"{sys.argv[1]}\")', code)
with open(path, 'w') as f:
    f.write(code)
print('Updated app.py successfully!')
" "$RESOURCE_NAME"
```

### 2. Launch Chainlit:
```bash
cd ~/adk_challenge_lab/chainlit_ui
chainlit run app.py
```

### 3. Run the Final Verification Script in Web Preview (Port 8000):
1. `hello`
2. `yes`
3. `I'd like to use Forever Paint`
4. `Two rooms. The living room and a baby's room.`
5. `"Sunlight through a canvas tent" for the baby's room and "Coffee Cream" for the living room.`
6. `The living room is 5m by 4m. 2.5m high. 1 door, 3 windows.`
7. `Two coats.`
8. `The baby's room is 3m by 3m. 2.5m high. 1 door, 1 window.`
9. `Always two coats.`

Wait for the agent to finish calculating (77 sq meters for living room, 53 sq meters for baby's room).

Click **Check my progress** on Task 6 — and you will score 100/100!