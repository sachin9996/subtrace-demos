# Replaying a uniqlo.com workflow offline <!-- Add video link here -->

Subtrace lets you record and replay browser workflows. This example shows how to replay a recorded workflow on the Uniqlo website.

# Running the example

1. Download and install the Subtrace app from [here](https://mac.subtrace.com). This will install the Subtrace CLI.

2. Download the [Uniqlo recording file](uniqlo.subtrace) from this repo.

3. Run Subtrace with the recording file:

   ```
   subtrace run -i ~/Downloads/uniqlo.subtrace -- https://uniqlo.com
   ```

   This will open a browser window.

![Browser window open with Uniqlo's home page](assets/workflow-1.png)

4. Click on the hamburger menu on the top right -> Outerwear.

![Clicking on Outerwear](assets/workflow-2.png)

5. Scroll down and select the first item on the page (Seamless down parka).

![Selecting the parka](assets/workflow-3.png)

6. Dismiss the popup and click "add to cart".

![Adding to cart](assets/workflow-4.png)

7. Click on View Cart. This completes the trajectory.

![Trajectory complete](assets/workflow-5.png)
