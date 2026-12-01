# Privacy policy

This is the owner's personal, self-hosted AgentCloak instance for their own mailbox. It is not offered to other users.

## Google account access

Dashboard sign-in requests `openid`, `https://www.googleapis.com/auth/userinfo.email`, and `https://www.googleapis.com/auth/userinfo.profile`. A Gmail connection requests `https://www.googleapis.com/auth/userinfo.email` and `https://www.googleapis.com/auth/gmail.readonly` by default. If the owner enables marking messages as read, it requests `https://www.googleapis.com/auth/gmail.modify` instead of `gmail.readonly`; that broader scope also permits other mailbox changes, although this app's mark-as-read tool only removes `UNREAD`. If the owner enables drafts, it also requests `https://www.googleapis.com/auth/gmail.compose`.

Messages are fetched when the owner's agent requests them, checked against sensitive-mail filters, and redacted for personal data before the filtered response is returned to the owner's AI agent using an API key. Filters can miss content. This app does not sell the data, share it with third parties beyond the owner's agent, or use it for advertising or model training.

The owner's server stores encrypted OAuth tokens, account and filter settings, and API key hashes. If an activity log is enabled in a version that supports it, it can also store agent requests and filtered responses for 30 days by default.

Use of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including its Limited Use requirements.

The owner can revoke access under **Google Account → Security → Third-party connections**, or delete the Gmail connection in the AgentCloak dashboard. For privacy questions, [open an issue](https://github.com/AndrewPopesku/AgentCloak/issues) on this repository.
