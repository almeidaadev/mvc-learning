# Learning use MVC structure 

<h3 style="color:orange">what's MVC? </h3>
<h3>It's an architectural pattern <br> Where the acronym MVC means Model, View, Controller</h3>

### where Model is responsible for work with the database
### database queries search for a spefic thing
### View is responsible for the page display the contact with de user
### lastly Controller is like a brokered between Model and View

- The user sends a request (like clicking a button or visiting a URL).
- The Controller receives it and decides what to do — it's the traffic director.
- If data is needed, the Controller asks the Model, which talks to the database and returns results.
- The Controller then passes that data to the View, which builds the HTML page.
- The View sends the final response back to the user.
---

## Example Bellow

![alt text](imgs/image.png)