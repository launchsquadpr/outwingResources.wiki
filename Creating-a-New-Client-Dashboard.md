*[Home](https://github.com/launchsquadpr/betaResources/wiki/) > [Creating a New Client Dashboard](https://github.com/launchsquadpr/betaResources/wiki/Creating-a-New-Client-Dashboard)*

Below is a step-by-step walkthrough on how to upload all needed information to [this Google Form](https://docs.google.com/a/launchsquad.com/forms/d/e/1FAIpQLSfkgyyEn2-9M-DwwtteIZy38t08ssByIcJvcrgmKCCENdciIQ/viewform) and create a new client dashboard. 

If you have any questions during the process please reach out to [Aaron Goldberg](mailto:agoldberg@launchsquad.com) or [Adam Severance](mailto:aseverance@launchsquad.com).

### Steps
1. [Get API Keys](#get-api-keys)
2. [Decide on Publication Tiers](#decide-on-publication-tiers)
3. [Decide on Custom Metrics](#decide-on-custom-metrics)
4. [Prepare Your Existing Coverage Tracker](#prepare-your-existing-coverage-tracker-for-import)
5. [Submit](#submit)
6. [Next Steps](#next-steps)

---

# Get API Keys
### SharedCount
- Go to [SharedCount](http://www.sharedcount.com)
- Create an account using **your team's alias as the email** (e.g. corvil@launchsquad). Use whatever password you want
- Go to your Account Info page and grab the API Key
![](https://s3-us-west-2.amazonaws.com/notion-static/orOWhbGOTlisIseiaI9P_Untitled)

### Twitter
- We have these covered! Just fill in any answer to those fields. - Adam & Aaron

# Decide on Publication Tiers
- The LSIP stores data around how you classify different media publications in "tiers". It then uses that data to automate the process going forward (e.x. once you define WIRED as a "Primary Tier", the system will automatically tag WIRED as "Primary" going forward). 
— So to start off, provide us with a few publications for each "tier". 
- You will need **the domains** of your publications. That means **do not** include the `www.` or `http://` bits at the beginning of the URL and don't include the publication name
- Below is an example of what it should look like

| Primary Tier | Secondary Tier | Tertiary Tier |
| --- | --- | --- |
| nytimes.com | venturebeat.com | alleywatch.com |
| bloomberg.com | entrepreneur.com | pymnts.com |
| hbr.org | qz.com | siliconangle.com |
| recode.net | | vator.tv |
| | | slashgear.com |

# Decide on Custom Metrics
Here's what we track by default in the LS/IP:
- Publication Tier
- Mention Length
- Tone
- Link Back
- Name in Title?

But we also recommend adding your own custom metrics to track things more specific to your team. When adding a custom metric you should include:
- **Name:** Ex: Publication Type
- **Answers:** Ex: Tech, Business, Local, Trade
- **Include For Competitors:** Ex: No (this is asking if you'd like to track this custom metric for all competitor coverage too)

You can add however many custom metrics you would like. Below are some of the most popular and it's recommended you add at least one or two:
- Driven vs. Organic
- Publication Type
- Spokesperson Quoted
- Subject of Article
- Customer
- Launch Name

# Prepare Your Existing Coverage Tracker For Import
If you have past coverage collected, you can retroactively upload those articles to the LSIP en bulk. To do this, follow

1. Make sure your coverage sheet is in CSV format, and make a copy.
2. Name it **`Your Client Name` LSIP Coverage Import**
3. Create a a new column called `formSelect`. You must have an answer listed in this column for *every* row containing an article. Your options are:
    - `article`
    - `byline`
    - `print`
    - `broadcast`
    - `podcast`
    - `syndication`
    - `pressRelease`
    - `briefing`

9. Once you've filled in a `formSelect` answer for every row you're all done

# Submit
Once all the above steps are complete go to the [LSIP Onboarding Form](https://docs.google.com/a/launchsquad.com/forms/d/e/1FAIpQLSfkgyyEn2-9M-DwwtteIZy38t08ssByIcJvcrgmKCCENdciIQ/viewform) and submit the information.

# Next Steps
Adam and Aaron now have everything needed to add your team to the LS/IP and it typically takes 1-2 days turnaround to get them setup and ready to go.

In the meantime you can begin working on next steps to further improve your team's LS/IP use:
- [Getting Google Analytics Access From the Client](https://github.com/launchsquadpr/lsippublic/wiki/%5BClient%5D-Getting-Google-Analytics-Access-From-the-Client)
- [Setting Up Competitor Tracking](https://github.com/launchsquadpr/lsippublic/wiki/%5BTeam%5D-How-To-Add-Competitor-Tracking-For-Your-Team)
