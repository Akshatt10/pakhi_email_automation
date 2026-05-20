# Pakhi Email Automation — n8n Workflow

Automated bulk email sender for Pakhi community contacts using n8n + Docker.

## Project Structure

```
Pakhi_email_automation/
├── .env                        # ← YOUR SMTP CREDENTIALS GO HERE
├── .gitignore                  # Prevents .env from being committed
├── docker-compose.yml          # n8n Docker setup (reads .env)
├── workflow.json               # n8n workflow (import this)
├── email_template.html         # HTML email template (reference copy)
├── data/
│   └── contacts.csv            # Your contacts (test data for now)
├── pakhi-community-signups-2.xlsx  # Source Excel file
└── README.md
```

## Quick Start

### 1. Add Your Gmail App Password to `.env`

Open `.env` and replace the placeholder:

```env
SMTP_PASS=your-gmail-app-password-here   ← CHANGE THIS
```

**How to get a Gmail App Password:**
1. Go to https://myaccount.google.com/apppasswords
2. You need 2FA enabled on your Google account
3. Select "Mail" → "Mac" → Generate
4. Copy the 16-character password (e.g., `abcd efgh ijkl mnop`)
5. Paste it into `.env` as `SMTP_PASS` (no spaces)

### 2. Start n8n

```bash
cd /Users/akshattyagi/Developer/Pakhi_email_automation
docker compose up -d
```

Open **http://localhost:5678**
- Login: `admin` / `pakhi2026` (change in `.env`)

### 3. Create SMTP Credential in n8n

Even though `.env` has your SMTP details, you need to create the credential in n8n's UI:

1. Go to **Credentials** (left sidebar, key icon)
2. Click **"Add Credential"**
3. Search for **"SMTP"**
4. Fill in:
   | Field | Value |
   |-------|-------|
   | Host | `smtp.gmail.com` |
   | Port | `465` |
   | SSL/TLS | ✅ Enabled |
   | User | `akshattyagi1010@gmail.com` |
   | Password | Your Gmail App Password |
5. Click **"Save"** — it will test the connection

### 4. Import the Workflow

1. Click **"Add Workflow"** (top right)
2. Click the **⋮ menu** → **"Import from File"**
3. Select `workflow.json` from this directory
4. Click on the **"Send Email"** node
5. In the **Credential** dropdown, select the SMTP credential you just created
6. Save the workflow

### 5. Test It

The test CSV currently has only your own 2 emails.
Click **"Test Workflow"** → check your inbox.

### 6. Go Live

Once the test email looks good:

```bash
# Convert your full Excel to CSV
python3 -c "
import openpyxl, csv
wb = openpyxl.load_workbook('pakhi-community-signups-2.xlsx')
ws = wb.active
with open('data/contacts.csv', 'w', newline='') as f:
    writer = csv.writer(f)
    writer.writerow(['name', 'email'])
    for row in ws.iter_rows(min_row=2, values_only=True):
        name, email = row[1], row[2]
        if name and email:
            writer.writerow([name, email])
print('Done!')
"
```

Then click **"Execute Workflow"** again.

## Rate Limits

| Provider | Daily Limit | Your 200 contacts |
|----------|-------------|--------------------|
| Gmail (free) | 500/day | ✅ Fine |
| Google Workspace | 2,000/day | ✅ Fine |

## Docker Commands

```bash
docker compose up -d       # Start n8n
docker compose down        # Stop n8n
docker compose logs -f     # View logs
docker compose restart     # Restart
```

## Customizing the Email

Edit the **Send Email** node in n8n:
- **Subject**: Change the subject line
- **HTML Body**: Replace the test content with your actual text
- **Image**: Replace `https://placehold.co/...` with your hosted image URL

## Hosting Your Image

Upload your image and get a public URL:
1. **Your website**: `https://pakhi.in/images/banner.jpg`
2. **Imgur**: Upload at imgur.com → copy direct link
3. **Cloudinary**: Free CDN with permanent URLs
4. **Google Drive**: Make public → `https://drive.google.com/uc?export=view&id=FILE_ID`
