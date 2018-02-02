Name - Aravind Sheri,
Class_id - 36,
Team - 10-2

Technical Partner - Sharath Koppu
Class_id - 13,
Team - 10-2

Link for the ICP-3 wiki page of Sarath Koppu:
https://github.com/sharathk91/ASE-ICP-Spring-2018/wiki/ICP-%233:-Mashup-Application-using-Edamam-and-Watson-API

Problem Statement - Make a Mashup application using Edamam API to display Calories and Total Weight and use Watson Text to 
                    speech API to speak out the searched keyword.

Source Code - https://github.com/sheriaravind/ASE-ICP3

Steps involved in creating the application.

1. Created application id and key for Edamam API and Watson Text to Speech API.
2. Created a project(Nutrition) in Webstorm IDE and added angular.js and bootstrap plugins. 
3. The created Index.html page which has a text field and a button takes the entered food name and when we hit the 
   Nutrition Details button, calories and total weight is printed on the page and a background voice of the entered food 
   will be created when we click the voice button.
4. Javascript page(nutrition.js) has two functions.
   getNutritionDetails - When we click the Nutrition Details button it will connect to the Edamam API with the entered 
   food as input and prints Calories and Total weight of the food.
   getVoice - When we click the voice button the function will take the entered food name in the text area and connects 
   with the Watson Text to Speech API with the created credentials and produce speech of the entered input value i.e, 
   food. 

Below are the screenshots of the application and the outputs.

Edamam and Watson Text to Speech API Credentials:
![Credentials](https://raw.githubusercontent.com/sheriaravind/ASE-ICP3/master/Documentaion/Screenshots/Credentils.PNG)

Application in WebStorm:
![Application](https://raw.githubusercontent.com/sheriaravind/ASE-ICP3/master/Documentaion/Screenshots/Nutrition%20Application.PNG)

Nutrition Front end page:
![Front End](https://raw.githubusercontent.com/sheriaravind/ASE-ICP3/master/Screenshots/Nutrition_Frontend_Page.PNG) 

Nutrition Details after clicking the Get Nutrition Details:
![Nutrition Details](https://raw.githubusercontent.com/sheriaravind/ASE-ICP3/master/Screenshots/Nutrition_Details.PNG)

Speech Button:
![Speech](https://raw.githubusercontent.com/sheriaravind/ASE-ICP3/master/Screenshots/Speech_button.PNG)

Voice Page:
![Voice](https://raw.githubusercontent.com/sheriaravind/ASE-ICP3/master/Screenshots/Voice.PNG)





 
 


