To browse the PostgreSQL database instance running on AWS you need to install and setup pgAdmin 4, a management tool for PostgreSQL databases that runs within a web browser. It is possible to deploy pgAdmin 4 to a server and use it by connecting to it through a browser, but it's much easier to just download it and set it up on our local machines. This page should guide you through that process.


***

### Download and Install pgAdmin 4

Go to [https://www.pgadmin.org/download/](https://www.pgadmin.org/download/), download pgAdmin 4, and intsall it. This is pretty straight forward.

<br>

### Setup pgAdmin 4
#### First Run
When you first run pgAdmin 4, it will prompt you to create a master password. This password is specific for your local machine, it can be whatever you want. 

![](https://i.imgur.com/GnioPe9.png)

#### Connecting to Server
After you've set your master password, you should see an entry called **Servers** in the browser on the left. Right click on **servers** and choose **Create->Server...**.

![](https://i.imgur.com/3irjq2h.png)


The **Create-Server** window will pop up. Under the **General** tab, give it an appropriate name. I strongly suggest you name it **zoomappdev-db**. It doesn't have to be named this, but that's how I named it on AWS and we probably want to be consistent with the naming.

![](https://i.imgur.com/8EbWPED.png)

Under the **Connection** tab, enter the following:
* **Host name/address:** zoomappdev-db.cirzohpav7cd.us-east-2.rds.amazonaws.com
* **Password:** RandomForest00

The other entries are default properties that don't need to be messed with. Click save to connect.

![](https://i.imgur.com/Qcoheqi.png)

You should now see the server within the browser on the left.

![](https://i.imgur.com/6CLhgQe.png)

#### Viewing the Data

Now that you've connected to the server, you can view all of the databases on it. There are two default databases, **postgres** and **rdsadmin**. We won't be using these. Instead, I've created another database called **app** that we'll use for our application. Under the **Schemas (1)** -> **public** -> **Tables**, you'll see that I've created two tables. One for users and one for channels. 

![](https://i.imgur.com/OAK2E6T.png)

To view the entries of the table, simply right click on the table name and go to **View/Edit Data**. It gives you a few different options on how to view it.

![](https://i.imgur.com/W21WWi1.png)
