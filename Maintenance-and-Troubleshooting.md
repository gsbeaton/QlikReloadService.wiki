QlikReloadService runs as a service on your Windows server under the name **Qlik Node Reload Service**.  The service runs on the [Node Windows Package](https://www.npmjs.com/package/node-windows).

## Steps to take if the service stops or is unresponsive

1. Verify the service is running:
2. Click on **Start** then type **Services**.  Press Return.
2. Scroll through the list of running services.  You are looking for **Qlik Node Reload Service**.
2. Highlight the service, then click on **Restart**.

## Starting the service after a server restart
If the server has been restarted, you may need to restart the QlikReloadService service.  Follow these instructions to get the service back up and running.

1. Navigate to the root of the folder that the QlikReloadService was installed in.  This is usually at `D:\QlikReloadService`.
2. Right click and then click on **Git GUI here**.  Alternatively, you can open Windows Power Shell and change directory to `D:\QlikReloadService`.
3. Type the following command
 ```javascript
    node node_service.js
 ```
4. Verify the service has started by following the steps in the section above. 
