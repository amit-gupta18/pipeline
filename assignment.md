# Pipeline AI
## Integrations Technical Assessment Instructions

Thank you for taking the time to interview with us at Pipeline AI! As part of the interview process, we would like you to complete an integrations technical assessment.

You can find all files necessary for the assignment in the `/frontend/src` and `/backend` folders. Feel free to make any changes to the provided files, including:

- Adding new files
- Deleting existing files
- Installing new packages
- Modifying any provided code

Please use:

- **JavaScript / React** for the frontend
- **Python / FastAPI** for the backend

The assessment consists of two parts, which are detailed below. You are encouraged to read all parts of the assessment before starting so that you can plan your approach.

You can run the frontend code by navigating to the `/frontend` directory and running:

```
npm i
npm run start
```

You can run the backend code by navigating to the `/backend` directory and running:

```
uvicorn main:app --reload
```

Don't forget to also spin up a Redis instance using:

```
redis-server
```

If you have any questions, please reach out to the Pipeline AI recruiting team.
vivek@techstack.management or chinmay@techstack.management

---

## Part 1: HubSpot OAuth Integration

In the `/backend` directory, you will find a folder called `integrations`.

This folder contains:

- Two completed files:
  - `airtable.py`
  - `notion.py`
- One file that needs to be completed:
  - `hubspot.py`

Use the structure of the completed integrations and any relevant documentation from HubSpot to finish the following functions in `hubspot.py`:

Functions to complete:

- `authorize_hubspot`
- `oauth2callback_hubspot`
- `get_hubspot_credentials`

### Frontend Integration

In `/frontend/src`, you will find a folder called `integrations`.

This folder contains:

- Existing integrations:
  - `airtable.js`
  - `notion.js`
- An empty file:
  - `hubspot.js`

You need to:

- Finish writing `hubspot.js`
- Add the HubSpot integration to the relevant places in other files
- Ensure the integration is accessible in the UI

### Testing Notes

The Airtable and Notion integrations will not work during testing because the client information has been redacted.

To test your new HubSpot integration:

- Create your own HubSpot Client ID
- Create your own HubSpot Client Secret

(Optional) You may also create your own:

- Notion credentials
- Airtable credentials

---

## Part 2: Loading HubSpot Items

After retrieving the credentials from the OAuth flow, complete the function:

`get_items_hubspot`

Location: `/backend/integrations/hubspot.py`

### Function Objective

This function should:

1. Query HubSpot endpoints
2. Use the credentials returned from OAuth
3. Return a list of `IntegrationItem` objects

### Integration Items

Integration items include:

- A list of parameters
- Some parameters may or may not be filled
- Fields depend on the integration type

You are responsible for:

- Deciding which HubSpot fields are important
- Selecting appropriate HubSpot endpoints
- Structuring the data logically

You can reference how Notion and Airtable integrations are implemented.

### Output Display

It is up to you how you want to display the resulting list of Integration Items.

Suggested approach: Print the final list to the console.

---

## Context (from recruiting email)

- **Company:** Pipeline AI (Pipeline) — backed by UC Berkeley's SkyDeck Accelerator; builds automated systems that help SaaS companies streamline workflows and scale operations
- **Role:** Backend Engineering Intern
- **Interview process:**
  1. Technical Take-home Assessment (this document)
  2. Technical Discussion
  3. Founder / Team Interview
- **Deadline:** 11:59 PM IST, this Friday
- **Submit via:** reply to recruiting email or careers@addpipeline.ai
- **Submission must include:**
  - Resume attached to the reply
  - Completed code as a ZIP file
  - A screen recording walking through the final product
  - Brief explanation of implementation approach
- **Evaluation criteria:** successful completion of required functionality, code quality and architecture, problem-solving approach
- **Recruiting contacts:** vivek@techstack.management, chinmay@techstack.management