CLOUD SERVICE COMPOSITION USING RED FOX ALGORITHM
VS CODE / WINDOWS SETUP

IMPORTANT
This is an educational, Red-Fox-inspired optimization demo based on the concepts and
sample code in the supplied project report. The report's research abstract discusses
ORFO-TSS (Oppositional Red Fox Optimization-based Task Scheduling) and CloudSim.
This web implementation is a simplified runnable demonstration; it is NOT a verified
reproduction of the paper's exact equations and does not connect to real cloud services.

REQUIREMENTS
- Python 3.10 to 3.13 (standard 64-bit build recommended)
- VS Code

OPEN THE PROJECT
1. Extract the ZIP.
2. In VS Code choose File > Open Folder and select cloud_redfox_vscode.
3. Open Terminal > New Terminal. Ensure terminal is in the folder containing manage.py.

WINDOWS POWERSHELL COMMANDS
py -m venv .venv
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver

Open http://127.0.0.1:8000/

USE THE WEBSITE
1. Click Create account and register.
2. Login if you have an account.
3. On the dashboard, download sample CSV or use the included file:
   cloudapp/static/cloudapp/sample_services.csv
4. Upload the CSV.
5. Choose population size and iterations.
6. Click Run Red Fox Algorithm.
7. Review selected services and metrics.

CSV COLUMNS (exact names)
service_id, requirement, cost, performance, reliability, response_time, throughput

Each requirement should have at least one candidate service. Numeric fields must contain numbers.
The demo uses a weighted fitness score: lower cost and response time are preferred,
while higher throughput and reliability are rewarded. The weights are educational choices.

LOGIN
Django's built-in authentication is used. Passwords are hashed by Django.
This demo uses SQLite locally. Do not deploy with DEBUG=True or the sample SECRET_KEY.

TROUBLESHOOTING
- If 'python' is not recognized, try py --version.
- If activation is blocked, run:
  Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
  then activate again.
- If port 8000 is busy, run:
  python manage.py runserver 8001
  then open http://127.0.0.1:8001/
- Always run commands in the directory containing manage.py.
