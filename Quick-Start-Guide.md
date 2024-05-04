# Quick Start Guide

Welcome to the Quick Start Guide for Perrito! Follow these steps to quickly set up your first WebSocket server and start testing your WebSocket clients.

## Prerequisites

Before you begin, make sure you have the following:

- Perrito installed on your machine. If you haven’t installed Perrito yet, please visit our [Installation](Installation) page for detailed instructions.
- Basic knowledge of WebSocket technology and client-server interactions.

## Step 1: Launch Perrito

Open Perrito from your applications folder or start menu. The main dashboard of Perrito will appear, where you can manage your WebSocket servers.

## Step 2: Create a New Server

1. Navigate to the **Servers** tab on the menu
2. A page titled **Create a WebSocket server** will appear where you can enter the server details. Fill in the following fields:
   - **Server Name** (optional): Enter a name for your server.
   - **Server host**: Specify the host address where the server should listen (e.g., `127.0.0.1`).
   - **Port**: Enter the port number on which the server will accept connections (e.g., `8080`).
3. Click **Create server** to create your first server!

## Step 3: Start the Server

1. Navigate back to the **Dashboard** page
2. In the sidebar titled **Clients**, select the dropdown labeled **Select server**
3. Your server should appear as a dropdown option. Select it.

## Step 4: Connect a WebSocket Client

1. Open your WebSocket client application. For beginners we recommend using [Postman](https://www.postman.com/) to spawn a WebSocket client quickly and easily.
2. Connect to the server using the IP address and port you specified (e.g., `ws://127.0.0.1:8080`).
3. Once your client has connected to your server, you should see a new button appear in the sidebar (e.g, `Client_1`). Click on it.
4. Send a test message from the server to the client to verify the server is broadcasting messages.
5. Send a test message from your client to the server to verify the server is receiving messages.

## Congratulations 🎉

You have successfully set up and run your first WebSocket server with Perrito!

## Need More Help?

If you encounter any issues or have questions, check out our [FAQs](FAQs) or [Troubleshooting](Troubleshooting) sections. For more detailed usage and configuration options, refer to the [Configuration Options](Configuration-Options) page.

Thank you for using Perrito, and happy testing!
