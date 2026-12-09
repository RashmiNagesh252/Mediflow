# Mediflow
AI-enabled healthcare coordination platform

MediFlow UAE is a proposed AI-enabled healthcare coordination platform designed to connect patients, hospitals, insurance providers, pharmacies, transport partners and government/healthcare authorities through one integrated digital application.
“Less paperwork. Less uncertainty. More time for care.”

Project objective
To simplify and coordinate the patient journey across healthcare stakeholders in the UAE by reducing manual processes, improving communication and providing better visibility into each patient's healthcare journey.

Main application capabilities
- Patient registration and appointment management.
- Digital patient journey tracking.
- Hospital check-in and workflow coordination.
- Insurance eligibility and authorisation workflows.
- Transport and pharmacy coordination.
- Role-specific dashboards.
- AI-powered assistance for administrative coordination.
- Operational monitoring and reporting.


General process to run MediFlow
1. Open the project
   
   Open Visual Studio Code (VS Code) or Command Prompt and open your MediFlow project folder.
2. Open the terminal
   
   In VS Code, select Terminal → New Terminal.
3. Activate your Python environment (if using one)
   
 4. If you created a virtual environment named .venv, run:
     .venv\Scripts\activate

5. Install dependencies (first time only)
pip install -r requirements.txt

6. Start the backend server
python -m uvicorn app.main:app --reload

7. Open the application
Open Chrome and visit:

http://127.0.0.1:8000



