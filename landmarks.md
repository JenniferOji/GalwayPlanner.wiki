# Landmarks Page

### The Restaurant and Activities page have the exact same layout just using different images and browser links

##### This is what the output screen of the Landmarks, restaurant and Activity page should look like 
![image](https://github.com/JenniferOji/GalwayPlanner/assets/127999049/522f453b-3935-4559-adfa-0102ab1ed6ae)

## Landmarks.ts
- reads data from an external json url and populates the landmarks array
- The landmarks.html is populated using data binding 
- Based on the name bound in the html page, passed in the method, it outputs a corresponding image from a local older 

![image](https://github.com/JenniferOji/GalwayPlanner/assets/127999049/83dc98ea-d8ad-48b5-8c75-ead58c49fdcb)

- using the browser plugin to open a review sight based on the bound name in the Landmarks.html page

![image](https://github.com/JenniferOji/GalwayPlanner/assets/127999049/3fa4e79a-47af-4223-a92d-834f3ba242d6)

## Landmarks.html
- here you can see the binding: it takes the place.name of the landmark as a parameter in the method to display the output 
- If the 'see more' button is clicked, it will check if the contents is hidden or not; if hidden, it will show an expanded description of the landmark, and the button will change to say 'see less', When the button is pressed again, it will check if the contents is displayed, and if it are, it will hide the content
- There is also have a navigation component at the top of the page with icons to navigate to the other pages easier 

![image](https://github.com/JenniferOji/GalwayPlanner/assets/127999049/e93caed7-f59a-4d83-bdbd-dcef8cd888d8)



 