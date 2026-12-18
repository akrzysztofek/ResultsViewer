# ResultsViewer

A single web page that shows the newest answer ScreenAnalyzer committed to a private GitHub repo: the question, the chosen answer in large type, and a bar with the probability of each option. It checks for a new answer every 15 seconds.

The page holds no data. In the browser it asks GitHub for the newest file under `answers/` in the repo you enter, using a token that is saved only in that browser.

## Set up a device
1. Open the page (GitHub Pages: `https://<owner>.github.io/ResultsViewer/`).
2. In Settings, enter the answers repo as `owner/repo` and a token.
3. The token: GitHub > Settings > Developer settings > Fine-grained tokens > Generate new token. Repository access: only the answers repo. Permissions: Contents, read-only.

Answers in the multiple-choice format (Question, Type, option table, Answer) get the bar layout; anything else is shown as Markdown.
