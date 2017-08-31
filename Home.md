Welcome to the mindframe_backend wiki!

## entries
GET    /entries(.:format)      . 

POST   /entries(.:format)      . 

PAYLOAD for POST:  
*  title      :string
*  body       :text
*  published  :boolean
*  entry_id   :integer
*  good_day   :integer



## entry (singular) . 

GET    /entries/:id(.:format) . 

PATCH  /entries/:id(.:format) . 

PUT    /entries/:id(.:format) . 

DELETE /entries/:id(.:format) . 


## users . 

GET    /users(.:format)       . 

POST   /users(.:format)       . 


## user . 

GET    /users/:id(.:format)    . 

PATCH  /users/:id(.:format)    . 

PUT    /users/:id(.:format)    . 

DELETE /users/:id(.:format)    . 
