This guide shows how to set up the android app you can find here to work with your Notification Hub you set up by using this guide.

**Important**: You need Android Studio 2.2 or higher!

1. **Clone**: https://github.com/thomcz/face-pi.git and **import** the android project into Android Studio.
2. Now click in the menu on Tools and click on Firebase. A sidebar will open and you need to click on Cloud Messaging. TODO:pic
3. Now a Firebase Cloud Messaging assistant will open and you need to click on **Connect your app to Firebase**. Your internet browser will open and redirect you to a google log in page where you need to log in and give Android Studio some permissions.
4. After that a new window will open in Firebase and you can create a new Firebase project. Name your project and click the **Connect to Firebase** button. TODO: pic. After some time your project will be connected, a message will appear and it will be marked in the set up sidebar. TODO pic

Note: The second step **Add FCM to your app** should also be checked if not click on it and the dependency should be added automatically.

1. Now you need to change some Strings in the NotificationSettings class in the com.face.notification.app.notification package. TODO: pic
 1. First change the HubName to the actuall name of your Notification Hub.
 2. Then change the SenderId. You get this id from the [Firebase console](https://console.firebase.google.com/). Log in and select your project you have created before with Android Studio.
 3. Now click on the Settings button and on project settings. TODO: pic
 4. Click on the Cloud Messaging tab and you'll find your SenderId which you put into the NotificationSettings class and a server key which you note down, because you'll need it in the next step. TODO: pic

2. In the final step you have to get some information from your Notification Hub.
 1. But first you have to add your Firebase server key into your Notification Hub. Select your Notification Hub and click on Settings -> Notification Services -> Google (GCM) and insert your server key from Firebase into the field. TODO: pic
 2. Finally click on **Access Policy** and copy the **DefaultListenSharedAccessSignature** String and insert it into the NotificationSettings class as the HubListenConnectionString. TODO: pic

3. Now you can build the app on your phone.
