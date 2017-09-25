# WebServices specifications
## Create Artist (user)
* endpoint: ```/artist/register```
* HTTP Method: ```POST```
* Payload:
    ```
    {
      'username': 'string', # '^[A-Za-z0-9 _-]+$', must be unique, min length 3
      'email': 'string', # must be unique and a valid email address
      'password1': 'string',
      'password2': 'string', # must be identic to password1
    }
    ```
* On success, user will be send back and logged in (django session will be set and next request will be done with an authenticated user)
    ```
    {
       'username': 'username',
       'email': 'email@mail.com'
     }
   ```
* On error, error code and message are send in a payload: ```{'error_code': 'error_message'}```
 