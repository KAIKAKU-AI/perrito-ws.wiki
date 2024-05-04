Welcome to the Tutorials page for Perrito! This section provides a series of step-by-step guides to help you master Perrito and its features. Whether you're a beginner looking to get started or an experienced user seeking to explore advanced functionalities, our tutorials are designed to enhance your skills and knowledge.

## Tutorials overview

Here is a list of tutorials currently available. Each tutorial focuses on practical applications and real-world usage scenarios to help you integrate Perrito into your development and testing workflows efficiently.

- **1. Creating a server**: Learn the basics of setting up and running your first WebSocket server.
- **2. Handling clients**: Learn the basics of how to interact with connected clients.
- **3. Exploring the settings page**: A walkthrough of the general settings in Perrito.
- **4. Advanced: Mastering keyboard shortcuts**: Navigate through Perrito with ease using shortcuts.
- **5. Advanced: Message presets**: Find out how Perrito's message presets functionality can streamline your workflow.


## Tutorials

### 1. Creating a server
The most fundamental feature of Perrito is having the ability to spin up WebSocket server instances with a few clicks. This tutorial provides a step-by-step guide explaining how to set-up, customize, and navigate your WebSocket servers.

Navigate to the **Servers** page to get started. You will be greeted with the **Create a WebSocket server** section.

#### Understanding the **Create A WebSocket Server** page
*Server name* - This setting lets you customize the name of your WebSocket server. Servers can have any alpha-numerical name. The server name is purely used for you to identify the server from the dropdown list on the Dashboard.

*Server ID* - The server ID is dynamically created based on the server name provided. This ID is used by Perrito to distinguish between servers and must therefore be unique.

*Server host* - The host / IP address for the server to run on. If you are developing for clients on your local machine, the IP address range of (127.0.0.1 - 127.255.255.254) should be fine. If you are developing for clients on the same network use your computer's private IPv4 Address (typically starting with 192.168.x.x).

*Server port* - The port for the server to run on. WebSocket servers typically run on port `80`, however, for development it is usually recommended to use less commonly used ports in the range of 1024 - 65535. For the lowest risk of a clashing port, the range 49152 - 65535 is recommended as these ports are generally used for private and temporary purposes like development environments.

*Server URL preview* - A live display of your WebSocket server's URI. Note that this URI will only become active when the server is created.

#### Understanding the server info page

Once you have created your new server, it should appear on the sidebar on the left. Clicking on the server will take you to the server information page. Here you can see useful information such as the URL, host, port, and number of connected clients. The icons on top right provide the following functionality
- Restarting the server (Will close down the server and re-open it)
- Copy the URI of the server to your clipboard
- Edit the server

You can quickly navigate to the clients section of the dashboard with the **Jump to clients** button, and you can also delete the server with the **Delete** button.

### 2. Handling clients
Assuming you have created a server, navigate to the **Dashboard** page and select your server from the dropdown in the sidebar.

After connecting to your server with a WebSocket client, it should appear in the sidebar with a name similar to *Client_1*. Clicking on your newly connected client will let you interact with it.

#### Understanding the client info page
The client information page shows you the client's name, the path that it has connected to, and the client's message history. From this page, you can send close frames to your WebSocket client with the **Disconnect** button in the top right.

You also have the ability to send plain-text messages to your client using the **Send message** text input and **Send** button. After sending a message, you should see some text saying "Message sent" appear along with the message in the **Message history**. For more information on the **Apply message preset** dropdown menu, please see the **5. Advanced: Message presets** tutorial.

The arrows on the left of the message history panel indicate whether a message is incoming or outgoing. Outgoing messages have an arrow pointing **up** while incoming messages have an arrow point **down**.

### 3. Exploring the settings page
The settings page lets you tailor Perrito to your liking. From server defaults to color themes - Perrito's customization options are all available for you to mess around with on this page.

#### General settings
*Run Perrito on startup* - switch - Toggle whether or not Perrito will launch when you log into your operating system account.

*Change language* - dropdown - Select different languages for Perrito (W.I.P)

*Random server names* - switch - Toggle randomly generated server names on or off

*Default server name* - text - This option is only enabled if *Random server names* is turn **off**. When navigating to the **Create a WebSocket server** page, your default server name will be applied instead of a randomly generated name.

*Default server host* - text - Sets the default server host on the **Create a WebSocket server** page

*Default server port* - text - Sets the default server porton the **Create a WebSocket server** page

#### Appearance settings
*Set your default theme* - options - Lets you select from a Light, Dark, or System-synced theme for Perrito.

*Show stack trace on error* - switch - Displays in-depth error messages when Perrito runs into a problem.

#### Keyboard settings
**See the 4. Advanced: Mastering keyboard shortcuts tutorial for more information**

#### Presets settings
**See the 5. Advanced: Message presets tutorial for more information**

#### About settings
**This page includes system and version information that may be useful when debugging and developing Perrito**

### 4. Advanced: Mastering keyboard shortcuts
Looks like you're looking to elevate your Perrito abilities! Perrito's keybinds let you navigate through the software with ease. This tutorial will go through some default keybind workflows as well as how to change the default keybinds.

#### Default keybind navigation example.
The default keybinds are designed to make rapid navigation across pages as easy as possible. This example shows you how you can create a server, and navigate to a connected client using just your keyboard.

1. <kbd>CTRL + 2</kbd> - Navigate **Create a WebSocket server**
2. <kbd>TAB + ENTER</kbd> - Navigate to and press the **Create server** button
3. <kbd>CTRL + 1</kbd> - Navigate to the **Dashboard**
4. <kbd>TAB + ENTER + ARROW_DOWN</kbd> - Select the created server from the **Select server** dropdown
5. <kbd>ALT + 1</kbd> - Navigate to the first client

In just a few key strokes you have created a new server and navigated to a connected client on that server. Once you master these keybinds, you will be able to navigate Perrito with ease.

#### Editing keybinds

Navigating to the **Settings > Keyboard** (<kbd>CTRL + 3</kbd> then <kbd>ALT + 3</kbd> by default) will provide a full list of keybinds available with Perrito. By default, <kbd>CTRL</kbd> is used for the top navbar buttons, and <kbd>ALT</kbd> is used for the sidebar buttons. This page lets you customize the keybinds to your liking.

Once you click edit, Perrito will listen out for the next keystroke(s) you press and set the keystroke(s) for the command in question.

### 5. Advanced: Message presets
Message presets are one of the most requested features we received from developers at KAIKAKU. During development we found that we wanted to send pre-defined message schemas to our clients without needing to copy-paste every time. For this reason - we introduced Message Presets.

By default, there are no message presets included with Perrito, but they can easily be created in the Settings.

#### Creating a message preset

1. Navigate to **Settings > Presets**
2. Choose a *Preset name* - This is a name that you can use to distinguish between your message presets. (e.g `My preset 1` or `Default JSON Schema`)
3. Write out your preset content in the text box
4. Click **Save** to save your preset

#### Editing a message preset

1. Navigate to **Settings > Presets**
2. Under the **Choose a message preset** dropdown, select your preset name.
3. From here you can edit the preset name, content, or delete the preset.

#### Using a message preset

1. Navigate to a connected client in the **Dashboard**
2. Click on the **Apply message preset** dropdown
3. Select your newly created message preset. As soon as you click the preset, it will replace the content in your **Send message** text input.

## Feedback

Your feedback is valuable to us! If you have suggestions for additional tutorials or improvements to current ones, please let us know by opening an issue on our GitHub repository. Your input helps us improve and expand our documentation to better meet your needs.