## OmniAuth Google 
- [docs](https://github.com/zquestz/omniauth-google-oauth2)

### Google API Setup
- Go to [https://console.developers.google.com](https://console.developers.google.com)
- Select your project.
- Click 'Enable and manage APIs'.
- IMPORTANT: Make sure **Contacts API** and **Google+ API** are **enabled**.
- Go to Credentials, then select the "OAuth consent screen" tab on top, and provide an 'EMAIL ADDRESS' and a 'PRODUCT NAME'
- IMPORTANT: **Wait 10 minutes** for changes to take effect. Do not panic if you get the `redirect_uri_mismatch` error.

### deadlock detected with capybara-webkit
- [http://stackoverflow.com/questions/21922046/deadlock-detected-with-capybara-webkit](http://stackoverflow.com/questions/21922046/deadlock-detected-with-capybara-webkit)
- user database-cleaner

### PG::ConnectionBad: could not connect to server: No such file or directory
- Check if Postgres is running. If not, start it.