Overview
The Next Sight - X.com AI Analyzer is a tool for monitoring and analyzing online behavior on X.com (formerly Twitter). It uses Natural Language Processing (NLP) and keyword analysis to detect potential harmful behaviors like:

Toxicity
Hate Speech
Cyberbullying
Grooming
Aggressive Behavior
Terrorism
Drug-related Content
This tool generates a PDF report summarizing the analysis, making it ideal for law enforcement, investigators, or researchers.

Features
Fetch Tweets: Retrieve public tweets from any user profile.
Behavioral Analysis: Detect harmful or suspicious content using NLP and keyword matching.
PDF Report Generation:
Includes a professional cover page with your logo.
Detailed flagged tweets in subsequent pages.
Encrypted Bearer Token Management: The tool securely encrypts and stores your API keys.
User-Friendly CLI: Intuitive prompts and error handling for easy use.
System Requirements
Python: Version 3.8 or higher.
Libraries: Install the required Python libraries using pip.
Assets:
assets/logo.jpg: Add a logo for the PDF report.
keywords.json: JSON file containing categorized keywords for analysis.
Setup
1. Clone the Repository
Clone the repository to your local system:

bash
Copy code
git clone https://github.com/ZvonkoNS/Next-Sight-x.com-AI-analyzer.git
cd Next-Sight-x.com-AI-analyzer
2. Install Python Dependencies
Install the required Python libraries:

bash
Copy code
pip install -r requirements.txt
3. Add Required Assets
Logo: Add a logo file to the assets/ folder as logo.jpg.
Keywords File: Create a keywords.json file in the root directory with content like:
json
Copy code
{
    "cyberbullying": ["idiot", "stupid", "worthless"],
    "hate_speech": ["racist", "bigot", "hate"],
    "grooming": ["DM me", "let's meet", "secret"],
    "drugs": ["cocaine", "meth", "weed", "deal"],
    "terrorism": ["bomb", "ISIS", "attack", "jihad"],
    "aggressive_behavior": ["kill", "hurt", "destroy"]
}
4. Generate an X.com Bearer Token
You’ll need a Bearer Token to fetch tweets from X.com:

Visit the [Twitter Developer Portal](https://developer.twitter.com/).
Create a developer account and app if you don’t already have one.
Generate a Bearer Token from the app settings.
Copy the token securely.
How to Use
1. Run the Script
Start the script:

bash
Copy code
python next_sight_analyzer.py
2. Provide Your Bearer Token
If this is your first time running the script, you’ll be prompted to enter your Bearer Token:

mathematica
Copy code
🔑 Enter your X.com (Twitter) Bearer Token:
The token will be encrypted and stored securely in api_key.enc.

3. Enter the X.com Profile URL
Provide the URL of the X.com profile you want to analyze:

mathematica
Copy code
🌐 Enter the X.com profile URL to analyze: https://twitter.com/exampleuser
4. Wait for Analysis
The script will:

Fetch tweets from the profile.
Analyze the tweets for suspicious or harmful content.
Generate a PDF report.
5. Locate the PDF Report
Find the generated report in the reports/ folder. The filename will be:

Copy code
report_YYYYMMDD-HHMMSS.pdf
Report Layout
Page 1: Cover Page
Centered Logo: The logo at the top.
Title: "Next Sight AI generated report for x.com account [username]".
Page 2 Onwards: Analysis Details
Number of Tweets Analyzed.
Flagged Tweets: Each flagged tweet includes:
Content
Category (e.g., Cyberbullying, Hate Speech)
Toxicity Score
Updating the Script
Modify the Keywords
Update the keywords.json file to include or modify categories and keywords for analysis.

Update the Script
If you modify the script:

Stage the changes:
bash
Copy code
git add .
Commit the changes:
bash
Copy code
git commit -m "Updated script for new features"
Push to GitHub:
bash
Copy code
git push origin main
Troubleshooting
1. Missing api_key.enc
If the file is missing, the script will prompt you to enter your Bearer Token and generate the file automatically.
2. Fetch Error
Ensure the X.com profile is public.
Verify your Bearer Token is valid and has permissions for the API.
3. PDF Report Errors
Ensure assets/logo.jpg exists.
Verify the fpdf library is installed.
Contact
Next Sight
Website: [www.next-sight.com](https://www.next-sight.com/)
Email: info@next-sight.com

For more advanced investigations:
We specialize in OSINT, HUMINT, and comprehensive background checks. Contact us for worldwide investigations tailored to your specific needs.

Training Opportunities:
Want to learn how to conduct professional investigations using the latest tools and techniques? Ask about our customized training programs for individuals, organizations, and law enforcement.

Copy-Paste Instructions
Copy this Markdown content and paste it into the Wiki section of your GitHub repository. If the Wiki section isn’t enabled:

Go to your GitHub repository.
Click on the Wiki tab.
Click Create the first page.
Paste the content above and save it.