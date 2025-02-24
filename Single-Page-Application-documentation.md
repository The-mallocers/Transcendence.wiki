This documentation is meant for contributors of this project, as the implementation of SPA was done through trial and errors and has its own quirks to be aware of.

# How SPA works
![image](https://github.com/user-attachments/assets/eeca00f8-908d-4d53-966a-00db7e71513f)
This is the page thats loads first no matter, our "base". No matter what the user inputs (outside of api calls), as we can see in the urls.py of the config : 
 
![image](https://github.com/user-attachments/assets/7361826e-2c87-4853-8e82-a6da249134ea)

Inside the footer of this base.html we have our spa.js script which will handle filling the actual content of the page.

![image](https://github.com/user-attachments/assets/5dd6daed-aee8-4067-9987-5a6759dc5e72)

I will speak copy pasting the entire code here, you can go checkout the implementations details yourself, but the idea is that our base.html as a div called "app", and our script will look at the url, look at its own routing table, and "fetch" aka make a request to our server to the appriopriate address, the server will give back a JSON with meta data and with the html to inject into the div.

(as of right now, 24 february, the routing table just adds "pages" in front of the url, but that might get more complex in the future)

# How to add a new page

Adding a new page is not an easy process and implies changes to both the javascript and the python backend.

First, add you new url to the list of routes in spa.js : 

![image](https://github.com/user-attachments/assets/b68537a8-b106-4bee-bf79-61ff60727a3f)

When the user will type your url, it will now properly try to fetch pages/newpage, but we need to add what to do in our python backend.
In apps/pages/urls add your new page : 
 
![image](https://github.com/user-attachments/assets/f27abb7e-ebb5-417a-a9af-eaaac3f5688e)

Basic Django 101, make a new app in the command line, then move the created folder into the apps folder :  

![image](https://github.com/user-attachments/assets/04a51ddc-f9f9-467e-86e7-81a6b384ec7d)

Create an urls.py and add a link to the url you want to the view : 

![image](https://github.com/user-attachments/assets/27f31b52-4bde-46c8-bd7d-fc1f23c79987)

Now in the view, this is where its different from before, instead of just calling "render" to render the page, we will return a json with the html we want and its metadata (right now its just the crsf token, but theres probably gonna be more in the future) : 

![image](https://github.com/user-attachments/assets/3a83a0b7-f91c-4e4b-85a6-2ae2b258e874)

The reason this work is because spa.js will look for the "html" member of the response and return it : 

![image](https://github.com/user-attachments/assets/3a28bccd-52db-43b0-8b67-d8adce8e8700)

And some indirections later, this html replaces the previous content of the "app" div :  
![image](https://github.com/user-attachments/assets/b4d98853-959f-4451-88d4-e35626cd46da)



