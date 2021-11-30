This node is here to configure your unifi controller only one time . 

Configure it : 

* Name is a free field . Use it to recognize it later
* Url : the url to contact to your unifi controller . You can include scheme (http/s), domain or ip, and port . Without slash `/`
* strictSSL : Is your SSL certificate valid ? or only self signed ? Setting it to false will allow self signed certificates
* UserName : the userName of your user (local account prefered, without 2FA) . It can be better to create a new user, only for node-red.
* password : the password of your user

![configuration panel screenshot](https://github.com/thib3113/node-red-contrib-unifi-client/blob/main/documentation/unifi-controller/unifi-controller.png?raw=true)