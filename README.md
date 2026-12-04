# Projeto Virtual Secretary

An n8n workflow that helps a photography studio handle inquiries, prepare quotes, and turn a confirmed conversation into a booking. This portfolio edition uses a fictional studio, example prices, and a sample PDF.

## How it works

1. Accept an inquiry in n8n Chat or via Instagram DM. Gemini can transcribe Instagram voice messages.
2. Retrieve conversation context, parse the requested date, and check availability in Google Calendar when configured.
3. Use Gemini structured output to identify the requested services. JavaScript calculates quote totals from the example catalog and checks whether the customer has confirmed the booking.
4. Route a second booking on the same day for manual review. On the booking path, create a calendar event, render a sample reservation PDF with Gotenberg, send it through Evolution API, and record the booking in Google Sheets.

```mermaid
flowchart LR
    Inquiry[Chat or Instagram DM] --> Context[Conversation and date]
    Context --> Gemini[Gemini structured output]
    Gemini --> Quote[JavaScript quote calculation]
    Quote --> Decision{Booking confirmed?}
    Decision -->|No| Reply[Reply to inquiry]
    Decision -->|Yes| Calendar[Check calendar]
    Calendar -->|Second booking| Review[Manual review]
    Calendar -->|First booking| Booking[Create booking]
    Booking --> PDF[Render and send sample PDF]
    Booking --> Sheets[Record booking]
```

## Try the workflow in n8n

1. Download [workflow.json](workflow.json) and import it into a test n8n instance. Leave it inactive and start with the built-in chat.
2. Create a Data Table with two text columns, `sessionId` and `history`. Select it in **Get row(s)**, **Upsert row(s)**, and **Eliminar Conversa Pós-Contrato (LGPD)**.
3. Bind your own Gemini HTTP Header Auth credential, using the `x-goog-api-key` header, in **HTTP Request** and **Transcrever Áudio (Gemini)**. Select a model available to your account if the model in the export differs.
4. Provide `VIRTUAL_SECRETARY_MEMORY_KEY` in your test instance's environment and start a chat with a fictional inquiry, such as “Olá! Quanto custa o Pacote 1 com álbum?”. The example catalog lists the package at R$ 4.100,00.
5. For the other branches, configure a test calendar and sheet. Set the Evolution API and Gotenberg endpoints in **Configurações do Fotógrafo**. The environment variables `VIRTUAL_SECRETARY_EVOLUTION_API_KEY`, `VIRTUAL_SECRETARY_INSTAGRAM_ACCESS_TOKEN`, and `VIRTUAL_SECRETARY_INSTAGRAM_VERIFY_TOKEN` are for the messaging integrations.

The export is intended for a test environment and fictional inputs. Review Instagram webhook request authentication and replace the prototype conversation storage before using real customer data. The sample PDF is a reservation summary.
