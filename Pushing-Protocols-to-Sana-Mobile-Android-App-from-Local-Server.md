## Ubuntu

1. Make sure that your computer and your Android device are on the same network.

2. Set up the Android app using instructions here: https://github.com/echo-crew/sana.mobile/wiki/Connecting-Sana-Mobile-to-Sana-Protocol-Builder-to-receive-push-notifications-for-procedure-updates

3. Run

    sudo ufw allow 8000

 to open port 8000 for the Android device to be able to connect to the Protocol Builder API server.

4. Optionally run

    sudo ufw allow 8080

 to also open port 8080 to allow the Android device to access the Protocol Builder Web application.

5. Run `ifconfig` in terminal to determine the IP Address of your computer on the local network.    

 In `src-backbone/gulpfile.js`, set the IP address of your local server:

    let data = {
        API_BASE: (Config.DEBUG ? 'http://192.168.2.59:8000' // put your local IP Address here
                                : 'https://sanaprotocolbuilder.me'),
        DEBUG: Config.DEBUG,
    };

6. Get a Firebase Cloud Messaging API key from https://console.firebase.google.com/project/sanamobile-1f7b1/settings/cloudmessaging/android:org.sana.android and set it in `protocol_pusher.py` in `src-django`.

7. In `src-django`, run your Django server from the IP Address of your computer. e.g. 

    ./manage.py runserver 192.168.2.59:8000

8. In `src-backbone`, run `gulp debug` to start serving the web application
