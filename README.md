# Salon WhatsApp Assistant (n8n)

An AI assistant for salons. Customers message on WhatsApp, the agent answers from the salon's knowledge base, and when it doesn't know, it asks the owner on Telegram. The owner replies once and the customer gets the answer.

## Learning from the owner

The assistant saves every answer the owner gives, so it never has to ask the same question twice. When the owner replies, workflow 03:

1. Sends the answer to the customer on WhatsApp
2. Marks the question as answered in Supabase
3. Saves the question and answer to the knowledge table (embedded with Gemini, source = owner_answer)

The next time a customer asks the same thing, search_knowledge finds it and the assistant answers directly, without pinging the owner.

## Flow

    Customer (WhatsApp) -> n8n webhook -> AI agent -> search_knowledge / ask_owner
    Owner (Telegram) reply -> owner router -> answer sent to customer
                                           -> question marked answered
                                           -> answer saved to the knowledge base

## Stack

n8n, Google Gemini (chat and embeddings), Supabase (Postgres + pgvector), Evolution API (demo) / WhatsApp Business Cloud API (production), Telegram Bot API

## Workflows (salon-workflows/)

- 01 seed knowledge base
- 02a search_knowledge
- 02b ask_owner
- 02 customer agent (Telegram)
- 02 customer agent (WhatsApp)
- 03 owner router

## Setup

1. Create the Supabase tables: knowledge (content, embedding, category, source, active, media_id, created_at) and pending_questions (customer_id, channel, question, status, answer)
2. Import the workflows into n8n and add your own credentials (Gemini, Supabase, Telegram, WhatsApp)
3. Replace the placeholders: OWNER_TELEGRAM_CHAT_ID, YOUR-PROJECT, YOUR-NGROK-DOMAIN
4. Publish the tool workflows first (02a, 02b), then the main ones
5. Make sure search_knowledge does not filter out rows with source = owner_answer

Credentials are not included. The WhatsApp demo uses an unofficial linked number; use the official WhatsApp Business Cloud API for real businesses.
