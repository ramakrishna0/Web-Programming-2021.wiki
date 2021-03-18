## Overview
Introduction to mobile development using Android Studio
* Install Android Studio https://developer.android.com/studio/index.html
* Install Java Development Kit (JDK) http://java.oracle.com/

## Task 1
* Create a simple login application that allows the user to login and logout
  * Create a login button on the login page
    * When user clicked the button, the screen will navigate to another page
    * Display alert if invalid email/password field is incorrect/empty
  * Create a logout button on the second screen
    * When user clicked the button, it will navigate the user back to the login screen
## GitHub Repository
* https://github.com/ramakrishna0/Web-Programming-2021/tree/main/Mobile%20ICP-8/DemoAppn
## Screenshot
## Task 1
* Login screen with login button
* Code Snippet (Login)
```
    public void login(View view) {
        EditText usernameV = (EditText)findViewById(R.id.username);
        EditText passwordV = (EditText)findViewById(R.id.password);
        String username = usernameV.getText().toString();
        String password = passwordV.getText().toString();

        boolean flag = false;
        if(!username.isEmpty() && !password.isEmpty()) {
            if(username.equals("Admin") && password.equals("Admin"))
                flag = true;
        }
        if(flag) {
            Intent redirect = new Intent(MainActivity.this, ViewActivity.class);
            startActivity(redirect);
        } else {
            new AlertDialog.Builder(MainActivity.this)
                    .setMessage("Invalid Username or Password")
                    .setCancelable(true)
                    .setPositiveButton(
                            "OK", (dialog, id) -> dialog.cancel())
                    .show();
        }

    }
```
* Main screen

<img src="https://github.com/ramakrishna0/Web-Programming-2021/blob/main/Mobile%20ICP-8/Screenshots/Screenshot%20(120).png">

* Display alert dialog

<img src="https://github.com/ramakrishna0/Web-Programming-2021/blob/main/Mobile%20ICP-8/Screenshots/Screenshot%20(121).png">

* Second screen after signing in

* Code Snippet (Logout)

```
    public void logout(View view) {
        Intent redirect = new Intent(ViewActivity.this, MainActivity.class);
        startActivity(redirect);
    }
```
* Welcome screen with logout button

<img src="https://github.com/ramakrishna0/Web-Programming-2021/blob/main/Mobile%20ICP-8/Screenshots/Screenshot%20(122).png">

* If user clicks on logout, redirect to home screen

<img src="https://github.com/ramakrishna0/Web-Programming-2021/blob/main/Mobile%20ICP-8/Screenshots/Screenshot%20(120).png">


