Welcome to the Troubleshooting Guide for Perrito! Here, you will find solutions to some common issues that users might encounter when using Perrito. This guide is designed to help you resolve problems quickly and get back to developing and testing with minimal disruption.

## Common Issues and Solutions

### Issue: Server Won't Start

**Symptoms**: You attempt to start a WebSocket server, but it fails to launch, and you may receive an error message indicating that the server could not be started.

**Possible Causes and Solutions**:
- **Port Already in Use**: Ensure that the port you have assigned to your WebSocket server is not already in use by another application. You can check this by running a port scanning tool or using system utilities (like `netstat` on Windows or `lsof` on macOS and Linux).
- **Insufficient Permissions**: Check if Perrito has the necessary permissions to bind to the desired port. This is particularly a concern on Unix-based systems where ports below 1024 require elevated privileges.
- **Firewall Restrictions**: Verify that your firewall settings are not blocking Perrito. You may need to add an exception for Perrito in your firewall settings.

### Issue: Clients Cannot Connect to the Server

**Symptoms**: Clients attempting to connect to the WebSocket server hosted by Perrito receive errors like "Connection refused" or "Timeout".

**Possible Causes and Solutions**:
- **Incorrect Server Details**: Double-check the server IP and port number provided to clients. Ensure that they match exactly with what is configured in Perrito.
- **Network Configuration Issues**: If clients are on a different network, make sure that there are no network barriers (like NAT, VPNs, or Proxy) affecting the connection. Also, ensure the server's IP is not set to a localhost IP (127.0.0.x) when expecting external connections.
- **Server Not Active**: Ensure that the server is running and has not crashed or been stopped. Check to see if the server exists in the Perrito **Servers** page.

### Issue: Changes in Settings Not Taking Effect

**Symptoms**: After modifying settings in Perrito, the changes do not seem to apply or the previous settings seem to persist.

**Possible Causes and Solutions**:
- **Configuration Save Error**: Make sure you are saving the configuration changes properly. Look for any messages that might indicate a save error in the GUI.
- **Corrupted Configuration File**: In rare cases, the configuration file might become corrupted. Check the configuration file for any obvious errors, or revert to a backup if available. This file is available at `%appdata%\Roaming\Perrito\perrito_config.json`. Deleting the content of the `%appdata%\Roaming\Perrito\presets` folder may also fix preset-related issues.

### Issue: Perrito GUI Unresponsive or Crashing

**Symptoms**: The Perrito GUI freezes, crashes, or does not respond to user inputs.

**Possible Causes and Solutions**:
- **Software Bugs**: Ensure you are using the latest version of Perrito, as bugs are often fixed in newer releases. Check the [GitHub Releases page](https://github.com/KAIKAKU-AI/perrito-ws/releases) for updates.
- **Compatibility Issues**: Verify that your operating system and its components are compatible with Perrito. Update your system or consider running Perrito in a supported environment.

## More Help

If the solutions provided here do not resolve your issue or if you encounter a problem not covered in this guide, please feel free to [open an issue on GitHub](https://github.com/KAIKAKU-AI/perrito-ws/issues) with a detailed description of your problem, steps to reproduce it, and any error messages you have received. Our team and the community are here to help!