# SwiftDrop Logistics: AI Voice Agent in Amazon Connect

A demo project that builds an AI voice agent in Amazon Connect for a fictional parcel delivery company, **SwiftDrop Logistics**. The agent:

1. **Answers questions** from the company's delivery policy.
2. **Takes action:** looks up a shipment and reschedules a delivery, using flow modules backed by a Data Table (no Lambda).
3. **Hands off warmly** to a human agent, showing a summary on the agent's screen.

It follows the same architecture as the *Tech With Kobina* tutorial "Build a Complete AI Voice Agent in Amazon Connect (Full Tutorial)", adapted to a new business.

## Files in this repo

| File | What it is |
|---|---|
| `SwiftDrop_AI_Prompt.yaml` | The AI Prompt (Orchestration type) to paste into Amazon Connect |
| `escalate_input_schema.json` | Input schema for the custom **Escalate** (Return to control) tool |
| `shipments_sample_data.csv` | Sample rows for the `shipments` Data Table |

## Naming used throughout

| Component | Name |
|---|---|
| Domain | `swiftdrop-domain` |
| AI Prompt | `SwiftDrop-Prompt` |
| AI Agent | `SwiftDrop-Agent` |
| Security profile | `SwiftDrop-AI-Profile` |
| Bot | `SwiftDrop-Bot` |
| Inbound flow | `SwiftDrop-Inbound` |
| Data Table | `shipments` |
| Tool 1 (flow module) | `GetShipment` |
| Tool 2 (flow module) | `RescheduleDelivery` |
| View | `SwiftDrop-Escalation-View` |
| Agent-screen flow | `SwiftDrop-Agent-View-Flow` |

---

## Part 1: An agent that answers questions

1. **Domain:** create `swiftdrop-domain` under Domains. Don't add integrations.
2. **AI Prompt:** create `SwiftDrop-Prompt`, type **Orchestration**, and choose a Bedrock model. Paste in `SwiftDrop_AI_Prompt.yaml`, save and publish.
3. **AI Agent:** create `SwiftDrop-Agent` by copying **Self-service orchestration voice**.
   - Keep the **Complete** and **Escalate** tools and remove the retrieve tool.
   - Attach `SwiftDrop-Prompt` at its latest version.
4. **Security profile:** create `SwiftDrop-AI-Profile` with AI agent and prompt permissions. Use it for the agent, then publish the agent.
5. **Bot:** in Flows → Conversational AI, create `SwiftDrop-Bot`.
   - Language: English (US).
   - Turn on **Amazon Connect AI Agents intent** and select your domain.
   - Build it.
6. **Contact flow `SwiftDrop-Inbound`:**
   1. Set logging behavior: on.
   2. Set voice.
   3. **Set recording and analytics behavior**: voice channel, defaults. This block is required.
   4. Get customer input:
      - Bot: `SwiftDrop-Bot`, alias TestBotAlias.
      - Message: "Hello, welcome to SwiftDrop Logistics."
      - AI agent **enabled**, set to `SwiftDrop-Agent`, version **Latest**.
   5. Check contact attributes: Lex → Session attributes → `Tool`.
      - If it equals `Complete`, go to **Disconnect**.
      - If it equals `Escalate`, go to Set working queue (BasicQueue), then Transfer to queue.
      - Anything else goes to Disconnect.
7. Publish the flow, claim a voice phone number, and link it to `SwiftDrop-Inbound`.

**Test:** ask "What are your delivery hours?", then "Can I change my address?", then "I want to talk to a person." The last one should put you in the queue.

---

## Part 2: An agent that takes action

### Data Table `shipments`

| Attribute | Type | Notes |
|---|---|---|
| `tracking_id` | Text | Primary key |
| `recipient` | Text | |
| `route` | Text | |
| `delivery_date` | Text | |
| `status` | Text | |

Add the rows from `shipments_sample_data.csv`.

### Flow module `GetShipment`

- **Settings:**
  - Input: `trackingId`.
  - Outputs: `recipient`, `route`, `deliveryDate`, `status`.
  - Branches: `Found`, `NotFound`.
- **Details tab:** add a description. Without one, the module cannot be used as a tool.
- **Designer:**
  - Add a Data Table block that reads from `shipments`.
  - Add a query named `getShipment` with the value `$.Modules.Input.trackingId`.
  - If it succeeds, return `Found` and map the query results to the outputs.
  - If it fails, return `NotFound`.
- Save, create a version, and publish.

### Flow module `RescheduleDelivery`

- **Settings:**
  - Inputs: `trackingId`, `newDate`.
  - Outputs: `result`, `newDate`.
  - Branches: `Changed`, `Error`.
  - Add a description.
- **Designer:**
  - Add a Data Table block that writes, with the key `$.Modules.Input.trackingId`.
  - Write `delivery_date` = `$.Modules.Input.newDate`.
  - Write `status` = `Rescheduled` (a fixed value).
  - If it succeeds, return `Changed`. If it fails, return `Error`.
- Save, create a version, and publish.

### Add the tools to the agent

**`GetShipment` instruction:**
```
Use this tool when the customer asks about an existing shipment or its status.
If you don't have their tracking ID, ask for it first.
```

**`RescheduleDelivery` instruction** (turn **User confirmation** ON):
```
Use this tool when the customer wants to change their delivery date.
First look up the shipment with GetShipment. Ask for the new date and repeat it
back as a full date (day, month, year). The new date must be later than today.
Tell the customer a 99 rupee rescheduling fee applies and get a clear "yes"
before calling the tool.
```

Then:
1. Give `SwiftDrop-AI-Profile` access to both tools.
2. Make sure the agent points at the **latest prompt version**.
3. Save and **publish the agent**.

**Test:** say "Where's my parcel?" and give the tracking ID SD12345. Then say "Move my delivery to the 24th." Confirm the fee, then check that the Data Table row has been updated.

---

## Part 3: Warm handoff to a human

1. **Custom Escalate tool:** delete the default Escalate and add a new **Escalate** tool.
   - Type: Return to control.
   - Input schema: `escalate_input_schema.json`.
   - Instruction:
     ```
     Escalate to a human agent when: the customer needs specialized help (damaged
     parcel, lost parcel, address change after dispatch), tools fail repeatedly,
     the customer is frustrated, or the customer asks for a human.
     ```
   - Save and publish the agent.
2. **Inbound flow:** before Set working queue, add **Set contact attributes** with these 4 user-defined attributes. Each value comes from Lex → Session attributes, using the same key:
   - `escalationReason`
   - `escalationSummary`
   - `customerIntent`
   - `sentiment`
3. **View `SwiftDrop-Escalation-View`:** a card that displays the 4 fields. You can generate it with the Connect assistant, then check the sample data by hand. Publish it.
4. **Flow `SwiftDrop-Agent-View-Flow`:**
   1. **Show view** with the view above, timeout 66 min, data set to `$.Attributes.escalationReason` and the other 3 fields.
   2. **Resume flow**.
   
   Publish it.
5. **Inbound flow:** before the queue transfer, add **Set event flow**. Set the event to "Default flow for agent UI" and the flow to `SwiftDrop-Agent-View-Flow`. Publish.

**Test:** log in to the Agent Workspace, call in, and say "My parcel arrived damaged." When the call transfers, the summary card should appear.

---

## Checklist: common mistakes

- Every tool has a **description**, an **instruction**, and **security profile** access.
- After editing the prompt, **point the agent at the new prompt version**.
- **Publish** the prompt, the agent, both flow modules and both flows after every change.
- Get customer input uses the agent's **Latest** version.
- The `Escalate` value in the flow matches the tool name exactly.

> Note: expression syntax (`$.Modules.Input...`) and menu names may look slightly different in your Amazon Connect console as AWS updates the interface.
