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
 
## Login
* endpoint: ```/artist/login```
* HTTP Method: ```POST```
* Payload:
    ```
    {
      'username': 'string', # can be the username or email. If none match with existing user, throw error
      'password': 'string' # must be a valid password
    }
    ```
* On success, user will be logged in (django session will be set and next request will be done with an authenticated user). No object are return (```HTTP 204 NO CONTENT```)

* On error, error code and message are send in a payload: ```{'error_code': 'error_message'}```

## Logout
* endpoint: ```/artist/logout```
* HTTP Method: ```POST```
* No payload:
* User session is closed

## Get Artist
* endpoint: ```/artist/'^[A-Za-z0-9 _-]+$'/```
* HTTP Method: ```GET```
* On success, artist catch in regex url attributes will be returned.
    ```
    {
     'id': int # read_only, this will be only returned.
     'user': 'string', # actually the username
     'email': 'string',
     'artist_image': file,
     'artist_banner': file,
     'artist_bio': 'string',
     'artist_signature': 'string',
     'artists_followed': [int] # represent a list of followed artist ids
    }
    ```
* On error, error code and message are send in a payload: ```{'error_code': 'error_message'}```

## Update Artist
* endpoint: ```/artist/'^[A-Za-z0-9 _-]+$'/```
* HTTP Method: ```PATCH```
* Payload:
    ```
    {
     'id': int # read_only, this will be only returned.
     'user': 'string', # actually the username
     'email': 'string',
     'artist_image': 'url',
     'artist_banner': 'url',
     'artist_bio': 'string',
     'artist_signature': 'string',
     'artists_followed': int # represent the followed artist id
    }
    ```
As the method is PATCH, you can either update all fields, or just some of it. 

* On success, artist will be updated and the Payload above will be sent, with updated values.

* On error, error code and message are send in a payload: ```{'error_code': 'error_message'}```

## Delete Artist
* endpoint: ```/artist/'^[A-Za-z0-9 _-]+$'/```
* HTTP Method: ```DELETE```
* On success, delete artist catch in regex url.
* On error, error code and message are send in a payload: ```{'error_code': 'error_message'}```

## List Artist
* endpoint: ```/artist/list-artists/```
* HTTP Method: ```GET```
* On success, return a list of artist, eg:
    ```
     [
      {'artist_image': None, 'id': 7, 'username': 'KeserTwo'},
      {'artist_image': None, 'id': 8, 'username': 'KeserThree'},
      {'artist_image': 'http://localhost:8000/media/artist_image/kaizer_UVt1e9v.jpg',
       'id': 6,
       'username': 'KeserOner'}
     ]
    ```
* On error, error code and message are send in a payload: ```{'error_code': 'error_message'}```

## Create photo
* endpoint: ```/photo/upload/'^[A-Za-z _-]+'/ # regex correspond to a valid artist username```
* HTTP Method: ```POST```
* Payload:
    ```
    {
      'comment': 'string',
      'picture': file
    }
    ```
* On success, the created photo is returned (201).
    ``` 
     {
      'comment': 'ouais trop ouf',
      'id': 5,
      'picture': 'http://localhost:8000/media/art_picture/twesh.jpg'
     }
    ```
* On error, error code and message are sent in a payload: ```{'error_code': 'error_message'}```

## List artist photos
* endpoint: ```/photo/list/'^[A-Za-z _-]+'/ # regex correspond to a valid artist username```
* HTTP Method: ```GET```
* On success, the list of photos is returned.
    ``` 
    [
     {'comment': 'ouais trop ouf',
      'id': 13,
      'picture': 'http://localhost:8000/media/art_picture/twesh_wFLNqJu.jpg'},
     {'comment': 'ouais trop ouf',
      'id': 9,
      'picture': 'http://localhost:8000/media/art_picture/twesh_Qs4MjuS.jpg'},
     {'comment': 'ouais trop ouf',
      'id': 8,
      'picture': 'http://localhost:8000/media/art_picture/twesh_c9dQj6T.jpg'},
     {'comment': 'ouais trop ouf',
      'id': 6,
      'picture': 'http://localhost:8000/media/art_picture/twesh_OogCmJ5.jpg'},
     {'comment': 'ouais trop ouf',
      'id': 5,
      'picture': 'http://localhost:8000/media/art_picture/twesh.jpg'}
    ]
    ```  
* On error, error code and message are sent in a payload: ```{'error_code': 'error_message'}```

## Get photo
* endpoint: ```/photo/'\d+'/ # regex correspond to a valid photo id```
* HTTP Method: ```GET```
* On success, the photo is returned. eg: `/photo/5/`
    ``` 
     {
      'comment': 'ouais trop ouf',
      'id': 5,
      'picture': 'http://localhost:8000/media/art_picture/twesh.jpg'
     }
    ```  
* On error, error code and message are sent in a payload: ```{'error_code': 'error_message'}```

## Delete photo
* endpoint: ```/photo/'\d+'/ # regex correspond to a valid photo id```
* HTTP Method: ```DELETE```
* On success, the photo is deleted. No object returned (204)
* On error, error code and message are sent in a payload: ```{'error_code': 'error_message'}```