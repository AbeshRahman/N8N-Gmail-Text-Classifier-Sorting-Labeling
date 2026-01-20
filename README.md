# N8N Gmail Text Classifier Sorting & Labeling

This repository contains an **n8n workflow** that automates email management by using Artificial Intelligence to categorize incoming Gmail messages. It leverages the **Google Gemini** model to distinguish between priority communications and junk/draft material.

## 🚀 Workflow Visualization

![Workflow Diagram](https://github.com/AbeshRahman/N8N-Gmail-Text-Classifier-Sorting-Labeling/blob/main/Email%20Sorting%20%26%20Labeling%20Through%20Text%20Classifier%20Workflow.png)
*The complete n8n canvas showing the Gmail Trigger, AI Text Classifier, and Labeling nodes.*

---

## 🛠️ How it Works

1.  **Gmail Trigger**: Polls your inbox every minute for new messages.
2.  **AI Text Classifier**: Uses the **Google Gemini Chat Model** to analyze the email body content.
3.  **Classification Logic**:
    * **Priority**: Classified if text contains urgency, deadlines, or critical issues.
    * **Spam**: Classified if messages are unfinished, drafts, or lack clear intent.
4.  **Labeling**: Based on the AI output, the workflow applies specific Label IDs to the message.

---

## 📊 Execution Logs & Data

![Execution Logs](https://github.com/AbeshRahman/N8N-Gmail-Text-Classifier-Sorting-Labeling/blob/main/Logs%2C%20Input%20%26%20Output.png)
*A successful execution showing an internship-related email being correctly classified as Priority.*

### Technical Snapshot
| Field | Value/Description |
| :--- | :--- |
| **Model** | Google Gemini |
| **Trigger Interval** | Every Minute |
| **Priority Label ID** | `Label_3681307908747552039` |
| **Spam Label ID** | `Label_1` |

---

## 📥 Setup Instructions

1.  **Import Workflow**: Download the `Gmail Text Classifier.json` file from this repository.
2.  **n8n Import**: Open your n8n instance and paste the JSON directly into the canvas.
3.  **Configure Credentials**:
    * Connect your **Gmail OAuth2** credentials to the Trigger and Action nodes.
    * Add your **Google Gemini API Key** to the Chat Model node.
4.  **Update Labels**: Change the Label IDs in the final Gmail nodes to match the labels in your own account.
