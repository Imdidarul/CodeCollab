# **CODE COLLAB**



A real-time, collaborative code editing platform that allows multiple developers to work together in a single workspace. By utilizing WebSockets, changes made by any user are instantly broadcasted to everyone else in the room.



##### **Features**

**Unique Room Generation:** Users can create a brand new room or join an existing one using a unique roomId and a chosen username.



**Real-Time Synchronized Editing:** Any code typed, deleted, or modified is instantly reflected on the screens of all connected users in that room.



**Concurrent User Handling:** Supports multiple developers collaborating simultaneously within the same session without interfering with each other's connection states.



**Streamlined UI:** A clean, minimal layout designed to keep the focus entirely on the code.



##### **Tech Stack**



###### **Frontend**

**HTML5 \& CSS3:** Built for a clean, distraction-free code-editing environment.



**Socket.io Client:** Listens for text mutations and handles real-time UI synchronization.





###### **Backend**

**Node.js \& Express.js:** Lightweight server routing and hosting for the static frontend assets.



**Socket.io:** Powers the bi-directional communication layer to sync text states smoothly across clients.





##### **Installation \& Setup**



**1. Prerequisites**

Make sure you have Node.js installed on your computer.



**2. Clone the Repository**

git clone https://github.com/Imdidarul/CodeCollab.git

cd codeCollab



**3. Install Dependencies**

npm install



**4. Run the Application**

npm start





