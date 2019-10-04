### Branch
- feature/push_notification_library
### Download
- Third-party library source code: https://www.dropbox.com/s/59hkmwb4uso3jpc/vendor.zip?dl=0
- Ngrok to publish server-side: https://ngrok.com/download (Plz login before download)


### Setup
- Database structure: https://www.dropbox.com/s/phcyull9q2m0lxo/yaieiroha.sql?dl=0
- Unzip third-party library source code to root of yaneiroha-web source code
- Ngrok 
   + Install ngrok with using tip from https://ngrok.com/download then we will get a **link ** like this 

[![Screenshot from Gyazo](https://gyazo.com/72a4347956e1660da4c47669044a8a59/raw)](https://gyazo.com/72a4347956e1660da4c47669044a8a59)

   + Setup basic auth for yaneiroha-web
   + Encode basic auth to 64base: https://www.base64encode.org/ (ex. with (user:pass) bitvn:bitvn we will have Yml0dm46Yml0dm4=)
- In react-native app
   + In react-native app, using VSCode find all 'ngrok' url and replace with new ngrok link above
   + add Authorization foreach request 
> requestHeaders.set('Authorization', 'Basic Yml0dm46Yml0dm4='); 
- Put this code to index file for generate push notification
```
function push_noti() {
        $this->load->library('Push_notification_library');
        $this->push_notification_library->sendNotifytoUsers('TEST NOTI '.time(), 'Hello World!', 'chat', '1,2');
    }
```

