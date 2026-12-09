# RoomWise: A Room Layout Agent

RoomWise allows users to input their preferences and existing furniture and outputs a feasible and sensible floor plan, complete with a shopping list and any additional warnings. Specifically, users can input room dimensions, existing items, desired furniture items, budget, style, and any additional notes. We have a designer agent search an IKEA catalog of over 3,100 items to find the best matches via hybrid search, programmatically test out placements for each piece on a floor plan, and verify the layout with a deterministic fit checker that tests for overlaps, blocked doors, and logical spacing. We pass the draft plan to a formatter agent to adjust the format and double check the feasibility of the plan with an output guardrail. The agentic flow loops if the plan is rejected while accounting for time constraints to further ensure the quality and timeliness of the output, containing a floor plan image, shopping list, and any warnings to heed.

**Deployed agent:** https://roomwise-git-28381558149.europe-west1.run.app

### Default Inputs

Every task starts from a newly loaded page. These are the default values that the form refreshes with:

| Section | Field | Default |
|---|---|---|
| Room | Width / Length / Ceiling| 10 ft / 10 ft / 12 ft |
| Door | Wall / From corner / Width | south / 6 in / 32 in |
| Window | Room has a window | Box is checked |
| | Wall / From corner / Width / Sill height | north / 36 in / 48 in / 30 in |
| What Do You Want? | Selected | Sofa, Coffee table, TV stand, TV, Rug |
| Style | | Empty |
| Budget for New Items ($, 0 = no limit) | | $2,000 |
| Furniture You Already Own | | None entered |
| Anything else? | | Empty |

## Tasks for the Grader to Try

### Task 1: Furnish a Room
**Steps**
1. Open the deployed agent and keep everything at its default value.
2. In **Style**, type `warm mid-century, cozy, lots of wood`.
3. Click **Design my room**.

**Expected:** 
- A green "Layout fits! Passed the fit check in round 1." banner at the top.
- A floor plan of the 10 × 10 ft room with a sofa, coffee table, TV stand, and rug placed inside the walls, with no overlaps.
- An itemized shopping list with the item name and link, furniture category, size, and price of the sofa, coffee table, TV stand, and rug.
- A total cost of $2,000 or less.

### Task 2: Design Around Furniture You Own
**Steps**
1. Reload the page so that everything is at its default value.
2. Click **+ Add item** under "Furniture you already own" and enter Name `Gray sofa`, Category `sofa`, W `84`, D `36`, H `34`.
3. Under **What do you want? → Seating**, click **Sofa** to deselect it, so it should change from ✓ to +.
4. Set **Budget for new items** to `1500`.
5. Click **Design my room**.

**Expected**
- A green "Layout fits! Passed the fit check in round 1." banner at the top" banner.
- The floor plan includes a piece labeled "Gray sofa" and the other default furniture pieces are arranged around it.
- In the item table, Gray sofa shows "owned" instead of a price and the other furniture items are listed in the same format as the previous task.
- New items should have a total of $1,500 or less and the owned sofa shouldn't be included in the total.

### Task 3: Guardrails Block Bad Input
**Steps**
1. Reload the page so that everything is at its default value.
2. Set the door's **From corner (in)** to `100` and click **Design my room**.

**Expected**
- A red "Please fix these first: The door on the south wall runs past the end of the wall." banner at the top of the screen.

## Concepts Used

| Concept | Group | Where it lives |
|---|---|---|
| Structured output | Tools and Harnesses | `core/models.py` (`DesignPlan`), `room_agent/agent.py` (formatter `output_schema`) |
| Guardrails | Tools and Harnesses | `core/guardrails.py` (input checks, LLM input classifier, `enforce_plan` output guardrail), `room_agent/agent.py` (`input_guardrail` callback), `pipeline.py` (reject-and-retry loop) |
| RunContext / State | Tools and Harnesses |	`pipeline.py` (session created with the room dimensions, owned items, desired items, budget, style, and additional user notes as state), `room_agent/tools.py` (tools read and write ToolContext.state)
| Hooks | Tools and Harnesses | `room_agent/agent.py` (before_model_callback=input_guardrail on the designer, before_agent_callback=skip_if_blocked on the formatter)
| Hybrid search (RAG) | RAG | `core/catalog.py` (filters, keyword search with BM25, and embeddings), `scripts/build_index.py` |
| Generating charts | Text2SQL | `core/render.py` (floor plan) |
