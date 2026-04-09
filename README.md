# Joblander Chat Assistant - Workflow

![alt text](workflow.png)

A WhatsApp-based AI chatbot that helps users manage their job applications and track companies they're interested in.

## Features

### 🤖 **AI-Powered Chat**
- Uses Google Gemini AI with conversation memory (per user session)
- Maintains context across multiple messages
- Professional and concise responses
- Follows comprehensive system prompts for job application guidance

### 📱 **WhatsApp Integration**
- Triggers on incoming WhatsApp messages
- Sends AI responses directly to users via WhatsApp
- Error notifications with detailed error codes

### 🔐 **Authentication & Validation**
- JWT token-based API security
- Validates user ID, JWT token, and message content
- Secure backend API communication
- Automatic token retrieval from Google Sheets

### 🛠️ **Tools & Data Access**
- **getApplications**: Retrieves user's job applications (sorted by date)
- **getUserCompanies**: Fetches companies added by the user
- Real-time data queries via authenticated REST APIs
- Timestamp and execution tracking

### 📊 **Reporting & Logging**
- Telegram notifications for execution success/failure
- Detailed error reports with execution IDs
- Response formatting with timestamps
- User activity tracking

### 🗄️ **Data Sources**
- Google Sheets backend for user lookup (phone number based)
- Remote API: `https://gp-backend-2.onrender.com`
  - Applications endpoint
  - User companies endpoint
  - Authentication endpoint

### ⚙️ **Key Capabilities**
- Answers questions about job applications and companies
- Handles multi-turn conversations with memory
- Graceful error handling with user-friendly messages
- Support for multiple query types and filtering
- Timestamps on all operations

## Workflow Architecture

```
WhatsApp Trigger → Get User Data (Sheets) → Validate Input → Authenticate
    ↓
AI Agent (with tools) → Format Response → Send via WhatsApp
                    ↓
             Send Report to Telegram
```

## Response Types

| Scenario | Delivery |
|----------|----------|
| Valid AI response | WhatsApp + Telegram success report |
| AI processing error | WhatsApp + Telegram error report |
| Input validation error | WhatsApp error message |

## Environment Requirements

- Google Sheets OAuth2 API credentials
- WhatsApp Business API credentials
- Telegram Bot API credentials
- Google Gemini API key
- Backend API access (JWT authentication)
