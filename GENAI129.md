# GENAI129 - Deploy an Agent with Agent Development Kit (ADK): Challenge Lab

DRAFT, NOT YET RUN on the simulated-console version of this lab. Delete this line after a passing run.

This lab now runs inside a simulated Google Cloud console with a right-hand guide panel. The panel tells you where to click; this file gives you the answers the panel expects: the search app settings, the three code fixes, the IAM roles, and the exact conversations the checker looks for. Lines marked "Wait:" are the slow steps.

## Known lab traps/bugs (read first)

1. The simulated terminal may not behave like real Cloud Shell. If a pasted block is rejected, use the command shown in the guide panel for that step, and make the code fixes in the simulated Cloud Shell Editor instead (each fix is described in one sentence above its block).
2. Task 3 bug: ADK does not allow a search tool to sit beside ordinary function tools or sub-agents on the same agent. The fix is to remove search_agent from sub_agents and wrap it in AgentTool in the root agent's tools list.
3. Task 4 template keys need the question mark: {COVERAGE_RATE?} and {PRICE?}. Without the ?, the agent errors when the key is not in state yet.
4. Task 5 IAM timing: the Reasoning Engine service agent (service-PROJECT_NUMBER@gcp-sa-aiplatform-re.iam.gserviceaccount.com) only exists once a deployment has started. Grant the roles after starting the deploy, not before.
5. In the IAM list, Google-managed service agents are hidden unless you tick "Include Google-provided role grants".
6. The checkers look for specific conversations. Type the prompts in this file exactly, in order, and let each answer finish before sending the next.
7. The checker lags. If a check fails after a step ran cleanly, wait 30-60 seconds and click again.
8. Check the lab countdown rather than the advertised duration.

## Task 1. Create the search app (console, follow the guide panel)

Settings the panel expects:

- App type: custom search, named Paint Search
- Data store: Cloud Storage, pointing at Cymbal_Shops_Paint_Datasheets.pdf in the lab bucket
- Parsing: Layout Parser, with chunking enabled
- Attach the data store to the app and launch it

Check my progress: Create a data store and search app

## Task 2. Install ADK and set up the environment

### 1. Setup values

```bash
gcloud config get-value project > ~/project
gcloud projects describe `cat ~/project` --format='value(projectNumber)' > ~/projnum
echo "us-central1" > ~/region          # verify against the guide panel
echo "gemini-2.5-flash" > ~/model      # verify: the MODEL value the guide panel gives for .env
head ~/project ~/projnum ~/region ~/model
```

### 2. Copy the starter files and install

```bash
cd ~
gcloud storage cp -r gs://`cat ~/project`-bucket/adk_challenge_lab .
export PATH="`printenv PATH`:`printenv HOME`/.local/bin"
python3 -m pip install -r adk_challenge_lab/requirements.txt
python3 -m pip install chainlit==2.11.1
```

Wait: a minute or two for the installs. If the panel shows a different chainlit version, use the panel's.

### 3. Find the search engine ID and write .env

```bash
curl -s -H "Authorization: Bearer `gcloud auth print-access-token`" \
  -H "X-Goog-User-Project: `cat ~/project`" \
  "https://discoveryengine.googleapis.com/v1/projects/`cat ~/project`/locations/global/collections/default_collection/engines" \
  | grep -o 'paint-search_[0-9]*' | head -n 1 > ~/engine
cat ~/engine
```

You should see an ID like paint-search_1234567890. If the file is empty (the simulator may not allow this call), copy the Paint Search app ID from the app's page in the console and save it by hand: `echo "paint-search_YOUR_ID" > ~/engine`

```bash
cd ~/adk_challenge_lab
cat > .env <<EOF
GOOGLE_GENAI_USE_VERTEXAI=TRUE
GOOGLE_CLOUD_PROJECT=`cat ~/project`
GOOGLE_CLOUD_LOCATION=`cat ~/region`
RESOURCES_BUCKET=`cat ~/project`-bucket
MODEL=`cat ~/model`
SEARCH_ENGINE_ID=`cat ~/engine`
EOF
cp .env paint_agent/.env
cat paint_agent/.env
```

You should see six lines with real values, and SEARCH_ENGINE_ID not empty. If the guide panel lists different .env keys, use the panel's keys with these values.

## Task 3. Debug the Paint Agent

### 4. See the error

```bash
cd ~/adk_challenge_lab
adk run paint_agent
```

Type `hello`. You should get the error about combining the search tool with other tools or sub-agents. Exit with Ctrl+C.

### 5. Fix paint_agent/agent.py

The fix: import AgentTool, take search_agent out of sub_agents, and add AgentTool(agent=search_agent) to the root agent's tools.

```bash
cat > ~/adk_challenge_lab/paint_agent/agent.py <<'EOF'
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
cd ~/adk_challenge_lab
adk run paint_agent
```

Send these three prompts, one at a time:

```
hello
```

```
yes
```

```
What are the prices of EcoGreens and Forever Paint?
```

You should get 35 € and 40 €. Exit with Ctrl+C.

Check my progress: Debug your agent

## Task 4. Save and utilize shared state

### 6. Fix tools.py and the coverage calculator, then start the Dev UI

Two fixes: set_session_value must write to tool_context.state[key], and the coverage calculator's instruction must read the rate and price with {COVERAGE_RATE?} and {PRICE?}.

```bash
cat > ~/adk_challenge_lab/paint_agent/tools.py <<'EOF'
from dotenv import load_dotenv
import os
from google.adk.tools import ToolContext

load_dotenv()

async def set_session_value(tool_context: ToolContext, key: str, value: str):
    """Sets a value in the tool_context's state dictionary."""
    tool_context.state[key] = value
    return f"stored '{value}' in '{key}'"
EOF
cat > ~/adk_challenge_lab/paint_agent/sub_agents/room_planner/sub_agents/coverage_calculator/agent.py <<'EOF'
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
cd ~/adk_challenge_lab
adk web --allow_origins "regex:https://.*\.cloudshell\.dev"
```

Open the ADK Dev UI (Web Preview on port 8000, or the Dev UI link the simulator gives you). Select paint_agent and send these seven prompts, one at a time:

```
hello
```

```
yes
```

```
I'd like to use EcoGreens
```

```
Just one room, my office
```

```
Deep Ocean
```

```
3m by 4m. 3m high. 1 door, 2 windows.
```

```
Two coats.
```

You should end with a total of 74 square meters and a bucket count and price. Stop the server with Ctrl+C.

Check my progress: Set and utilize session state

## Task 5. Deploy to Agent Runtime

### 7. Start the deploy

```bash
cd ~/adk_challenge_lab
adk deploy agent_engine --display_name="Paint Agent" paint_agent
```

Wait: 5 to 8 minutes in real Cloud Shell; the simulator may jump ahead. While it runs, open a SECOND terminal for the next block.

### 8. Grant the two roles (second terminal)

```bash
gcloud projects add-iam-policy-binding `cat ~/project` \
  --member="serviceAccount:service-`cat ~/projnum`@gcp-sa-aiplatform-re.iam.gserviceaccount.com" \
  --role="roles/discoveryengine.user"
echo "service-`cat ~/projnum`@gcp-sa-aiplatform-re.iam.gserviceaccount.com"
```

That grants Discovery Engine User and prints the service agent's address. Grant the second role in the console: IAM & Admin > IAM > Grant Access, paste that address as the new principal, pick the role Agent Platform User, Save. If the first command fails with "service account does not exist", the deploy has not created it yet: wait a minute and paste again (trap 4).

### 9. Save the resource name

When the deploy finishes it prints a line like: Created agent engine: projects/NUMBER/locations/us-central1/reasoningEngines/ID. Copy that whole projects/... string and save it, replacing the placeholder:

```bash
echo "projects/NUMBER/locations/us-central1/reasoningEngines/ID" > ~/resname
cat ~/resname
```

Check my progress: Deploy to Agent Runtime

## Task 6. Query the deployed agent

### 10. Point Chainlit at the agent and launch it

```bash
cat > ~/patch_app.py <<'EOF'
import os, re
path = os.path.expanduser("~/adk_challenge_lab/chainlit_ui/app.py")
name = open(os.path.expanduser("~/resname")).read().strip()
code = open(path).read()
new = re.sub(r"agent = client\.agent_engines\.get\(name=.*?\)", 'agent = client.agent_engines.get(name="' + name + '")', code)
open(path, "w").write(new)
print("app.py updated" if new != code else "NO CHANGE - edit the name= line in app.py by hand")
EOF
python3 ~/patch_app.py
grep -n "agent_engines.get" ~/adk_challenge_lab/chainlit_ui/app.py
cd ~/adk_challenge_lab/chainlit_ui
chainlit run app.py
```

You should see "app.py updated" and the get(name="projects/...") line with your resource name. Open the Chainlit app (Web Preview on port 8000, or the link the simulator gives you) and send these nine prompts, one at a time:

```
hello
```

```
yes
```

```
I'd like to use Forever Paint
```

```
Two rooms. The living room and a baby's room.
```

```
"Sunlight through a canvas tent" for the baby's room and "Coffee Cream" for the living room.
```

```
The living room is 5m by 4m. 2.5m high. 1 door, 3 windows.
```

```
Two coats.
```

```
The baby's room is 3m by 3m. 2.5m high. 1 door, 1 window.
```

```
Always two coats.
```

You should end with 77 square meters for the living room and 53 for the baby's room.

Check my progress: Configure a frontend to query your agent

Done: 100/100.

## Quiz

This lab has no quiz questions.
