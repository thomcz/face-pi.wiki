This guide will show you how to connect the Android App, your Firebase project and your Notification Hub.

To connect them you need to change some Strings in the **NotificationSettings** class in the _com.face.notification.app.notification_ package first. 

 ![](https://github.com/thomcz/face-pi/wiki/pictures/notificationsettings.png)

1. First change the _HubName_ to the actual name of your **Notification Hub**.
2. Then change the _SenderId_. 
 - You get this id from the [Firebase console](https://console.firebase.google.com/). Log in and select your project you have created before with Android Studio.
 - Now click on the **settings** button and on **project settings**.

 ![](https://github.com/thomcz/face-pi/wiki/pictures/firebase_project_settings.png)

 - Click on the **Cloud Messaging** tab and you'll find your _SenderId_ which you put into the **NotificationSettings** class and a _server key_ which you note down, because you'll need it in the next step.
![](https://github.com/thomcz/face-pi/wiki/pictures/firebase_keys.png)
2. Finally you need to connect your **Notification Hub**.
 - First you have to connect your Firebase project with your Notification Hub. To make this happen you have to **add** your Firebase **server key** into your **Notification Hub**. Select your Notification Hub and click on _Settings_ -> _Notification Services_ -> _Google (GCM)_ and insert your **server key** from Firebase into the field. 
![](https://github.com/thomcz/face-pi/wiki/pictures/firebase_azure_api_key.png)
 - Finally you need to connect your NotificationHub with the android app. Click on **Access Policy** and copy the **DefaultListenSharedAccessSignature** String and insert it into the **NotificationSettings** class as the _HubListenConnectionString_.
![](https://github.com/thomcz/face-pi/wiki/pictures/azure_access_signature.png)

Click here to see how to use the app.