Welcome to the customerOrder wiki!

I got the idea for this project from a problem we have in my workplace, i work in a clothes shop and there are around 40 stores in ireland, when a customer wants something ordered in from another store we dont really have a system in place, we just have a copy where we write the customers name contact details and product code and sometimes when a store sends it they get lost or forgotten about. so i thought a system where nothing can get lost and a photo of the product would be a great solution. 

I tried to make the website as concise as possible with only one page. The navbar has the company logo and a home button, on the homepage it consists of a table that shows the current customers in the database, I made their names links so that when you click on it it brings you to a new page by their 'ID' and displays their info, theres a back to home button aswell. 

To add a new customer i encorperated a bootstrap modal, that when clicked it pops up with the form to add a new customer. For the image upload i used the import multer,Multer is a node.js middleware for handling multipart/form-data, Multer adds a body object and a file object to the request object. The bodyobject contains the values of the text fields of the form, the file object contains the files uploaded via the form.it also stores all images uploaded to disk, in an uploads folder in client/public folder. 
Once the customer details are added a message should pop up saying it has been successfully uploaded.

Beside the customer details on the home page is an edit button and a delete button, the delete button instantly deletes the details from the database by id and it disapears from the home page.
The edit button will bring you to a page where you can change the details/image of the customer order.

i have the project structered so that the front end is all in the client folder, The schema is stored in the models folder, the routes folder holds all the routing methods for the website. i used the express.Router class to create modular, mountable route handlers. 

i  used a .env file to hold my mongodb connection link. 