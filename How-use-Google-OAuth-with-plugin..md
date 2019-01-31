***Attention the Google OAuth will redirect to graylog.***

Steps
--------------------- 

    Acess your google account https://console.developers.google.com/apis/
    Create a new credentials for you. (Use OAuth client and Web Application)
    Get the client secret and client id

    Acess the plugin and configure 
    https://www.googleapis.com/oauth2/v4/token
    https://www.googleapis.com/oauth2/v2/userinfo
    <your redirect url>
    <your client id>
    <your client secret>
    <Always choice Automatically create users>
    <Choose default role>
    
    Example request i did
    https://accounts.google.com/o/oauth2/v2/auth?redirect_uri=http://localhost:8080&prompt=consent&response_type=code&client_id=<client id>&scope=openid%20email%20profile%20https://www.googleapis.com/auth/plus.me%20https://www.googleapis.com/auth/userinfo.email%20https://www.googleapis.com/auth/userinfo.profile%20https://www.googleapis.com/auth/plus.profile.agerange.read%20https://www.googleapis.com/auth/plus.profile.language.read&access_type=offline
