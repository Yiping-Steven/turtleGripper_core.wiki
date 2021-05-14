Welcome to the turtleGripper wiki!

This code repo holds all the packages necessary for the turtleGripper to function. And most of them are categorized into the following 4 modules:
1. **nav_module**: To handle all the **navigation** tasks.
2. **cv_module**: To handle all the **vision** tasks.
3. **man_module**: To handle all the **manipulation** tasks.
4. **mng_module**: To **manage** all the tasks and interaction among above three modules and to provide a user interface for the user to command.

All the above 4 modules together form the architecture of the software system of the turtleGripper. Here's a diagram showing the conceptual design of it. ( There's a similar diagram in the mng_module subpage, showing what we actually did. )


![](https://github.com/Yiping-Steven/turtleGripper/blob/main/doc/TaskManager-in-detail.png)
The same diagram but more implementation-oriented:
![](https://github.com/Yiping-Steven/turtleGripper/blob/main/doc/Overall%20Framework.png)

Here's a pdf download [link](https://lucid.app/publicSegments/view/32049ea5-5bec-437c-b721-0ff24e07a5b6)  for your convenience.
For contributor's convenience, here's the [link](https://lucid.app/lucidchart/invitations/accept/inv_9d32309c-defc-4a61-884c-60501b5e0058) to modify this diagram.

5. The **simulation module**: Besides the 4 core modules above, we also have 2 independent packages, one creates the robot model and the other creates the Gazebo simulation environment. They are the **all_description** and the **tgrip_gazebo** packages. Together they consist the simulation module.

For more detailed information, please refer to the corresponding subpages for each module, still under construction.