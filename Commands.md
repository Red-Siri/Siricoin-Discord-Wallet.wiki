## A page that shows examples of commands and how to use them.

## /balance  

**Usage:**  
Shows your spendable balance, simply type /balance, optional arguments exist.

**Optional arguments:**  
member - Ask for a members balance, first type @ and then the user name, you may also use an ID

**Example:**  
![image](https://user-images.githubusercontent.com/75716744/175307705-6938f42f-a45b-4b3e-811b-22df78abd96d.png)


## /address 

**Usage:**  
Gets a address, simply type /receive, optional arguments exist.

**Optional arguments:**  
member - Ask for a members balance, first type @ and then the user name, you may also use an ID  

**Example:**  
![image](https://user-images.githubusercontent.com/75716744/175307981-2777010d-d9ce-4357-bad7-7a9064e7fe24.png)

## /list_transactions  

**Usage:**  
Lists your transactions, simply type /list_transactions, no arguments are required, however there are optional ones.

**Optional arguments:**  
tx_asked - A integer that determines how much transactions will be listed, the default is 10.
member - Ask for a members balance, first type @ and then the user name, you may also use an ID  

**Example:**  
![image](https://user-images.githubusercontent.com/75716744/175308084-dfcf05d5-c6be-4b74-926a-41f34a799c9f.png)


## /enable2fa  

**Usage:**  
Enables 2FA, simply type /enable2fa, no extra arguments are needed.

**Example:**  
![image](https://user-images.githubusercontent.com/75716744/164046222-4cdd85dd-bfbc-43ad-b6b2-794c2597ebbd.png)

## /verify

**Usage:**  
Verifies that you setup 2FA - enforces it on /send, simply type /verify, arguments required.

**Required Arguments:**
otp_input - Your OTP, the one from your authenticator app.

**Example:**  
![image](https://user-images.githubusercontent.com/75716744/164047235-2587c127-962b-4112-a7a4-cd5be3c5881d.png)  
![image](https://user-images.githubusercontent.com/75716744/164047254-af68d8c0-4e80-434a-8974-c1771a34b1bb.png)

## /send

**Usage:**  
Send a transaction, simply type /send, some arguments are required.

**Required arguments:**  
amount - the amount you want to send (a float)
to_address - the address you will send the funds to (a string) or a member ID, or @

**Optional arguments:**  
otp_input - required if you ran /verify before, Your OTP, the one from your authenticator app. (an integer)

**Example:**  
![image](https://user-images.githubusercontent.com/75716744/175308247-c2e0c67d-dd03-4989-87c4-b6660130d035.png)

