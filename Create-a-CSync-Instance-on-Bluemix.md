1.First you need to upload the CSync image to your bluemix registry. Follow the instructions [here](https://console.ng.bluemix.net/docs/containers/container_images_adding_ov.html#container_images_copying) to copy `ibmcom/csync` from dockerhub. If you already have the [Cloud Foundry CLI](https://github.com/cloudfoundry/cli/releases), you can use the [cf ic plugin](https://console.ng.bluemix.net/docs/containers/container_cli_cfic_install.html) and run the following command: 

 ```
 cf ic cpi ibmcom/csync registry.ng.bluemix.net/{your_namespace}/{test_image_name}:{tag_name}
 ```

2.Once you have the CSync image in your bluemix registry, sign in to your [Bluemix Console](https://console.ng.bluemix.net/dashboard/containers)

3.In the dashboard, click the `Create Containers` button as shown in the screenshot below:

![Start Containers](https://github.com/csync/csync-server/blob/master/images/createContainers.png)

3.Select the CSync image you uploaded. 

![CSync Image](https://github.com/csync/csync-server/blob/master/images/selectCsync.png)

4.Give your new container a name and choose the size you need. Select `Request and Bind Public IP` from the Public IP dropdown. For your public port, use `6005/tcp`.

![Options](https://github.com/csync/csync-server/blob/master/images/create-options.png)

4.1.To add environment variables to the container, click `Advanced Options`

![Advanced Option](https://github.com/csync/csync-server/blob/master/images/advancedOption.png)

4.2.Click `Add a new environment variable`

![Advanced Option](https://github.com/csync/csync-server/blob/master/images/envVariables.png)

5.Click `Create`. Bluemix will start building your container.

6.Once the container is running, check the `Container Details`. If the Public IP says `None`, click the arrow and choose the IP address to use or choose `Request and Bind Public IP`.

![Running](https://github.com/csync/csync-server/blob/master/images/running.png)

7.Use this IP address as `Host` and 6005 as your `Port` when connecting to CSync in your application.