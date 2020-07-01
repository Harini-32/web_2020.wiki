## Introduction: 

The main objective of this tutorial is to understand the concept of developing a MEAN Stack application. In this tutorial, we learn about the MongodB, ExpressJS, and CRUD functionality using MEAN Stack.

## Implementation: 

## Mongo dB cluster:

• Below image is the MongoDB Atlas page, where we need to login to create the cluster.

![image](https://user-images.githubusercontent.com/60243183/86290715-ed231800-bbbb-11ea-9e13-983251348549.png)

• Click on the create cluster so that cluster will be created

![image](https://user-images.githubusercontent.com/60243183/86290893-33787700-bbbc-11ea-82f3-6b5b306049dd.png)

• Once the cluster is created click on the connect option to connect to the cluster

![image](https://user-images.githubusercontent.com/60243183/86290946-4c812800-bbbc-11ea-858b-9560d6b9c5a5.png)

• Choose the connection method as connect your application

![image](https://user-images.githubusercontent.com/60243183/86290992-5d319e00-bbbc-11ea-8099-aa80fcc39769.png)

• Copy the connection string and paste it in the app.js file 

![image](https://user-images.githubusercontent.com/60243183/86290992-5d319e00-bbbc-11ea-8099-aa80fcc39769.png)

•Pasted in the app.js code along with the password to store the data in MongoDB

![image](https://user-images.githubusercontent.com/60243183/86290310-43dc2200-bbbb-11ea-9665-07952427901e.png)

• In the below code we have used collection: ‘user-dates’—which will create the collection in the database. 

![image](https://user-images.githubusercontent.com/60243183/86290568-a7664f80-bbbb-11ea-9f37-d911f39a272c.png)

routes/book.js

The below code is for updating and deleting the book.

![image](https://user-images.githubusercontent.com/60243183/86291175-9d911c00-bbbc-11ea-9447-85746c60ce4b.png)

Update book

![image](https://user-images.githubusercontent.com/60243183/86291576-2a3bda00-bbbd-11ea-97b1-d84c8eb01cb1.png)

Delete Book

![image](https://user-images.githubusercontent.com/60243183/86291642-4770a880-bbbd-11ea-842e-8b8cee18030d.png)

## UI

The main page where a user can create book details

![image](https://user-images.githubusercontent.com/60243183/86291960-dc73a180-bbbd-11ea-8cf8-00b86837e108.png)

when clicked on the book, the user will get an option to edit or delete a book 

![image](https://user-images.githubusercontent.com/60243183/86291978-e4cbdc80-bbbd-11ea-97f1-f3e5723df3f0.png)

Updated author to Chetan

![image](https://user-images.githubusercontent.com/60243183/86292004-f319f880-bbbd-11ea-8883-929df24a5c28.png)

We can see the updated result

![image](https://user-images.githubusercontent.com/60243183/86292035-fe6d2400-bbbd-11ea-997e-5a75116f9075.png)

Deleted book

![image](https://user-images.githubusercontent.com/60243183/86292082-104ec700-bbbe-11ea-81b0-261403bb1225.png)


• In Collection DB user-dates have been created and loaded the book details successfully.

![image](https://user-images.githubusercontent.com/60243183/86292312-8b17e200-bbbe-11ea-90d0-5ccb2e5a97d3.png)

## Conclusion:

implemented update and delete functionality (user able to update the book details and delete the book from the database)