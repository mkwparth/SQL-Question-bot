# SQL Question Bot

SQL Question Bot emails two medium-to-hard SQL practice questions per run. It asks Google Gemini to generate the exercises, formats them as an HTML email, and sends them through Gmail. The included GitHub Actions workflow runs twice a day.

Each question includes a real-world use case, a schema table, `CREATE TABLE` and `INSERT` statements to set up the exercise, a hint, and a link to discuss it with ChatGPT. The setup SQL is in the email body so you can try the exercise in your own SQL environment. Both answers are in a dated attachment named `solutions_YYYYMMDD.sql`.

## Run locally

Use Python 3.10 to match the workflow. From the repository root, create a virtual environment.

```sh
python -m venv sql-bot
```

Activate it with `source sql-bot/bin/activate` on macOS or Linux, or `.\sql-bot\Scripts\Activate.ps1` in PowerShell. Then install the dependencies.

```sh
python -m pip install -r requirements.txt
```

Create a `.env` file alongside `main.py` and replace the placeholders below. The repository's `.gitignore` excludes this file.

```dotenv
GEMINI_API_KEY=your-gemini-api-key
SENDER_EMAIL=your-account@gmail.com
EMAIL_PASSWORD=your-google-app-password
RECEIVER_EMAIL=recipient@example.com
```

The Gemini key needs access to the model configured in the script, currently `gemini-3-flash-preview`. The sender signs in to `smtp.gmail.com` over SSL on port 465. For a Gmail account that supports app passwords, enable 2-Step Verification and create an app password for the bot. [Google's app password instructions](https://support.google.com/accounts/answer/185833)

Run the script once to generate a fresh pair of questions and send them to `RECEIVER_EMAIL`.

```sh
python main.py
```

## Schedule with GitHub Actions

1. In your repository, open **Settings → Secrets and variables → Actions**. Create four repository secrets using the same names as the variables in the `.env` example.
2. Open **Actions → Daily SQL Email Bot → Run workflow** to send a practice email on demand.
3. For automatic delivery, leave the workflow enabled. Its cron expression, `30 2,12 * * *`, schedules runs at **02:30 and 12:30 UTC** every day (**08:00 and 18:00 India Standard Time**). Edit the schedule in [daily_sql.yml](.github/workflows/daily_sql.yml) to change those times.

## Check a run

Look for `Email sent successfully with .sql attachment!` in the console or the **Run Python Script** step. The script retries Gemini request and JSON parsing errors with increasing delays over a five-minute retry window. Its top-level error handler prints `An error occurred:` and can exit successfully after a failure, so the step can appear green even when the email was never sent.

To change the difficulty, topics, model, or email layout, edit `get_sql_questions()` or `build_html_email()` in [main.py](main.py). If you change the number of questions, also update the attachment builder at the end of the script, which reads the first two solutions by index.
