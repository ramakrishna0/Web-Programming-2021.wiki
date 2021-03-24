## Overview
Create an app using Android Studio
* Install Android Studio https://developer.android.com/studio/index.html
* Install Java Development Kit (JDK) http://java.oracle.com/
## Task 1
* Create an application (Pizza Ordering App)
  * Create an order page with checked boxes
    * User can choose different types of toppings
    * Summary button will navigate user to order summary page
    * Order button on both screens will send summary to email.
## GitHub Repository
https://github.com/ramakrishna0/Web-Programming-2021/tree/main/Mobile%20ICP-9
## Screenshot
## Task 1
* Main Screen

![](https://github.com/ramakrishna0/Web-Programming-2021/blob/main/Mobile%20ICP-9/Screenshots/main%20screen.png)
* User can modify qunatity

![](https://github.com/ramakrishna0/Web-Programming-2021/blob/main/Mobile%20ICP-9/Screenshots/main%20screen%202.png)
* Code Snippet (Qunatity)
```
    public void increment(View view) {
        if (quantity < 100) {
            quantity++;
            display(quantity);
        } else {
            Log.i("MainActivity", "Please select less than one hundred cups of coffee");
            Context context = getApplicationContext();
            String lowerLimitToast = getString(R.string.too_big_quantity);
            int duration = Toast.LENGTH_SHORT;
            Toast toast = Toast.makeText(context, lowerLimitToast, duration);
            toast.show();
            return;
        }
    }

    public void decrement(View view) {
        if (quantity > 1) {
            quantity = quantity - 1;
            display(quantity);
        } else {
            Log.i("MainActivity", "Please select atleast one quantity");
            Context context = getApplicationContext();
            String upperLimitToast = getString(R.string.too_small_quantity);
            int duration = Toast.LENGTH_SHORT;
            Toast toast = Toast.makeText(context, upperLimitToast, duration);
            toast.show();
            return;
        }
    }
```
* User can see summary of order by clicking on Summary button

![](https://github.com/ramakrishna0/Web-Programming-2021/blob/main/Mobile%20ICP-9/Screenshots/summary.png)
* Code Snippet (Create Order Summary)
```
    private String createOrderSummary() {
        // get user input
        EditText userInputNameView = (EditText) findViewById(R.id.user_input);
        String userInputName = userInputNameView.getText().toString();

        // check if pepperoni cream is selected
        CheckBox pepperoni = (CheckBox) findViewById(R.id.pepperoni_checked);
        boolean hasPepperoni = pepperoni.isChecked();

        // check if ham is selected
        CheckBox ham = (CheckBox) findViewById(R.id.ham_checked);
        boolean hasHam = ham.isChecked();

        // check if pineapple is selected
        CheckBox pineapple = (CheckBox) findViewById(R.id.pineapple_checked);
        boolean hasPineapple = pineapple.isChecked();

        // check if onion is selected
        CheckBox onion = (CheckBox) findViewById(R.id.onion_checked);
        boolean hasOnion = onion.isChecked();

        float price = calculatePrice();

        String orderSummaryMessage = getString(R.string.order_summary_name, userInputName) + "\n" + "\n" +
                getString(R.string.order_summary_pepperoni, boolToString(hasPepperoni)) + "\n" +
                getString(R.string.order_summary_ham, boolToString(hasHam)) + "\n" +
                getString(R.string.order_summary_onion, boolToString(hasOnion)) + "\n" +
                getString(R.string.order_summary_pineapple, boolToString(hasPineapple)) + "\n" + "\n" +
                getString(R.string.order_summary_quantity, quantity) + "\n" +
                getString(R.string.order_summary_total_price, price) + "\n" + "\n" +
                getString(R.string.thank_you);
        return orderSummaryMessage;
    }
```
* Code Snippet to send Summary data into next activity
```
    public void submitOrder(View view) {
        // create and store the order summary
        String orderSummaryMessage = createOrderSummary();
        // Write the relevant code for making the buttons work(i.e implement the implicit and explicit intents
        Intent intent  = new Intent(this, SummaryActivity.class);
        intent.putExtra("orderSummary", orderSummaryMessage);
        startActivity(intent);
    }

```
* Email app opens to send email of summary

![](https://github.com/ramakrishna0/Web-Programming-2021/blob/main/Mobile%20ICP-9/Screenshots/email.png)
* Code Snippet (Send Email)
```
    public void sendEmail(View view) {
        Intent intent = new Intent(Intent.ACTION_SEND);
        intent.setType("text/plain");
        intent.putExtra(Intent.EXTRA_EMAIL, new String[]{"orders@thepizzaplace.com"});
        intent.putExtra(Intent.EXTRA_SUBJECT, "Pizza Ordering App's Order");
        intent.putExtra(Intent.EXTRA_TEXT, createOrderSummary());

        if (intent.resolveActivity(getPackageManager()) != null) {
            startActivity(intent);
        }
    }
```

