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
		- `GET /categories` (return: {feedback:'..', category_list:[..]})
	- get items of one category
		- `GET /categories/<cid>/items` (return: {feedback:'..', items:[..]})

- Follow
- Message
