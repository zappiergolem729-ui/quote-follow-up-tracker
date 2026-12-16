# Quote Follow-Up Tracker

A small browser app for a service business that gets quote requests by text, email, and phone. It puts the inquiries, next follow-up dates, and editable replies in one place.

## Try it

Open `index.html` in a modern desktop browser. It runs without installation, a server, or an API key. On a phone, open a hosted copy in Safari or Chrome; some file previewers don't run JavaScript.

1. Choose **Due now** in the inquiry queue.
2. Open **Fence gate repair** and click **Make draft**.
3. Edit the reply or copy it for review. The app never sends messages.
4. **Mark followed up** after replying outside the app. This records today and lets you pick or clear the next follow-up date without closing the inquiry.
5. The queue shows the quote’s status separately from **Overdue** or **Due today**. Follow-up dates are shown in the queue, not sent as notifications.

You can add a fictional inquiry, reload to see local changes where supported, or use **Reset demo** to start over.

## Scope

Fox Hollow Services, the customers, and all inquiries are fictional. Replies are generated from local templates, **not** an AI API. The app does not access any inbox or upload data. It uses browser-local storage for convenience; don't use it to store real customer information. Browser policies can limit persistence or clipboard access for local files.

The idea came from a simple workflow: decide who needs a follow-up today, draft the reply, then let the owner review it before sending.
