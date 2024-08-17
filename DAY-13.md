# DAY 13
## CAMPHISH

What is CamPhish?
CamPhish is techniques to take cam shots of target's phone front camera or PC webcam. CamPhish Hosts a fake website on in built PHP server and uses ngrok & serveo to generate a link which we will forward to the target, which can be used on over internet. website asks for camera permission and if the target allows it, this tool grab camshots of target's device.

To begin, acquire the CamPhish tool by visiting its GitHub page through the provided[ link](https://github.com/techchipnet/CamPhish). Alternatively, you can obtain it by entering the following command into your terminal.

git clone https://github.com/techchipnet/CamPhish

STEP 1: After Installing the tool just run it and you should see the following options.

![Screenshot 2024-08-17 163015](https://github.com/user-attachments/assets/adaeb479-47b6-42c1-8450-3d53f3a4e7b9)
 
STEP 2:

![Screenshot 2024-08-17 163031](https://github.com/user-attachments/assets/4b3331fc-3bbd-47ba-ad70-c3c1d5851ee7)

You can proceed with any option, but I suggest opting for option 1, which involves using Ngrok. Ngrok is the tool that facilitates exposure in this process.

STEP 3:Once you opt for the Live YouTube TV option, the system will prompt you to provide a watch ID, which you can obtain directly from YouTube. Here’s a demonstration: pick any video on youtube.com; for instance, I’ll choose the song “What is Love.” Check the URL, and you’ll find the watch ID. Refer to the screenshot below for clarification:
Original URL:_____________________= Extracted ID:_______________

![Screenshot 2024-08-17 163229](https://github.com/user-attachments/assets/8fffad12-a73b-4555-980e-9e3b94774fff)

STEP 4: Visit the [ngork](https://ngrok.com/) website, create an account, and navigate to the dashboard. Once there, go to “Authtoken,” copy the token, and paste it into the terminal as shown in the image below. And click on enter.

![Screenshot 2024-08-17 163532](https://github.com/user-attachments/assets/70084feb-f3b8-490d-b259-da52300b34b8)

STEP 5: In the provided Direct link, once the victim clicks on it, they will be directed to a YouTube page featuring the selected song. Simultaneously, a unique process begins, and as depicted in the screenshot below.

![Screenshot 2024-08-17 165333](https://github.com/user-attachments/assets/34eedffd-4f33-4a1e-9cce-d8e79d46e412)

![Screenshot 2024-08-17 170648](https://github.com/user-attachments/assets/0a1d712e-7bfc-496f-9eec-64111501c8ff)

STEP 6: I successfully obtained images of the victim, securely stored in my CamPhish folder.

![Screenshot 2024-08-17 170813](https://github.com/user-attachments/assets/f766d6e6-f14b-49fe-9bb9-2d5869ab345c)


