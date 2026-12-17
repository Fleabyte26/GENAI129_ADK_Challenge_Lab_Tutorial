# GENAI129 - Deploy an Agent with Agent Development Kit (ADK): Challenge Lab

This lab runs inside a simulated Google Cloud console with a 23-step guide panel on the right. The panel tells you where to click and has a Copy button on most commands, so use it. This file covers the places where the panel leaves you on your own or its Copy button gives you something that must be changed first. Confirmed in a 20261217 run.

## Known lab traps/bugs (read first)

1. Two consoles. Do everything in the Simulated Console tab (address starts with console-simulator). The real Google Cloud console also opens and looks right, but it shows "Ask your admin to enable required APIs" and nothing done there is graded.
2. The guide panel may start collapsed. Open it with the small arrow at the top of the right edge, above "1/23 steps".
3. The terminal is scripted. It only reacts to the commands the panel expects. Anything else (sed, curl, your own script) prints "command executed in simulated Cloud Shell" and changes nothing, which looks like success. Use the panel's commands.
4. Task 2: the panel's .env block contains SEARCH_ENGINE_ID=YOUR_ID. Pasted as is, the search agent points at nothing. Replace YOUR_ID with your Paint Search App ID before pasting (step 3 below).
5. There are several files named agent.py, tools.py and __init__.py at different levels. After opening one, read the path line at the top of the editor and confirm it matches the path in this file.
6. The editor may indent pasted lines deeper than their neighbours. Inside the parentheses of Agent( ... ) that is harmless. In tools.py it is not: the two lines must line up with the docstring.
7. Task 4: set_session_value must return a dictionary with the key 'status', not a plain string.
8. Task 4: the template keys use single braces with a question mark inside: {COVERAGE_RATE?} and {PRICE?}.
9. Task 5: the deploy command has no Copy button. The blue chips in the panel copy when clicked, but only in pieces. The full command is in step 7 below.
10. Task 5 IAM: tick "Include Google-provided role grants" or the service agent is hidden. Edit the account ending in gcp-sa-aiplatform-re, not the lookalike ending in gcp-sa-aiplatform. Widen the browser window first; in a narrow window the principal column is unreadable.
11. The conversations are scripted. Send exactly the prompts in the panel, in order, one at a time, and nothing extra. An extra message gets a canned "follow the panel" reply.
12. Click Check my progress on the lab page tab after each task. If a check fails after a clean step, wait 30-60 seconds and click again. Check the lab countdown rather than the advertised duration.

## Task 1. Create the search app (panel steps 1-5)

Follow the panel. The values it asks for:

- Left sidebar: Search & RAG > Search App, then Create on the Custom search (general) card
- App name: Paint Search. Company name: Cymbal Shops. Location: global (Global)
- Create Data Store: Cloud Storage, data type Documents, File, and the file path the panel gives ending in -bucket/Cymbal_Shops_Paint_Datasheets.pdf
- Location: global. Data store name: Cymbal Paint
- Expand Document processing options: Document parser Layout Parser, then tick both Enable table annotation and Include ancestor headings in chunks (they only appear after choosing Layout Parser)
- Pricing model: General pricing, Create
- Back on the Data step, Cymbal Paint is ticked: Continue, then Create

When the app page opens, copy the App ID shown under "This is your Paint Search app!" (it looks like paint-search_1234567890123). You need it in Task 2.

Check my progress: Create a data store and search app

## Task 2. Install ADK and set up the environment (panel steps 1-6)

### 1. Open Cloud Shell

Click the Activate Cloud Shell icon in the top bar, Authorize if asked, then Open in new window. In the editor click Open Home Directory.

### 2. Copy the starter files and install

Use the panel's Copy button for the gcloud storage cp command and for the install commands. A red pip "dependency resolver" error is harmless if the next line says Successfully installed.

### 3. Write .env with your real App ID

Click Copy on the panel's .env block, paste it into any text editor, replace YOUR_ID with your App ID from Task 1, then paste the edited block into the terminal. The last line of what you paste should look like this, with your own number:

```
SEARCH_ENGINE_ID=paint-search_1234567890123
```

If you already pasted it with YOUR_ID, the terminal prints a red note telling you to replace it. Paste the corrected block again; it overwrites the file. The values should include MODEL=gemini-3.8-flash and GOOGLE_CLOUD_LOCATION=us-central1.

### 4. Copy .env into the agent folder

```bash
cp .env paint_agent/.env
```

## Task 3. Debug the Paint Agent (panel steps 1-3)

### 5. See the error, fix agent.py, test

Run the agent and send hello, then yes:

```bash
adk run paint_agent
```

You should get "400 INVALID_ARGUMENT ... Multiple tools are supported only when they are all search tools". That error is the expected result of this step.

Open adk_challenge_lab > paint_agent > agent.py (the path line must not contain sub_agents). The AgentTool import is already there. At the bottom of the file, replace the sub_agents line and the tools list with:

```python
    sub_agents=[room_planner_agent],
    tools=[
        set_session_value,
        AgentTool(
            agent=search_agent,
            skip_summarization=False,
        ),
    ],
```

Leave the closing ) on the last line. Save with Ctrl+S. The fix: search_agent comes out of sub_agents and goes into tools, wrapped in AgentTool.

Run `adk run paint_agent` again and send:

```
What are the prices of EcoGreens and Forever Paint?
```

You should get €35.00 and €40.00 per 2.5 liter container. Type exit.

Check my progress: Debug your agent

## Task 4. Save and utilize shared state (panel steps 1-4)

### 6. Fix tools.py and the coverage calculator, test in the Dev UI

Open adk_challenge_lab > paint_agent > tools.py. Replace the line return {"status": "tool not implemented"} with these two lines, lined up with the docstring above them:

```python
    tool_context.state[key] = value
    return {"status": f"stored '{value}' in '{key}'"}
```

Save. Then open adk_challenge_lab > paint_agent > sub_agents > room_planner > sub_agents > coverage_calculator > agent.py. In the instruction text, change the two bare words so the lines read:

```
        - The coverage rate of the paint they have chosen is {COVERAGE_RATE?},
```

```
        - The price is {PRICE?} per bucket, so the total cost is:
```

Save. Start the Dev UI:

```bash
adk web --allow_origins "regex:https://.*\.cloudshell\.dev"
```

Click the http://127.0.0.1:8000 link. Click Select an app, choose paint_agent, and send these seven prompts, one at a time:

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

After the EcoGreens reply, the State tab (top left: Info, State, Artifacts, Evals) shows SELECTED_PAINT, COVERAGE_RATE and PRICE. The final reply should be 74 square meters, 7.4 liters, 3 buckets, 105.00 €. Stop the server in the Cloud Shell tab with Ctrl+C.

Check my progress: Set and utilize session state

## Task 5. Deploy to Agent Runtime (panel steps 1-2)

### 7. Deploy

With the terminal in ~/adk_challenge_lab:

```bash
adk deploy agent_engine --display_name="Paint Agent" paint_agent
```

It finishes quickly and prints a green line: Created agent engine: projects/NUMBER/locations/us-central1/reasoningEngines/ID. Copy the whole projects/... string and keep it for Task 6.

### 8. Grant the two roles

In the Simulated Console tab go to IAM & Admin > IAM. Tick Include Google-provided role grants. Find the row for service-NUMBER@gcp-sa-aiplatform-re.iam.gserviceaccount.com (AI Platform Reasoning Engine Service Agent) and click its pencil. Add both roles, Agent Platform User and Discovery Engine User, and click Save.

Check my progress: Deploy to Agent Runtime

## Task 6. Query the deployed agent (panel steps 1-3)

### 9. Point Chainlit at the agent and launch it

Open adk_challenge_lab > chainlit_ui > app.py. On the client.agent_engines.get line, replace YOUR_AGENT_RESOURCE_NAME with your resource name from step 7, keeping the quotation marks. The line ends up like this, with your own numbers:

```python
agent = client.agent_engines.get(name="projects/NUMBER/locations/us-central1/reasoningEngines/ID")
```

Save. Then click Copy on the panel's block and run it. It moves into chainlit_ui, installs one package, and runs `chainlit run app.py`. Click the http://localhost:8000 link.

### 10. Run the final conversation

Send these eight prompts, one at a time:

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
Always two coats.
```

```
The baby's room is 3m by 3m. 2.5m high. 1 door, 1 window.
```

After "Always two coats." you should see 77 square meters, 4 buckets, €160.00. After the last prompt, 53 square meters, 3 buckets, €120.00, and a total of 7 buckets, €280.00. Send nothing more.

Check my progress: Configure a frontend to query your agent

Done: 100/100.

## Quiz

This lab has no quiz questions.
