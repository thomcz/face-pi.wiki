This guide shows how to set up the android app you can find here to work with your Notification Hub you set up by using this guide.

**Important**: You need Android Studio 2.2 or higher and an Google Account!

1. **Clone**: https://github.com/thomcz/face-pi.git and **import** the android project into Android Studio.
2. Now click in the menu on **Tools** and **Firebase**. A sidebar will open and you need to click on **Cloud Messaging**. ![](https://github.com/thomcz/face-pi/wiki/pictures/set_up_firebase.png)
3. Now a Firebase Cloud Messaging assistant will open and you need to click on **Connect your app to Firebase**. Your internet browser will open and redirect you to a google login page where you need to log in and give Android Studio some permissions.
4. After that a new window will open in Android Studio and you can create a **new Firebase project**. Name your project and click the **Connect to Firebase** button. 

 ![](https://github.com/thomcz/face-pi/wiki/pictures/create_firebase_project.png)

After some time your project will be connected, a message will appear and it will be marked in the set up sidebar. 


 ![](https://github.com/thomcz/face-pi/wiki/pictures/firebase_connected.png)

Note: The second step **Add FCM to your app** should also be checked if not click on it and the dependency should be added automatically.

1. Now you need to change some Strings in the **NotificationSettings** class in the _com.face.notification.app.notification_ package. 
![](https://github.com/thomcz/face-pi/wiki/pictures/notificationsettings.png)
 1. First change the _HubName_ to the actual name of your **Notification Hub**.
 2. Then change the _SenderId_. You get this id from the [Firebase console](https://console.firebase.google.com/). Log in and select your project you have created before with Android Studio.
 3. Now click on the **settings** button and on **project settings**.
 
 ![](https://github.com/thomcz/face-pi/wiki/pictures/firebase_project_settings.png)
  4. Click on the **Cloud Messaging** tab and you'll find your _SenderId_ which you put into the **NotificationSettings** class and a _server key_ which you note down, because you'll need it in the next step.
![](https://github.com/thomcz/face-pi/wiki/pictures/firebase_keys.png)
2. In the final step you have to get some information from your **Notification Hub**.
 1. But first you have to **add** your Firebase **server key** into your **Notification Hub**. Select your Notification Hub and click on _Settings_ -> _Notification Services_ -> _Google (GCM)_ and insert your **server key** from Firebase into the field. 
![](https://github.com/thomcz/face-pi/wiki/pictures/firebase_azure_api_key.png)
 2. Finally click on **Access Policy** and copy the **DefaultListenSharedAccessSignature** String and insert it into the **NotificationSettings** class as the _HubListenConnectionString_.
![](https://github.com/thomcz/face-pi/wiki/pictures/azure_access_signature.png)
3. Now you can build the app on your phone.
