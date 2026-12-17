# RAG College Assistant

A college information chatbot built with **n8n, Google Drive, and Google Gemini**.

The workflow uses college PDF documents as its knowledge source. A student can ask a question in the chat, and the AI Agent is instructed to retrieve relevant information from the indexed documents before responding.

## Workflow overview

### Indexing documents
- Search a selected Google Drive folder for PDF files.
- Download the matching files.
- Extract their text using the PDF Data Loader.
- Split the text into chunks using a Token Splitter with 150-token overlap.
- Generate embeddings with Google's `gemini-embedding-001` model.
- Store the embeddings in n8n's Simple Vector Store under the key `college_pdfs`.

### Answering questions
- Receive a question through the n8n Chat Trigger.
- Pass it to a Gemini-powered AI Agent.
- Make the vector store available to the agent as a retrieval tool.
- Instruct the agent to answer using retrieved document content, keep answers concise, and provide a PDF source.

## Architecture

```mermaid
flowchart LR
    A[Manual Trigger] --> B[Search Google Drive PDFs]
    B --> C[Download PDF]
    C --> D[PDF Data Loader]
    D --> E[Token Splitter<br/>150-token overlap]
    E --> F[Gemini Embeddings]
    F --> G[Simple Vector Store<br/>college_pdfs]

    H[Chat Trigger] --> I[AI Agent]
    J[Gemini Chat Model] --> I
    K[Simple Memory<br/>6-message window] --> I
    G -. retrieval tool .-> I
```

## Tools used

- n8n
- Google Drive
- Google Gemini Chat Model
- Google Gemini Embeddings (`gemini-embedding-001`)
- PDF Data Loader
- Token Splitter
- Simple Vector Store
- n8n AI Agent and Chat Trigger

## Import and configure

1. Import `rag-college-assistant.workflow.json` into your n8n instance.
2. In the **Search files and folders** node, replace `REPLACE_WITH_YOUR_GOOGLE_DRIVE_FOLDER_ID` with the ID of your own PDF folder.
3. Add your Google Drive credentials to both Google Drive nodes.
4. Add your Google Gemini credentials to the embedding nodes and chat model.
5. Check the node settings against your installed n8n version.
6. Run the indexing branch, then test the chat with questions answered by your PDFs.

The workflow export does not include credentials or the source PDFs. You will need to connect your own accounts and documents.

## Example questions

- What does the document say about attendance requirements?
- What are the hostel rules mentioned in the PDFs?
- What is the placement registration process?
- Does the document mention a rule about [topic not covered in the PDFs]?

Compare answers with the source documents when testing.

## Current limitations

- The workflow uses n8n's **Simple Vector Store**, which is in-memory. Check its behavior across executions and restarts in your n8n setup; it is not a persistent database.
- PDF indexing starts manually. New or updated Drive files are not automatically indexed.
- The agent is instructed to answer from retrieved content, but a prompt alone cannot guarantee that every answer is correct.
- The prompt requests PDF source names. Verify that the document metadata is returned correctly in your setup.

## Privacy

Use documents you have permission to process. Do not upload private college documents, student information, credentials, API keys, or production webhook URLs to a public repository. The workflow JSON included here has environment-specific credential references and IDs removed.

## Repository files

- `rag-college-assistant.workflow.json` — sanitized n8n workflow export
- `README.md` — project overview and setup instructions

## Author

**Rithika Lakshmi Padala**  
GitHub: https://github.com/Rithika016
