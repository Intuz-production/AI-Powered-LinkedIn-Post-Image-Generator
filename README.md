# Automate LinkedIn post creation with image using Google Gemini & DALL-E

Automatically generate LinkedIn post text with Google Gemini, a matching image with DALL-E, and SEO-optimized hashtags. A complete post draft, ready to review.

**Import this workflow:** [n8n.io template](https://n8n.io/workflows/5840-automate-linkedin-post-creation-with-image-using-google-gemini-and-dall-e/) · [workflow.json](workflow.json)  
**Built by [Intuz](https://www.intuz.com/n8n-workflow-automation-templates/)**, n8n Creator. Need it customized? [Talk to us](https://www.intuz.com/get-started/).

![Automate LinkedIn post creation with image using Google Gemini & DALL-E workflow in the n8n editor](workflow-canvas.png)

This n8n template from [Intuz](https://www.intuz.com/) delivers a complete AI-powered solution for automated LinkedIn posts, including unique content, custom images, and optimized hashtags.

Use cases are many: Generate and schedule tailored LinkedIn content for different use cases. By feeding the AI specific prompts, you can create specific posts depending on the topics and visuals to maintain consistency and an online presence.

## How it works

Maintaining a consistent and engaging presence on LinkedIn can be time-consuming, requiring constant ideation, content creation, and manual posting. This workflow takes that burden off your shoulders, delivering a fully automated solution for generating and publishing high-quality LinkedIn content.

* **Scheduled Content Engine:** Each day (or on your chosen schedule), the workflow kicks into gear, ensuring a fresh stream of content.
* **Smart Topic & Content Generation:** Using the power of Google Gemini, it intelligently crafts unique content topics and then expands them into full, engaging posts, ensuring your message is always fresh and relevant.
* **Dynamic Image Creation:** To make your posts stand out, the workflow leverages an AI image generator (like DALL-E) to produce a custom, eye-catching visual that perfectly complements your generated text.
* **SEO-Optimized Hashtag Generation:** Google Gemini then analyzes your newly created post and automatically generates a set of relevant, trending, and SEO-friendly hashtags, significantly boosting your content's reach and discoverability.
* **Seamless LinkedIn Publishing:** Finally, all these elements—your compelling text, unique image, and powerful hashtags—are merged and automatically published to your LinkedIn profile, establishing you as a thought leader with minimal effort.

### How to Use: Quick Start Guide

This guide will get your AI LinkedIn Content Automation workflow up and running in n8n.

**Import Workflow Template:**

* Download the template's JSON file and import it into your n8n instance via **"File" > "Import from JSON."**

**Configure Credentials:**

* **Google Gemini:** Set up and apply your API key credentials to all **"Google Gemini Chat Model"** nodes.
* **AI Image Generation (e.g., OpenAI):** Create and apply API key credentials for your chosen image generation service to the **"Generate an Image"** node.
* **LinkedIn:** Set up and apply OAuth credentials to the **"Create a post"** node for your LinkedIn account.

**Customize Schedule & AI Prompts:**

* **Schedule Trigger:** Double-click **"Schedule Trigger 1"** to set how often your workflow runs, such as daily or weekly.
* **AI Prompts:** Review and edit the prompts within the **"Content Topic Generator," "Content Creator,"** and **"Hashtag Generator / SEO"** nodes to guide the AI for your desired content style and topics.

**Test & Activate:**

* **Test Run:** Click **"Execute Workflow"** to perform a test run and verify all steps are working as expected.
* **Activate:** Once satisfied, toggle the workflow **"Active"** switch to enable automated posting on your defined schedule.

[Image Example](https://n8niostorageaccount.blob.core.windows.net/n8nio-strapi-blobs-prod/assets/image_example_60c02b019f.PNG)

[LinkedIn Post Example](https://n8niostorageaccount.blob.core.windows.net/n8nio-strapi-blobs-prod/assets/Linked_In_Post_Example_232589f318.PNG)

#### Requirements

To use this workflow template, you will need:

* **n8n Instance:** A running n8n instance (cloud or self-hosted) to import and execute the workflow.
* **Google Gemini Account:** For content topic generation, content creation, and hashtag generation (requires Google Gemini API Key) from Google AI Studios.
* **AI Image Generation Service Account:** For creating images, such as an OpenAI DALL-E API Key or similar service that the **"Generate an Image"** node uses.
* **LinkedIn Account:** For publishing the generated posts (requires LinkedIn OAuth Credentials for n8n connection).

## FAQ

**Is this template free to use?**
Yes. It's an open-source n8n workflow published by Intuz — copy the workflow JSON from this repo and import it into your own n8n instance at no cost.

**Do I need a paid n8n plan to run this?**
No. It runs on n8n's free self-hosted Community Edition or on n8n Cloud. You'll need your own credentials for the services this workflow connects to, not a specific n8n pricing tier.

**Does it publish the post automatically, or just generate the content?**
It generates the post text (Google Gemini) and a matching image (DALL-E) plus hashtags. Check this README's Setup Instructions to confirm whether your configured version also auto-publishes or leaves the post for manual review.

## Related n8n templates from Intuz

- [Automate cold outreach with email personalization using Gemini and Google Sheets](https://github.com/Intuz-production/Personalized-Sales-Outreach-Automation-with-AI)
- [Automate AI Upwork proposal generation with Apify, Google Gemini & Sheets](https://github.com/Intuz-production/Upwork-proposal-generation-automation)
- [Hyper-personalize email outreach with AI, Gmail, and Google Sheets](https://github.com/Intuz-production/Cold-Email-Personalization-Automation)

See all of Intuz's free n8n templates: https://www.intuz.com/n8n-workflow-automation-templates/

## About Intuz

<p align="center">
  <img alt="Intuz: your automation partner, one workflow at a time" src="https://github.com/user-attachments/assets/210f97fc-0fce-404a-b647-7dfe1302cd37" />
</p>

Intuz is a USA-based AI & workflow automation company with 16+ years of experience building custom AI-enabled workflow automations for SMBs and Enterprises, specializing in agentic AI, LLM integrations, and CRM/ERP sync across Healthcare, FinTech, eCommerce, Manufacturing, and Real Estate.

- [Free n8n workflow templates from Intuz](https://www.intuz.com/n8n-workflow-automation-templates/)
- [Intuz on n8n.io](https://n8n.io/creators/intuz/)
- [Workflow automation services](https://www.intuz.com/workflow-automation-services/)
- [AI consulting company](https://www.intuz.com/ai-transformation-services/)
- [Try n8n Cloud](https://n8n.partnerlinks.io/intuz)
- Email: [getstarted@intuz.com](mailto:getstarted@intuz.com)
- LinkedIn: [linkedin.com/company/intuz](https://www.linkedin.com/company/intuz/)

## Need a custom workflow?

[Talk to Intuz about a custom n8n or AI workflow](https://www.intuz.com/get-started/)
