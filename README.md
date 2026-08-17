# AI WordPress Blog Publishing Automation

An end-to-end AI-powered content automation workflow built with n8n, Google Gemini, Google Sheets, Gmail, and WordPress.

This workflow automatically generates an SEO-friendly blog article from a topic and keywords, formats the content for WordPress, stores the generated content in Google Sheets, sends an email notification, and creates a formatted WordPress draft post.

## Workflow Overview

Manual Trigger → Content Input → Google Gemini AI → Content Parsing & Formatting → Google Sheets → Gmail → WordPress

## Features

- Generate SEO-friendly blog posts automatically with Google Gemini AI
- Generate SEO title and meta description
- Create long-form blog content from a topic, category, and keywords
- Format articles as WordPress-ready HTML
- Automatically create H2/H3 headings, paragraphs, and lists
- Store generated content in Google Sheets
- Send the completed article through Gmail
- Automatically create a WordPress blog post
- Save WordPress posts as Draft for human review before publishing
- Fully automated n8n workflow

## Input Data

The workflow accepts:

- Topic
- Category
- SEO Keywords

Example:

- Topic: 5 Simple Ways to Stay Productive While Working From Home
- Category: Productivity
- Keywords: work from home productivity, productivity tips, remote work

## Workflow Steps

1. **Manual Trigger**
   - Starts the automation.

2. **Edit Fields**
   - Defines the blog topic, category, and target SEO keywords.

3. **Google Gemini AI**
   - Generates the SEO title, meta description, and long-form article.

4. **Content Parsing & Formatting**
   - Separates the AI response into title, meta description, and article fields.
   - Prepares WordPress-ready HTML content.

5. **Google Sheets**
   - Stores the generated title, meta description, and article automatically.

6. **Gmail**
   - Sends the generated article by email as an automated notification.

7. **WordPress**
   - Creates a formatted WordPress blog post automatically.
   - Saves the post as a Draft for review before publishing.

## Tools & Technologies

- n8n
- Google Gemini API
- WordPress REST API
- Google Sheets
- Gmail
- HTML
- API Authentication
- Workflow Automation

## Use Cases

This automation can be used by:

- SEO agencies
- Content marketing teams
- Bloggers
- Affiliate websites
- Marketing agencies
- Small businesses
- WordPress website owners

## Workflow Screenshot

![AI WordPress Blog Publishing Automation](Main%20n8n%20Workflow.jpg)

## Project Result

The workflow was successfully tested end-to-end.

It generated an SEO blog article, formatted the content into WordPress-ready HTML, stored the content in Google Sheets, delivered it through Gmail, and automatically created a formatted WordPress Draft post.

## Security

API keys, application passwords, Gmail credentials, and WordPress credentials are not included in this repository.

Users should configure their own credentials inside n8n before running the workflow.
