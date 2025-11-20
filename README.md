# Python-flask-application

1. Importing Flask
from flask import Flask


You're telling Python:

“Bring the Flask toolkit so I can build a website.”

🔍 2. Creating your Flask app
app = Flask(__name__)


This line creates your web application.

Think of it like:

“Flask, start an app for me.”

__name__ tells Flask where to find resources (templates, files, etc.).

🔍 3. Creating the Home Page
@app.route('/')
def home():
    return '<h1>Welcome to my page</h1>'

What’s happening?

@app.route('/')
This tells Flask:
When someone visits the main website address (like http://localhost:5555/
), run this function.

def home():
This is the function that runs.

return '<h1>Welcome to my page</h1>'
This is what you show the user in the browser.

So the home page displays:
✨ Welcome to my page

🔍 4. Creating a Dynamic User Profile Page
@app.route('/<string:username>')
def user(username):
    return f'<h1>Profile for {username}</h1>'

What this does:

/<string:username>
This means the URL will expect a name, like:

http://localhost:5555/Elijah

http://localhost:5555/Mzalendo

http://localhost:5555/Sarah

Whatever name you type becomes the username.

def user(username):
This function receives the username.

return f'<h1>Profile for {username}</h1>'
The page displays the username you typed.

Example:
If you go to:
👉 http://localhost:5555/Elijah

You will see:
✨ Profile for Elijah

🔍 5. Running the Server
if __name__ == '__main__':
    app.run(port=5555, debug=True)

What’s going on?

This part runs only when you run the file directly.

app.run(port=5555)
Starts a server on port 5555
Visit it in your browser using:
👉 http://localhost:5555

debug=True
Helps you automatically refresh when you save the file.

🟢 Simple Summary

Your code creates:

✅ Homepage → /

Shows:

Welcome to my page

✅ Profile page → /<username>

Shows:

Profile for <that username>


And the server runs on port 5555.