# Deploy checklist

## Before deploying

- [ ] The app loads the saved pipeline, not a model trained at start-up.
- [ ] Every input is checked against input_rules.json with a clear message.
- [ ] The page says the demo uses fictional data.
- [ ] requirements.txt lists only what the app needs, with versions if the host needs them.

## Deploy (pick one free host)

- [ ] Streamlit Community Cloud: connect the GitHub repo, choose streamlit_app.py.
- [ ] Hugging Face Spaces: create a Gradio or Streamlit Space and push the app folder.
- [ ] Render: a web service running the app command.

## After deploying

- [ ] Open the live link in a private window.
- [ ] Try an empty field, a negative number and a huge number.
- [ ] Put the live link at the top of the README.
