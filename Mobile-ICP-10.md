## Overview
Android development with JSON data from APIs, parsing JSON data, error handling, Async Task Class and ListView

### Programming elements:
* RESTful Services
* ListView
* Adapter
* Recycling
* Multi-Threading
* Async Task

* Install Android Studio https://developer.android.com/studio/index.html
* Install Java Development Kit (JDK) http://java.oracle.com/

## Task 1
* Create an app on Earthquake by displaying recent earthquake information
  * Main activity should display a list of information about earthquakes
  * User will be directed to a webpage of USGS, with more information about the specific earthquake
* API - https://earthquake.usgs.gov/fdsnws/event/1/
* Follow all the TODO instructions in the file given by course/professor

## GitHub Repository
* https://github.com/ramakrishna0/Web-Programming-2021/tree/main/Mobile%20ICP-10

## Screenshot
## Task 1
* Main activity should display a list of information about earthquakes
<img src="https://github.com/ramakrishna0/Web-Programming-2021/blob/main/Mobile%20ICP-10/Screenshots/main.png" width="20%">

### Task 2
* Clicking on any information will direct user to USGS webpage containing more information

<img src="https://github.com/ramakrishna0/Web-Programming-2021/blob/main/Mobile%20ICP-10/Screenshots/browser.png" width="20%">

### Code Snippets
* TODO: 4. Create a new intent to view the earthquake URI.Send the intent to launch a new activity
```
Intent intent = new Intent(Intent.ACTION_VIEW);
intent.setData(earthquakeUri);
startActivity(intent);
```
### Code Snippets 
* TODO: 1. Create a URL from the requestUrl string and make a GET request to it
* TODO: 2. Read from the Url Connection and store it as a string(jsonResponse)
* TODO: 3. Parse the jsonResponse string obtained in step 2 above into JSONObject to extract the values of
                        "mag","place","time","url"for every earth quake and create corresponding Earthquake objects with them
                        Add each earthquake object to the list(earthquakes) and return it

```
            url = new URL(requestUrl);
            HttpURLConnection connection = (HttpURLConnection) url.openConnection();
            connection.setRequestMethod("GET");
            connection.setRequestProperty("Accept", "application/json");

            if (connection.getResponseCode() != 200) {
                throw new IOException("Http error code: " + connection.getResponseCode());
            }

            try (InputStream stream = connection.getInputStream();
                 InputStreamReader reader = new InputStreamReader(stream);
                 BufferedReader buffer = new BufferedReader(reader)) {
                StringBuilder builder = new StringBuilder();

                String line;
                while ((line = buffer.readLine()) != null){
                    builder.append(line).append(System.lineSeparator());
                }

                JSONArray array = new JSONObject(builder.toString()).getJSONArray("features");
                for (int i = 0; i != array.length(); i++) {
                    JSONObject object = array.getJSONObject(i).getJSONObject("properties");
                    earthquakes.add(new Earthquake(object.getDouble("mag"),
                            object.getString("place"),
                            object.getLong("time"),
                            object.getString("url")));
                }
            } catch (JSONException e) {
                Log.e(LOG_TAG, "Error parsing JSON array: " + e);
            }

            connection.disconnect();
```

