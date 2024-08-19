# DAY 14
## L3MON

L3MON is a remote Android management suite, we can use it to gain access on any android smartphone. In easy words this is a Android RAT (Remote Administrative Tool).

STEP 1:First we install the JRE (Java Runtime Environment) on our system .

![image](https://github.com/user-attachments/assets/b4d6cd14-569a-4f1f-8503-8d6600ef31a1)

STEP 2: Next install the nodejs and npm in the system.

![image](https://github.com/user-attachments/assets/724f532a-fd2a-4279-8880-31b81e9a9ac2)

STEP 3: Now we are ready to install and configure L3MON.
We download it from it's GitHub by using git clone command:
git clone https://github.com/D3VL/L3MON/releases/download/1.1.2/L3MON-v1.1.2.zip.

![Screenshot 2024-08-19 102118](https://github.com/user-attachments/assets/3ab2f82a-17e1-4e7a-9380-cf868ac05bd7)

This command will download L3MON in our system. Now we create a new folder in our Desktop named L3MON and copy the downloaded zip file there.
Then we open a terminal window and navigate to L3MON in our Desktop by simply using cd command:
cd /Desktop/L3MON

Here we install all the dependencies by using following command:
npm install

STEP 4:Let start the server by using following command:
pm2 start index.js

![Screenshot 2024-08-19 102135](https://github.com/user-attachments/assets/ded3d540-7b92-4ebf-9d92-50bf0b04e239)
![Screenshot 2024-08-19 102159](https://github.com/user-attachments/assets/1221ef4f-9732-433c-a230-66c6f0b2c24a)

STEP 5: Now we need to edit maindb.json file using our favorite text editor mousepad.
nano maindb.json

![Screenshot 2024-08-19 104600](https://github.com/user-attachments/assets/1c3a0b0d-6aac-44c0-a080-911e077b50bc)

STEP 6: Here we edit the username if we want it. But in the password field, we need to give our password's md5 hash. Means if we fill here the password as plain text, will not work. We must need to put password's md5 hash.

![Screenshot 2024-08-19 104650](https://github.com/user-attachments/assets/8ff1b7c4-0e2e-41c8-9003-dd82ac0837b4)

Then we fill our username and password in maindb.json file then save and close this file.

![Screenshot 2024-08-19 104730](https://github.com/user-attachments/assets/19866bfa-b542-4d7c-a7ce-dc591d7a6c65)

STEP 7: Now we again start the server by using following command :
pm2 start index.js

![Screenshot 2024-08-19 104913](https://github.com/user-attachments/assets/2d2e95a5-22dd-49a5-a241-570921554ad0)

STEP 8: Then open our [localhost](http://localhost:22533/) in browser with 22533 port.

STEP 9: As we set our username admin and password reshma2005 we fill it and click on login.

STEP 10: We are successfully logged in.
Now we are in control. We need to open the APK builder tab.

