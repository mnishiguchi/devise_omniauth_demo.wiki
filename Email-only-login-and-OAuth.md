[Medium](https://medium.com/)-style email-only login.

---

## User stories

### A new user signs in with email.
```
  < Click on Signs in with email button on the home page >
        |
  [ Email form opens ]
        |
  < Type an email and click on the submit button >
        |
  [ Confirmation email is sent to the submitted email and take user to home page with a message ]
        |
  < Check the email in the inbox and click on the confirmation link >
        |
  [ Sign in user ]
```

### A user who signed in with email previously signs in with Twitter.
```
  < Click on Signs in with Twitter button on the home page >
        |
  < OAuth result contains email? >  
        | No                  | Yes
  [ Email form opens ]     [ Sign in user ]
        |
  < Type an email and click on the submit button >
        |
  [ Confirmation email is sent to the submitted email and take user to home page with a message ]
        |
  < Check the email in the inbox and click on the confirmation link >
        |
  [ Sign in user ]
```

### A new user signs in with Twitter.
```
  < Click on Signs in with Twitter button on the home page >
        |
  [ Email form opens ]
        |
  < Type an email and click on the submit button >
        |
  [ Confirmation email is sent to the submitted email and take user to home page with a message ]
        |
  < Check the email in the inbox and click on the confirmation link >
        |
  [ Sign in user ]
```

### A user who signed in with Twitter previously signs in with Facebook.
```
  < Click on Signs in with Facebook button on the home page >
        |
  [ Email form opens ]
        |
  < Type an email and click on the submit button >
        |
  [ Confirmation email is sent to the submitted email and take user to home page with a message ]
        |
  < Check the email in the inbox and click on the confirmation link >
        |
  [ Sign in user ]
```

### A user who signed in with Twitter previously signs in with Twitter again.
```
  < Click on Signs in with Twitter button on the home page >
        |
  [ Sign in user ]
```

### The currently user who signed in with Twitter connects to Facebook.
```
  < Click on Connect to Facebook button on the dashboard page >
        |
  [ Associate that Facebook info with the current user ]
```

---

## Inspiration
![](https://github.com/mnishiguchi/omniauth_login_demo/blob/master/medium_login_ui_images/01_sign_in_buttons.png?raw=true)
![](https://github.com/mnishiguchi/omniauth_login_demo/blob/master/medium_login_ui_images/02_sign_in_with_email.png?raw=true)
![](https://github.com/mnishiguchi/omniauth_login_demo/blob/master/medium_login_ui_images/03_email_sent.png?raw=true)
![](https://github.com/mnishiguchi/omniauth_login_demo/blob/master/medium_login_ui_images/05_finish_creating_account.png?raw=true)
![](https://github.com/mnishiguchi/omniauth_login_demo/blob/master/medium_login_ui_images/06_settings.png?raw=true)

---

## Resources
- [Devise: Delay and or resend Devise's confirmation email for manually created users](http://stackoverflow.com/a/20745722/3837223)
- [Devise docs](http://devise.plataformatec.com.br/#configuring-controllers)
- [Devise source](http://www.rubydoc.info/github/plataformatec/devise/Devise/)
