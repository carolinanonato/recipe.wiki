This document provides detailed instructions for handling requests to create Vantage accounts for trial leads or new clients

---

## **Step 1: HubSpot**

### **1. Check for Existing Company**
1. Search for the company in HubSpot by name.
2. If the company does not exist:
   - Hover over the CRM menu and click **Companies**.
   - Click **Create Company** (top-right).
   - Add the domain URL and Company Name.

### **2. Update Company Properties**
On the company page, update the following fields (all on the left side):

- **Active Client**  
  - Mark **Yes** for new clients or **No** for trials.  
- **Vantage Trial**  
  - Mark **Yes** if they are on trial.  
- **Paid Products (Subscription)**  
  - Select the appropriate product(s) based on the request. Add a product even if they are on trial.  

#### **Product Options:**
- **Portal** (default view): Access to Market Intelligence page (excluding Data Explorer, Behavioural Insights, and API) + Guide to VCM + Tools.  
- **OPD**: Full access to Offset Price Discovery.  
- **API**: Full access to the API.  
- **NBS Map**: For all clients with Voluntary Market access.  
- **Shipping**: Adds Shipping Position Manager to dropdown for staff and clients.  
- **Voluntary Position Manager**, **Industrial Position Manager**: Adds corresponding dropdown options for staff and clients.  
- **Market Data Explorer**: For Voluntary, EU ETS, or Canada Carbon clients.  
- **Behavior EU ETS**, **Behavior EU ETS Trial**: Access to Behavioral Insights.  
- **CFR**: Adds Clear Fuels dashboard to dropdown.  
- **Basecamp**, **Market**, **Reports**, **Forecast**, **Technicals**, **Datasets**, **Funding**, **Calendar**, **Media**: Access as requested.

- **MA Paid Services (Subscription):**  
  Choose appropriate markets based on the client's request:
  - **Alberta & BC**, **EPS**, **EU-ETS**, **Federal Backstop**, **Fuels**, **GO**, **GO & REC**, **REC**, **RGGI**, **Shipping**, **UK**, **VCM**, **Washington**, **WCI**.

  Automatically included:  
  - **Australia**, **China**, **International**, **Latin America**, **New Zealand**, **South Korea**.

- **Market Trials:**  
  Follow the same logic as Paid Subscription but for trial companies. Options include:
  - **Trial WCI**, **Trial Fuels**, **Trial GO & REC**, **Trial VCM**, etc.

### **3. Add Users to Newsletters**
1. On the company page, go to **Contacts** > **View Associated Contacts**.
2. If the user does not exist:
   - Click **Create Contact**.
   - Fill in their details.
3. For each user:
   - Update their **Paid Services** property to match the company's markets.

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

