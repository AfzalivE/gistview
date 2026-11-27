# gistview

Renders an HTML file from a GitHub gist, including secret gists.

```
https://afzalive.github.io/gistview/#<gistId>
https://afzalive.github.io/gistview/#<gistId>/<fileName>
```

The gist ID stays in the URL fragment, so the browser does not send it to the GitHub Pages server. The page reads the gist from the GitHub API and runs it in a sandboxed iframe.
