# January 10th - February 10th
Worked on designing the logo of the app. Used Canva and a free icon to design the logo. Might make more changes later, but, for now, will keep it. Still working on completing the API Call. I think the call is being made, but I still need to figure out how to render the data and display it. Also been working on a splash screen, which displays the logo and then disappears after a short period of time. After the splash screen disappears, it will lead to the home page. Still figuring out how to connect the two. Also looked into the backend services. Researched Firebase and AWS. Ultimately decided to go with Firebase because, I believe, it would be enough for what I'm trying to do! 

**Preliminary logo**: 
![BOOK_v2](https://github.com/user-attachments/assets/cab624dd-3b7c-4296-907f-23a3d2116129)

***
I do want to make something fancier, but I would have to do research on what tools to use. If I have time, I will definitely update the logo.

**Next week**: Will finish rendering the data from the API call. I have been doing research and I think I'm pretty close. Will start implementing Firebase. Will start doing research on how to create the groups based on random codes. 

**Links I want to come back to**: 
[Expo Splash Screen](https://docs.expo.dev/versions/latest/sdk/splash-screen/) | [Animating Splash Screen](https://medium.com/@qa.sixsigma/animating-your-first-impression-a-guide-to-creating-a-stunning-splash-screen-in-react-native-70f96c020d0a) | [React Native Docs](https://reactnavigation.org/docs/getting-started/) | [React Native Navigation](https://reactnavigation.org/docs/hello-react-navigation/?config=static)

# February, March, and April 
Redesigned the logo, with a new name in mind. The name for the app is now NovelNet - emphasizing the connection that this app allows. The name and logo were both created using GeminiAI. Finished rendering the data from the API, however, this page needs some tweaking. Want to bring in the covers of the book. Also, the code for the API call doesn't work completely - still has some issues with connectivity. 

Also built out the splash screen, originally with the old logo (in the previous page), but has now been updated with the new logo. I will attach the new logo to the end of this page. 

Also created a project with Firebase and created a Cloud Firestore db, with the necessary collections for the groups and books. I also created a login page which utilizes firebase auth to authenticate a user. 

Worked on designing a whiteboard UI, and did some research on online templates for use. Found some that I like, especially for the profile page. 

Also researched how to build groups/channels with React Native. Had originally planned to let the user create a group (similar to Kahoot). However, after some consideration, I have decided to have a more 'channel' feel to the groups (similar to Microsoft Teams). In this case, the users will be allowed to send in their picks, see the pick of the month, and send in polls for either calendar availability or pick of the month. 

**New logo**: 
![Remove background project](https://github.com/user-attachments/assets/89ad9dc5-940f-4eab-8b75-e8978ed912cd)

***

# May 
Finished the login page and the UI (might update UI later to match the rest of the application). However, had some issues with Expo and dependency versions. After much trial and error, I was able to fix the error. 

Original Error: 
[ConfigError.txt](https://github.com/user-attachments/files/20019398/ConfigError.txt)

Steps taken: 

Also, had issues with how the past logo was shaped; it was not a square so I was getting an error. For the new logo, I made sure to check in Mac Preview that the size was a perfect square. I also had an error in my firebaseConfig file where I was not initializing firebaseAuth correctly (on line 25, I had getAuth instead of initializeAuth).

# Summer - Update 1
Got the splash screen working correctly (light blue background and loading screen), with the correct logo. The logo has been updated and the name has been officially chosen as 'Novel Net'. I tried to implement a login screen to save the users data. However, I ran into a plethora of errors due to this. Basically, to run firebase auth, I had to do a development build. Then, I had to do npx expo run:android in Android studio to get the app to pop up on the emulator. Initially, I was able to get it to run properly. However, it eventually broke due to maven/gradle inconsistencies. Despite my best efforts to fix it, I was unable to do so. Due to time constraints, I decided to remove the login page for now, and file it away under features for the future. 

At this point, I'm able to successfully run the app using Expo Go.