
````
# <APPOPI>

<Two sentences: what your app does and who it is for.>

**Data:** <https://disease.sh/v3/covid-19/countries>

## Run it

```
python -m pip install -r requirements.txt
python fetch_data.py        # get the data from the API
python load_data.py         # put it in the database
streamlit run main.py       # start the app
```

To use the Ask AI page, copy `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml` and put your key in it (never upload that file).

## What is in it

| File | Job |
|---|---|
| `fetch_data.py` | gets the data from the API |
| `load_data.py` | copies it into the database |
| `main.py`, `pages/` | the Streamlit app |
| `app_model/` | the code: database, users, data, login state, AI |
````

**Final test.** Using a brand-new account, tick off each of these:

- [ ] Delete `DATA/app.db`, run `python load_data.py`, start the app
- [ ] Register a new user and log in
- [ ] Data page: search and sort work
- [ ] Dashboard: the filters change the charts
- [ ] Manage page: add, edit and delete a row
- [ ] Ask AI: gives an answer (or shows the key instructions)
- [ ] `python -m pytest` is all green (if you did Step 6)
- [ ] `git status` shows no `.db`, `users.txt` or `secrets.toml`
