---
name: glpi-formcreator-extract
description: >
  Extract and analyze FormCreator form submissions from a GLPi instance. Maps questions to human-readable labels,
  retrieves form answers across large datasets, and structures the data for analysis.
  Use this skill whenever the user wants to extract form data from GLPi, analyze FormCreator submissions,
  get form answers, query "Nouvel Arrivant" or any other FormCreator form, or when they mention
  PluginFormcreator, form submissions, form inputs, or want to know what people filled in a GLPi form.
  Also trigger when the user says "formulaire", "soumissions", or "réponses au formulaire".
---

# GLPi FormCreator Data Extraction

FormCreator is a popular GLPi plugin that lets organizations build custom forms (onboarding, IT requests, HR processes, etc.). This skill covers how to extract and structure form submission data from the API.

**Prerequisite**: The `glpi-api` skill covers authentication and basic API usage. Make sure you have a valid session before proceeding.

## Understanding the FormCreator Data Model

FormCreator has a layered structure:

```
PluginFormcreatorForm (the form definition)
  └─ PluginFormcreatorSection (groups of fields)
       └─ PluginFormcreatorQuestion (individual fields)

PluginFormcreatorFormanswer (a submission instance)
  └─ PluginFormcreatorAnswer (individual field values)
```

The key insight: **form answers and form definitions are stored separately**. Each `PluginFormcreatorAnswer` row links a question ID to a value, and groups by `plugin_formcreator_formanswers_id`. To make sense of the data, you need to join answers with their question definitions.

## Step 1: Discover Forms

List all forms or search by name:

```bash
# List all forms
curl -sk -g "$BASE_URL/PluginFormcreatorForm/?range=0-49&expand_dropdowns=true" \
  -H "Session-Token: $SESSION" -H "App-Token: $APP_TOKEN"

# Search by name
curl -sk -g "$BASE_URL/PluginFormcreatorForm/?searchText[name]=keyword&range=0-49" \
  -H "Session-Token: $SESSION" -H "App-Token: $APP_TOKEN"
```

Note the form ID — you'll need it to find sections and questions.

## Step 2: Map the Form Structure

Get sections for a form, then questions for each section:

```bash
# Get sections
curl -sk -g "$BASE_URL/PluginFormcreatorForm/{form_id}/PluginFormcreatorSection?range=0-49" \
  -H "Session-Token: $SESSION" -H "App-Token: $APP_TOKEN"

# Get questions for a section
curl -sk -g "$BASE_URL/PluginFormcreatorSection/{section_id}/PluginFormcreatorQuestion?range=0-99" \
  -H "Session-Token: $SESSION" -H "App-Token: $APP_TOKEN"
```

Each question has:
- `id` — the question ID (used to match answers)
- `name` — the human-readable label
- `fieldtype` — text, select, radios, checkboxes, date, textarea, description, etc.
- `values` — for select/radios/checkboxes, the available options as a JSON array
- `plugin_formcreator_sections_id` — which section it belongs to
- `required` — whether the field is mandatory

**Build a question map** — a dictionary of `{question_id: {"name": ..., "type": ..., "section": ...}}`. You'll need this to decode raw answers into something meaningful.

## Step 3: Extract Form Answers

This is the tricky part. `PluginFormcreatorFormanswer` (the submission-level object) is often not accessible via the API due to permissions. But `PluginFormcreatorAnswer` (individual field values) usually is.

### Check access

```bash
# Try the submission-level endpoint first
curl -sk -g "$BASE_URL/PluginFormcreatorFormanswer/?range=0-1" \
  -H "Session-Token: $SESSION" -H "App-Token: $APP_TOKEN"

# If empty, try the answer-level endpoint
curl -sk -g "$BASE_URL/PluginFormcreatorAnswer/?range=0-1" \
  -H "Session-Token: $SESSION" -H "App-Token: $APP_TOKEN"
```

### The backward-scan technique

When you only have access to `PluginFormcreatorAnswer`, you need to scan through rows and filter by your form's question IDs. The answers table can be huge (millions of rows across all forms), so:

1. **Get the total count** from the `Content-Range` header:
   ```bash
   curl -sk -g -D- -o /dev/null "$BASE_URL/PluginFormcreatorAnswer/?range=0-0" \
     -H "Session-Token: $SESSION" -H "App-Token: $APP_TOKEN" | grep -i content-range
   # Content-Range: 0-0/1886337
   ```

2. **Scan backward in chunks** from the end (most recent answers have highest IDs):
   ```bash
   curl -sk -g "$BASE_URL/PluginFormcreatorAnswer/?range={start}-{end}" \
     -H "Session-Token: $SESSION" -H "App-Token: $APP_TOKEN"
   ```

3. **Filter** by your form's question IDs and **group** by `plugin_formcreator_formanswers_id`.

4. **Stop scanning** when you've reached your date cutoff or collected enough submissions.

### Recommended Python pattern

```python
import json, subprocess

def fetch_answers(base_url, session, app_token, range_str):
    """Fetch a range of PluginFormcreatorAnswer rows."""
    r = subprocess.run([
        'curl', '-sk', '-g', '-X', 'GET',
        '-H', 'Content-Type: application/json',
        '-H', f'Session-Token: {session}',
        '-H', f'App-Token: {app_token}',
        f'{base_url}/PluginFormcreatorAnswer/?range={range_str}'
    ], capture_output=True, text=True)
    return json.loads(r.stdout)

def extract_form_answers(base_url, session, app_token, question_ids, date_field_qid, date_cutoff, total_count):
    """
    Scan backward through PluginFormcreatorAnswer to find submissions
    for a specific form.

    Args:
        question_ids: set of question IDs belonging to the target form
        date_field_qid: question ID of the date field to filter on
        date_cutoff: minimum date string (e.g., '2025-03-12')
        total_count: total number of answer rows (from Content-Range)
    """
    by_formanswer = {}  # {formanswer_id: {question_id: answer_value}}
    batch = 10000
    pos = total_count - batch

    while pos >= 0:
        end = min(pos + batch - 1, total_count)
        data = fetch_answers(base_url, session, app_token, f'{pos}-{end}')

        if isinstance(data, list) and data and isinstance(data[0], dict):
            for a in data:
                if a['plugin_formcreator_questions_id'] in question_ids:
                    faid = a['plugin_formcreator_formanswers_id']
                    by_formanswer.setdefault(faid, {})[
                        a['plugin_formcreator_questions_id']
                    ] = a['answer']

        # Check if we've gone past the date cutoff
        dates = [
            by_formanswer[f].get(date_field_qid, '')
            for f in by_formanswer
            if by_formanswer[f].get(date_field_qid)
        ]
        if dates and min(dates) < date_cutoff:
            break

        pos -= batch

    # Filter to entries within the date range
    return {
        faid: answers
        for faid, answers in by_formanswer.items()
        if answers.get(date_field_qid, '') >= date_cutoff
    }
```

### Performance considerations

- **Batch size**: The API often allows up to 10,000 rows per request, though the `Accept-Range` header tells you the actual limit. Start with 10,000 and reduce if you get errors.
- **Each form submission generates ~N answer rows** (one per question). So if a form has 47 questions, 1000 answer rows ≈ ~21 submissions.
- **Scanning speed**: A form with 50 submissions/month needs roughly 30,000-50,000 rows scanned per month of history. For 12 months, expect to scan 300,000-600,000 rows (30-60 API calls).

## Step 4: Structure the Data

Once you have the raw `{formanswer_id: {question_id: value}}` data, apply your question map to produce human-readable output:

```python
question_map = {
    3: 'Nom',
    1142: 'Prénom',
    1265: 'Type de contrat',
    1406: "Date d'arrivée",
    # ... from Step 2
}

for faid, answers in form_data.items():
    readable = {question_map.get(qid, f'Q{qid}'): val for qid, val in answers.items()}
    # Now you have {"Nom": "DUPONT", "Prénom": "Jean", ...}
```

## Field Type Handling

| Field type | Raw value | How to interpret |
|---|---|---|
| `text`, `textarea` | Plain string | Use as-is (may contain HTML tags like `<p>`) |
| `select` | Selected option string | Use as-is |
| `radios` | Selected option string | Use as-is |
| `checkboxes` | JSON array string | Parse with `json.loads()`, e.g. `["CRM","BI"]` |
| `date` | ISO date string | `"2025-03-12"` |
| `description` | Always empty | Skip — these are display-only fields |
| `integer` | Number as string | Convert with `int()`, `"0"` often means "not set" |

## Common Patterns

### "Profil identique à" (clone profile)
Many forms have a free-text field where the requester names an existing person whose permissions/apps should be cloned for the new hire. Track these to identify "template users" per service — the people whose profiles are used as the standard.

### Checkbox applications
Fields like "Choix des applications" contain a JSON array. Parse it and count occurrences across submissions to see which apps are most requested per department/service.

### Conditional fields
FormCreator supports conditional visibility (`show_rule`). Some questions only appear based on answers to other questions (e.g., "Date de sortie" only shows for CDD/Stagiaire contracts). When scanning answers, missing question IDs for a submission just mean the field wasn't displayed — not that data is lost.
