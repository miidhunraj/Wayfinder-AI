# Wayfinder AI — Travel Disruption Recovery

**Hackathon Project | PS 4.1: AI Agent for Travel Disruption Recovery**

Wayfinder AI is a hackathon-developed travel disruption recovery prototype designed to help travellers respond to unexpected changes in their journeys.

The application simulates travel disruptions, identifies affected reservations, evaluates alternative travel options against traveller preferences and constraints, and generates a recovery itinerary with recommended actions.

Instead of simply notifying travellers about a disruption, Wayfinder focuses on helping them understand their available alternatives and choose a suitable recovery plan.

## Project Overview

Travel disruptions such as flight cancellations, delays, overbooking, weather conditions, and operational issues can make it difficult for travellers to manage their journeys.

Wayfinder AI addresses this problem through a constraint-based recovery decision engine that evaluates available alternatives and produces an explainable recovery proposal.

**Hackathon Problem Statement:** PS 4.1 — AI Agent for Travel Disruption Recovery

**Project Type:** Hackathon Prototype

**Application:** Web-Based Travel Recovery Assistant

## Key Features

### 1. Travel Booking Dashboard
- Dashboard for flight, train, and hotel reservations.
- View upcoming journeys and sample bookings.
- Centralized overview of travel information.

### 2. Travel Disruption Simulator
Simulate different travel disruption scenarios:

- Flight delays.
- Flight cancellations.
- Overbooking.
- Weather-related disruptions.
- Operational issues.

Users can create simulated disruption events and identify affected reservations.

### 3. Automatic Booking Matching
The application identifies relevant reservations using:
- Travel type.
- Route or destination city.
- Travel date.

Affected bookings are marked as disrupted.

### 4. Constraint-Based Alternative Ranking

Wayfinder evaluates alternative travel options based on traveller requirements and constraints.

The decision engine considers:

- Additional travel budget.
- Acceptable arrival delay.
- Alternative inventory availability.
- Overnight travel preferences.
- Route and travel date compatibility.

Eligible alternatives are ranked to identify suitable recovery options.

### 5. Recovery Plan Generation

For each disruption, the application generates a recovery proposal containing:

- Recommended alternative.
- Up to two additional alternatives.
- Explanation of the recommendation.
- Additional estimated cost.
- Next recommended action.

This helps travellers understand not only which option was selected, but also why it was selected.

### 6. Interactive Recovery Management
- Accept a proposed recovery plan in demo mode.
- Copy the generated travel itinerary.
- View updated demo state.
- Reset the application to its original sample journey.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.10+ | Application backend |
| Flask | Web framework and API |
| HTML5 | Frontend structure |
| CSS3 | Interface styling |
| Vanilla JavaScript | Frontend interactions |
| JSON | Local data persistence |

## System Architecture

The application uses a lightweight Flask backend with a browser-based frontend.

```text
Wayfinder AI
│
├── app.py
│
├── requirements.txt
│
├── data/
│   └── demo_data.json
│
├── static/
│   ├── app.js
│   └── style.css
│
├── templates/
│   └── index.html
│
└── README.md
```

### Architecture Components

- **Flask Backend:** Handles application routes, disruption creation, booking matching, and recovery-plan generation.
- **Frontend:** Provides the dashboard, disruption simulator, and recovery proposal interface.
- **Decision Engine:** Filters and ranks alternatives using traveller constraints.
- **JSON Storage:** Maintains persistent demo data without requiring a separate database installation.

## How It Works

```text
Traveller's Bookings
        |
        v
Simulate Travel Disruption
        |
        v
Detect Affected Reservations
        |
        v
Match Relevant Bookings
        |
        v
Evaluate Alternative Options
        |
        v
Apply Traveller Constraints
        |
        v
Rank Eligible Alternatives
        |
        v
Generate Recovery Proposal
        |
        v
Review and Accept (Demo Mode)
        |
        v
Update Local Demo State
```

## Local Installation & Setup

### Requirements
- Python 3.10 or later.
- pip.
- A web browser.

### Windows — PowerShell

```powershell
cd travel_recovery_agent

py -m venv .venv
.\.venv\Scripts\Activate.ps1

pip install -r requirements.txt

python app.py
```

If PowerShell blocks virtual environment activation, use Command Prompt:

```bat
cd travel_recovery_agent

py -m venv .venv
.venv\Scripts\activate.bat

pip install -r requirements.txt

python app.py
```

### macOS / Linux

```bash
cd travel_recovery_agent

python3 -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt

python app.py
```

### Access the Application

Open the following address in your browser:

```text
http://127.0.0.1:5000
```

The application initializes its sample data automatically on the first run.

## Demo Workflow

The following scenario demonstrates the application's main functionality.

1. Open the dashboard and review the upcoming journey and sample bookings.
2. Open the Disruption Simulator.
3. Select `Flight` as the disruption type.
4. Choose Bengaluru → Chennai or Bengaluru → Mumbai.
5. Select the displayed travel date and a disruption reason.
6. Click **Detect affected bookings**.
7. Select **Build recovery plan** for the newly created disruption.
8. Review the recommended alternative, additional cost, explanation, and fallback options.
9. Copy the itinerary or select **Accept proposal (demo)**.
10. Use **Reset demo data** to restore the original sample journey.

Additional demo scenarios:

- **Train:** Mumbai → Pune.
- **Hotel:** Pune.

## API Documentation

The Flask application exposes the following API endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/state` | Retrieve current bookings, disruptions, alternatives, and recovery plans |
| POST | `/api/disruptions` | Create a simulated disruption and identify affected bookings |
| POST | `/api/recover/<disruption_id>` | Generate a constraint-based recovery proposal |
| POST | `/api/confirm/<plan_id>` | Accept a recovery plan in demo mode |
| POST | `/api/reset` | Restore the original sample data |

### Example: Create a Flight Disruption

```json
{
  "type": "flight",
  "from": "Bengaluru",
  "to": "Mumbai",
  "date": "YYYY-MM-DD",
  "reason": "Cancelled"
}
```

Replace `YYYY-MM-DD` with the travel date displayed in the dashboard.

## Important Prototype Limitations

Wayfinder AI was developed as a hackathon prototype to demonstrate the travel disruption recovery workflow.

The following limitations are important:

- **Simulated disruptions:** The application does not connect to live airline, railway, hotel, or flight-tracking feeds.
- **Sample alternatives:** Available alternatives are sample records, not live inventory or real-time prices.
- **Deterministic decision engine:** The recovery engine uses an explainable, deterministic ranking approach. It is not connected to an LLM or external AI agent framework.
- **Demo acceptance:** Accepting a proposal only updates local demo state. It does not cancel or rebook tickets, process payments, or contact travel providers.
- **Local persistence:** Data is stored in a JSON file and intended for a single-user demonstration, not concurrent production use.
- **Test data only:** Do not enter real passenger or payment information.

## Future Improvements

Potential extensions for a production-grade implementation include:

- Authenticated traveller accounts.
- Relational database integration.
- Live airline, railway, and hotel provider integrations.
- Real-time disruption monitoring and event ingestion.
- Live inventory and price verification.
- Idempotent booking and rebooking workflows.
- Audit logging and recovery history.
- Human approval before booking changes.
- Integration with external AI models or agent frameworks where appropriate.

## Project Information

| Detail | Description |
|---|---|
| Project Name | Wayfinder AI |
| Domain | Travel Technology |
| Problem Statement | PS 4.1 |
| Theme | AI Agent for Travel Disruption Recovery |
| Project Type | Hackathon Prototype |
| Backend | Python + Flask |
| Frontend | HTML, CSS, JavaScript |
| Data Storage | JSON |
| Developer | Midhun Raj and project team |

---

<p align="center">
  <strong>WAYFINDER AI</strong><br>
  Travel Disruption Recovery<br><br>
  <em>Helping travellers find their way forward when journeys go off track.</em>
  <br><br>
  Developed as a hackathon project.
</p>
