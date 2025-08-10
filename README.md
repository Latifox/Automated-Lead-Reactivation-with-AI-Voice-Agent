# AI Voice Agent for Leads Reactivation

This project leverages an **AI voice agent** to automate the reactivation of **inactive leads**, transforming them into valuable prospects. By making personalized follow-up calls, the system re-engages leads, qualifies them, and gathers crucial intent data for your sales team. This approach is ideal for businesses with extensive lead databases and low conversion rates, aiming to boost revenue and optimize sales pipelines.

![Automated Lead Reactivation with AI Voice Agent](https://github.com/user-attachments/assets/d86511f9-dc6c-4d08-a145-7f534ef5fb3b)

## The Challenge: Cold Leads & Missed Opportunities

Many businesses face the challenge of **warm leads** going cold—individuals who showed initial interest but didn't convert. Traditional methods like email campaigns often fall short, and manual outreach is time-consuming and costly. This results in **lost revenue** and untapped potential.

## The Solution: Automated AI Voice Outreach

Our **AI voice agent** provides a powerful solution by automatically calling inactive leads to re-engage them. Beyond just making calls, this **AI system** offers insights into why leads went cold, helping you refine your sales process. By automating personalized calls, the system reactivates leads, qualifies them, updates your CRM, and provides actionable data. This enables you to:

*   **Reactivate Cold Leads:** Convert dormant leads into active opportunities.
*   **Increase Sales:** Drive higher conversion rates.
*   **Save Time & Resources:** Automate outreach, freeing up your sales team.
*   **Improve Lead Qualification:** AI-driven analysis identifies high-potential leads.
*   **Uncover Sales Bottlenecks:** Analyze conversations to pinpoint reasons for disinterest, optimizing your sales strategy.
*   **Generate New Revenue:** Maximize returns from your existing lead database.

This project empowers you to turn inactive leads into a significant source of new revenue while gaining valuable insights to enhance your overall sales process.

## How It Works

1.  **CRM Integration:** Import leads from your CRM (Airtable, HubSpot, Google Sheets, etc.) with key details for personalized interactions.

2.  **Automated Call Trigger:** A custom **AI voice agent** on the **VAPI platform** initiates calls using a personalized script to engage and qualify leads. The agent can also schedule follow-up appointments via **Google Calendar**.

3.  **VAPI Communication & Webhooks:** VAPI sends real-time data (call states, transcripts, recordings, summaries) via webhooks. Key events include:
    *   **Tool Calls:** For integrated actions like booking appointments.
    *   **End-Call Report:** Detailed reports with transcripts, cost, duration, and messages for post-call analysis and CRM updates.

4.  **Lead Qualification & CRM Update:** Post-call, an **AI agent** (GPT-4o or similar) analyzes transcripts to determine lead interest and generate actionable notes. Your CRM is then updated with all relevant call details and lead status.

## AI Voice Agent Frameworks

This repository supports popular voice agent frameworks:

*   **VAPI & Retell AI:** No-code platforms simplifying voice agent development with LLM and voice model support, telephony integration (Twilio), custom tools, and interruption handling.
*   **OpenAI’s Real-Time API:** The fastest voice technology available, usable via platforms like VAPI/Retell AI or integrated directly.

This project primarily uses **VAPI**, but the code is designed for adaptability with **Retell AI** or **OpenAI’s Real-Time API**.

## API Integrations

*   **OpenAI:** Utilizes GPT-4o models. [Get API key here](https://platform.openai.com/docs/overview).
*   **Twilio:** For phone call handling. Obtain a Twilio number [here](https://www.twilio.com/).
*   **Airtable CRM:** Connects to your Airtable contacts database. [Sign up](https://www.airtable.com/) and create a contacts database.
*   **HubSpot CRM:** Integrates with HubSpot for lead management. [Sign up](https://www.hubspot.com/), create a private app, and obtain an API key.
*   **Google APIs:** For Google Calendar and Google Sheets integration (when selected as CRM sources).
*   **Google Search Automation:** Uses **Serper API** for web searches. [Get your API key here](https://serper.dev).

## Tech Stack

*   **[LiteLLM](https://www.litellm.ai/):** Unified access to multiple LLMs (GPT-4o, Claude, Gemini, etc.).
*   **[Vapi](https://dashboard.vapi.ai/):** Primary voice agent platform.
*   **[Retell AI](https://www.retellai.com/):** Alternative voice agent platform.
*   **[OpenAI](https://platform.openai.com/docs/overview):** AI model provider.

## How to Run

### Prerequisites

*   Python 3.9+
*   Vapi Account & API Key
*   OpenAI API Key (or alternative LLMs)
*   Twilio Phone Number
*   Google API Credentials (for Calendar/Sheets)
*   CRM Integration Keys (Airtable, HubSpot)
*   Serper API Key
*   NGROK installed

### Setup

1.  **Clone the repository:**
    ```sh
    git clone https://github.com/latifox/Automated-Lead-Reactivation-with-AI-Voice-Agent.git
    cd Automated-Lead-Reactivation-with-AI-Voice-Agent
    ```

2.  **Set up virtual environment & install dependencies:**
    ```sh
    python -m venv venv
    venv\Scripts\activate # For Windows
    pip install -r requirements.txt
    ```

3.  **Configure environment variables:**
    Copy `.env.example` to `.env` and fill in your API keys and configurations.
    ```bash
    cp .env.example .env
    ```

4.  **Run the app server:**
    Start the server:
    ```sh
    python app.py
    ```
    Expose publicly with ngrok:
    ```sh
    ngrok http 8000
    ```
    Update `SERVER_URL` in your `.env` with the ngrok public URL.

5.  **Set up the voice agent:**
    *   Create Vapi tools (e.g., Google Calendar booking):
        ```sh
        python scripts/create_or_update_tool.py
        ```
        Copy the tool ID.
    *   Update `scripts/create_or_update_assistant.py` with the tool ID and create the assistant:
        ```sh
        python scripts/create_or_update_assistant.py
        ```
        Copy the assistant ID to `VAPI_ASSISTANT_ID` in `.env`.
    *   Import your Twilio phone number into Vapi:
        ```sh
        python scripts/import_phone_number.py
        ```
        Copy the Vapi phone number ID to `VAPI_PHONE_ID` in `.env`.

### Testing the Automation

To test, simulate a call to your own number:

1.  Ensure the server is running and accessible.
2.  Trigger the `/execute` automation route (via Postman or API docs) with a list of lead IDs (or leave empty for new leads).
3.  You should receive a call from the voice agent.

After the call, check your CRM for updates or view call logs in the VAPI dashboard.

### Customizing the Automation

Refer to the [Customization Guide](/docs/CRMIntegrations.md) for:

*   Integrating Custom CRMs
*   Customizing Lead Statuses
*   Updating CRM Fields
*   Customizing Prompts (`src/prompts.py`)

## Contributing

Contributions are welcome! Please open an issue or submit a pull request.

## Contact

For questions or suggestions, contact `abdoulatif2002@gmail.com`.
