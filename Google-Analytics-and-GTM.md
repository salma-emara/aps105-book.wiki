In Google Analytics 4 (GA4), the setup and tracking process is different from Universal Analytics (UA). Here’s how you can differentiate between keyword search and semantic search using GA4:

### Step 1: Set Up Site Search Tracking in GA4

1. **Log in to Google Analytics** and navigate to your GA4 property.

2. Go to the **Admin** panel by clicking the gear icon in the bottom left.

3. Under the **Property** column, click on **Data Streams**.

4. Select your web data stream (the one for your website).

5. Scroll down to **Enhanced Measurement**, and make sure it's enabled. 

6. In the Enhanced Measurement settings, make sure that **Site search** is toggled on. By default, GA4 will capture searches based on common query parameters like `q`, `s`, `search`, etc. You may need to verify that it’s capturing searches correctly by checking your website’s URLs.

7. If your website uses a custom query parameter that isn't included by default, click on the **gear icon** next to Site search and add the query parameter `q` (as used in your URLs) if it's not already listed.

### Step 2: Create a Custom Dimension to Track Search Types

To differentiate between keyword and semantic search, we can use a custom dimension in GA4 based on the page URL:

1. **Log in to GA4** and navigate to your property.

2. Go to **Admin** > **Custom Definitions** > **Custom Dimensions**.

3. Click **Create Custom Dimension**.

4. Set the **Name** to something like "Search Type".

5. For the **Scope**, select **Event**.

6. For the **Event parameter**, enter `page_location`. This parameter captures the full URL of the page.

7. Save the custom dimension.

### Step 3: Use GA4 Event Tracking for Search Types

You can track the specific event using Google Tag Manager (GTM) or directly in GA4 to differentiate between keyword and semantic search:

#### Using Google Tag Manager (GTM):

1. **Log in to GTM** and select your container.

2. Create a new **Variable**:
   - Name: "Search Type"
   - Type: **Custom JavaScript Variable**
   - Code:
     ```javascript
     function() {
         var url = window.location.href;
         if (url.includes("semantic-search.html")) {
             return "Semantic";
         } else if (url.includes("search.html")) {
             return "Keyword";
         }
         return "Unknown";
     }
     ```

3. Create a new **Tag**:
   - Tag Type: **GA4 Event**.
   - Configuration Tag: Select your GA4 Configuration tag.
   - Event Name: "search_type".
   - Event Parameters: Add a parameter with the name "search_type" and value `{{Search Type}}`.

4. Create a **Trigger**:
   - Trigger Type: **Page View**.
   - Conditions: Set the condition to fire when the Page URL contains `search.html` or `semantic-search.html`.

5. Save and publish your GTM container.

### Step 4: Analyze Search Type Data in GA4

1. In GA4, navigate to **Reports** > **Engagement** > **Events**.

2. Look for the event named "search_type".

3. Use the custom dimension "Search Type" to differentiate between keyword and semantic searches.

4. You can also create custom reports or explore this data using the **Explorations** feature in GA4.

### Summary

In GA4, the approach involves setting up event tracking and using custom dimensions to capture and analyze specific behaviors like keyword vs. semantic searches. Using GA4's custom definitions and Google Tag Manager for advanced event tracking allows you to tailor the tracking to your specific needs and differentiate based on URL patterns.

### To view details

In GA4, Reports > Engagement > Events. Look for search_type. Look for the search_type event. 

You can create an empty report too as shown at the end of [this](https://www.optimizesmart.com/how-to-set-up-site-search-tracking-in-ga4/).


### Where?

Should appear here: search_type

<img width="1299" alt="image" src="https://github.com/user-attachments/assets/5718c488-69b5-4004-88a0-ec07440a7ef6">

### Set up Google Analytics events in Tag Manager

https://support.google.com/tagmanager/answer/13034206?hl=en&ref_topic=6333310&sjid=15420046562483845309-NC
