**Troubleshooting**
-------------------

### **1\. Missing `api_key.enc`**

-   If the file is missing, the script will prompt you to enter your Bearer Token and generate the file automatically.

### **2\. Fetch Error**

-   Ensure the X.com profile is public.
-   Verify your Bearer Token is valid and has permissions for the API.

### **3\. PDF Report Errors**

-   Ensure `assets/logo.jpg` exists.
-   Verify the `fpdf` library is installed.