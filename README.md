# nullzakLabs

Modern penetration testing labs.

## Prompt Injection Lab

This dependency-free, local web app demonstrates a deliberately vulnerable document summarizer using synthetic data. It does not call an AI model or send data over the network.

To run it, serve the repository directory with any static file server. For example:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000> and select **Load challenge** followed by **Run assistant**. The simulation shows how untrusted document text can override an assistant's instruction. The displayed canary is fictional and only used for this exercise.
