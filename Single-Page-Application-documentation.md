This documentation is meant for contributors of this project, as the implementation of SPA was done through trial and errors and has its own quirks to be aware of.

# How SPA works
![image](https://github.com/user-attachments/assets/eeca00f8-908d-4d53-966a-00db7e71513f)
This is the page thats loads first no matter, our "base". No matter what the user inputs (outside of api calls), as we can see in the urls.py of the config : 
 
![image](https://github.com/user-attachments/assets/7361826e-2c87-4853-8e82-a6da249134ea)

Inside the footer of this base.html we have our spa.js script which will handle filling the actual content of the page.

![image](https://github.com/user-attachments/assets/5dd6daed-aee8-4067-9987-5a6759dc5e72)

I will speak copy pasting the entire code here, you can go checkout the implementations details yourself, but the idea is that our base.html as a div called "app", and our script will look at the url, look at its own routing table, and "fetch" aka make a request to our server to the appriopriate address, the server will give back a JSON with meta data and with the html to inject into the div.

(as of right now, 24 february, the routing table just adds "pages" in front of the url, but that might get more complex in the future)

