Welcome to the mindframe_backend wiki!

## entries
GET    /entries      . 

POST   /entries      . 

PAYLOAD for POST:  
*  title      :string
*  body       :text
*  published  :boolean
*  entry_id   :integer
*  good_day   :integer



## entry (singular) . 

GET    /entries/:id . 

PATCH  /entries/:id . 

PUT    /entries/:id . 

DELETE /entries/:id . 


## users . 

GET    /users       . 

POST   /users       . 

Payload for POST:
*  username               :string . (required)
*  email                  :string
*  password               :string . (required)
*  password_confirmation  :string . (required)
*  phone                  :string



## user . 

GET    /users/:id    . 

PATCH  /users/:id    . 

PUT    /users/:id    . 

DELETE /users/:id    . 
