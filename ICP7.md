## Introduction: 
The main objective of this tutorial is to understand the concept of developing a MEAN Stack application. In this tutorial, we learn about the MongodB, ExpressJS, and CRUD functionality using MEAN Stack.

## Implementation: 

## Mongo dB cluster:
• Above image is the MongoDB Atlas page, where we need to login to create the cluster.
![image](https://user-images.githubusercontent.com/60243183/78045938-8a17b000-7344-11ea-9911-8343c7a19e95.png)

• Click on the create cluster so that cluster will be created
![image](https://user-images.githubusercontent.com/60243183/78045964-9439ae80-7344-11ea-8430-c9ded1dd502a.png)

• Once the cluster is created click on the connect option to connect to the cluster
![image](https://user-images.githubusercontent.com/60243183/78045995-a0257080-7344-11ea-9cf8-03bc4743d6b5.png)

• Choose the connection method as connect your application
![image](https://user-images.githubusercontent.com/60243183/78046024-a9aed880-7344-11ea-9493-0c2f773238c9.png)

• Give the ip address as 0.0.0.0/0 -- which can the accessible anywhere. Provide username and password 
![image](https://user-images.githubusercontent.com/60243183/78046065-b29faa00-7344-11ea-910f-fd2258e5e258.png)

• Copy the connection string and paste it in the app.js file 
![image](https://user-images.githubusercontent.com/60243183/78046100-baf7e500-7344-11ea-9dbe-995f7c1b937b.png)

•In the above code, the Connection string is pasted in the app.js code along with the password to store the data in mongodb
![image](https://user-images.githubusercontent.com/60243183/78046125-c3502000-7344-11ea-8138-86574ab6b871.png)

• In the above code we have used collection: ‘user-dates’—which will create the collection in the database. 
![image](https://user-images.githubusercontent.com/60243183/78046152-cba85b00-7344-11ea-922f-96d433eacc07.png)

• Collection DB user-dates has been created and loaded the book details successfully.
![image](https://user-images.githubusercontent.com/60243183/78046182-d531c300-7344-11ea-9fbb-32f4376a0a10.png)

In the use case, implement update and delete functionality (user should able to update the book details and delete the book from the database).

For update functionality steps to be followed:

Change the HTML page where it retrieves the data from the database.