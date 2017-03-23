**This Wiki is still under "developing". It's about the API which back-end provides for front-end. Our function declarations and implementations are already in our source code. Due to time limit, we haven't finished all of this wiki up to now. However, since the source code is ready, this wiki document will soon be finished.**
# RESTful API

- Return format:
`{feedback: result, ...}` result is 'Success' or 'Failure'

- User 
- Item
	- create a new item {login required}
		- `POST /items/create --data cid=<cid>&price=<price>&quantity=<quantity>&tags=[tags]&attributes={title:<title>, description:<description>, condition=<condition>, ...}` (`tags`,`attributes` are json)
	- get detail information of an item
		- `GET /items/<iid>`
	- Upload new pictures for an item, support multiple pictures uploading, file type: `.jpg, .png, .jpeg` {login required}
		- `POST	/items/<iid>/upload -F pic=@filename`
	- Delete a picture from a item {login required}
		- `DELETE /items/<iid>/pictures/<p>`
	- show a picture
		- `GET /items/<iid>/pictures/<p>`
	- show a thumbnail
		- `GET /items/<iid>/thumbnails/<p>`
	- show comments
		- `GET /items/<iid>/comments`	(return: list of [uid, content, timestamp])
	- add comment {login required}
		- `POST /items/<iid>/comments --data content=<content>`
	
- Category
	- get category list
		- `GET /categories` 
		- return: {feedback:'..',categories:[..]}
	- get items of one category
		- `GET /categories/<cid>/items` 
		- return: {feedback:'..', items:[..]}
- Follow
	- follow a user
		- `GET /follow/<uid>` 
		- return: {feedback:'..', follow:..}
	- unfollow a user
		- `GET /unfollow/<uid>` 
		- return: {feedback:'..'}
	- list followees
		- `GET /follow/followees`
		- return: {feedback:'..', followees:[..]}
	- list followers
		- `GET /follow/followers`
		- return: {feedback:'..', followers:[..]}
- Message

