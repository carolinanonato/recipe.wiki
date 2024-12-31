This document provides detailed instructions for handling requests to create Vantage accounts for trial leads or new clients

---

## **Step 1: HubSpot**

### **1. Check for Existing Company**
1. Access your [Hubspot account](https://app.hubspot.com/login)
1. Search for the company in HubSpot by name.
2. If the company does not exist:
   - Hover over the CRM menu and click **Companies**.
   - Click **Create Company** (top-right).
   - Add the domain URL and Company Name.

### **2. Update Company Properties**
On the company page, update the following fields (all on the left side):

### Active Client
- **Active Client**  
  - Mark as **Yes** if it’s a new client (you will know by the request).  
  - Keep it as **No** if it’s just a trial.  

### Vantage Trial
- **Vantage Trial**  
  - Mark as **Yes** if they are on trial.  

### Paid Products (Subscription)
- **Paid Products (Subscription):** Choose the appropriate product based on the request.  
  - **Portal**: Default view. Provides access to the Market Intelligence page (excluding Data Explorer, Behavioral Insights, and API) + Guide to VCM + Tools.  
  - **OPD**: Full access to Offset Price Discovery.  
  - **API**: Full access to the API.  
  - **NBS Map**: Full access to the NBS Map. Add for all clients with Voluntary market access.  
  - **Shipping**: Shipping Position Manager. Adds this to the dropdown list for staff and makes it visible to the client.  
  - **Voluntary Position Manager**: Adds this to the dropdown list for staff and makes it visible to the client.  
  - **Industrial Position Manager**: Adds this to the dropdown list for staff and makes it visible to the client.  
  - **Market Data Explorer**: Add to clients who receive Voluntary, EU ETS, or Canada Carbon.  
  - **Behavior EU ETS**: Access to Behavioral Insights.  
  - **Behaviour EU ETS Trial**: Access to Behavioral Insights Trial.  
  - **CFR**: Access to Clear Fuels dashboard. Adds this to the dropdown list.  
  - **API Trial**: Trial access to the API. Currently, past Market Intelligence clients have access to it.  
  - **Basecamp**: Access to Basecamp. Currently not being used as sync.  
  - **Market**: Access to Market page only.  
  - **Reports**: Access to Reports page only.  
  - **Forecast**: Access to Forecast page only.  
  - **Technicals**: Access to Technical page only.  
  - **Datasets**: Access to Datasets page only.  
  - **Funding**: Access to Funding page only.  
  - **Calendar**: Access to Calendar page only.  
  - **Media**: Access to Media page only.  

### MA Paid Services (Subscription)
- **MA Paid Services (Subscription):** These are the subscriptions that determine the markets the user will see when they access Vantage.  
  #### Available Subscriptions:
  - **Alberta & BC** (“Canadian Markets”)  
  - **EPS** (“Canadian Markets”)  
  - **EU-ETS**  
  - **Federal Backstop**  
  - **Fuels**  
  - **GO**  
  - **GO & REC**  
  - **REC**  
  - **RGGI**  
  - **Shipping**  
  - **UK** (automatically added when you select **EU-ETS**)  
  - **VCM**  
  - **Washington** (automatically added when you select **WCI**)  
  - **WCI**  

  #### Ignorable Properties:
  - **North America Newsletter** (marketing property)  
  - **Free Weekly Summary** (marketing property)  

  #### Automatically Added (Free of Charge):
  - **Australia**  
  - **China**  
  - **International**  
  - **Latin America**  
  - **New Zealand**  
  - **South Korea**  

### Market Trials
- **Market Trials:** Follow the same logic as the Paid Subscriptions but for trial companies.  
  #### Available Trials:
  - **Trial WCI**  
  - **Trial Fuels**  
  - **Trial GO & REC**  
  - **Trial VCM**  
  - **Trial RGGI S&D**  
  - **Trial Alberta & BC** (“Canada Markets”)  
  - **Trial OBPS**  
  - **Trial EU-ETS**  
  - **Trial North America** (add this if they receive **WCI**)  



### **3. Add Users to Newsletters**

In addition to setting up the company properties, you must also add the users to our newsletters. Follow these steps:

1. **Locate the Contacts Section**  
   - Navigate to the **Company page** in HubSpot.  
   - On the right-hand side menu, find the section labeled **"Contacts"**.  
   - Click on **"View associated contacts"**. This will display a list of all users associated with that company.

2. **Check if the User Exists**  
   - Review the list to confirm if the user is already present.  
   - If the user does not exist, create a new contact:  
     - Click the **"Create contact"** button (the orange button in the top-right corner).  
     - Fill in the required details for the new user, such as their name, email address, and any other relevant information.

3. **Edit the User’s Details**  
   - Select the user for whom you need to provide **Vantage** and **Newsletter access** by clicking on their name.

4. **Assign the Relevant Paid Services**  
   - On the left-hand side of the user’s details page, locate the property labeled **"Paid Services"**.  
   - Add the same markets you assigned to the company. For example:  
     - If the company has **VCM** assigned under its properties, ensure **VCM** is also added to the user's Paid Services.

By following these steps, the users will be correctly subscribed to the newsletters with access to the appropriate markets.  


---

## **Step 2: Vantage**

### **1. Add Company**
1. Log in to [Staff App](https://staff.vantage.clearbluemarkets.com/dashboard).
2. Navigate to **Admin** > **Company**.
3. Enter the company's **Name** and **HubSpot ID** (found in the HubSpot URL).
4. Save and wait for the sync with HubSpot to populate the **Products** field. If the sync fails after 10 minutes, manually update the fields.

### **2. Add Users**
1. Go to **Admin** > **Users**.
2. Add the user's:
   - **Email**
   - **First Name**
   - **Last Name**
   - **Company**
   - **Type**:
     - **Level 100**: Guide to VCM users only.
     - **Level 200**: Full access for clients.
     - **Staff**: ClearBlue Markets team members.
     - **Trial**: Trial users.
3. Save and wait for the sync job. If subscriptions are incorrect after 10 minutes, update manually.

---

## **Step 3: Support and Communication**

### **1. Verify Permissions**
- Confirm all permissions and subscriptions are correctly set up for products and markets.

### **2. Notify the Client**
Send the following email:

**Subject:** Welcome to ClearBlue Vantage  

