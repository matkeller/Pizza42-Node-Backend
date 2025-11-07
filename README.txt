How to Create Your Node.js Express Server (macOS)

You already have npm, which is perfect. Here are the steps to get your server running from the terminal.

1. Create a Project Directory
First, open your Terminal and create a new folder for your project. Then, navigate into it.

mkdir my-express-app
cd my-express-app


2. Initialize Your Node.js Project
This command creates a package.json file, which keeps track of your project's details and dependencies (like Express).

npm init -y


3. Install Express
Now, install the Express library from npm. It will be added as a dependency in your package.json.

npm install express


4. Create Your Server File
Create a file named index.js. You can do this in the terminal:

touch index.js


Now, open this index.js file in your favorite text editor (like VS Code, Sublime Text, or even TextEdit) and paste the code from the index.js file I provided.

5. Run Your Server
With the index.js file saved, go back to your terminal (making sure you are still in the my-express-app directory) and run the following command:

node index.js


You should see the message: Server running at http://localhost:3000/. This means your server is active!

6. Test Your Server
You'll need two separate Terminal windows for testing (one to keep the server running, one to send commands).

A. Test the GET Request
You can do this in your web browser by visiting http://localhost:3000, or you can use curl in a new terminal window:

curl http://localhost:3000


You should receive the response: {"message":"Hello! This is a GET request."}

B. Test the POST Request
In your new terminal window, use curl to send a POST request with some JSON data. The express.json() middleware in the code is what allows your server to understand the incoming JSON.

curl -X POST http://localhost:3000 -H "Content-Type: application/json" -d '{"name":"Alex"}'


You should receive the response: {"message":"Hello, Alex! This is a POST request."}

To stop the server, go back to the terminal where it's running and press Ctrl + C.

