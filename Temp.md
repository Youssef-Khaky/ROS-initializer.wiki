Pull request summary:
```
 git diff  master --stat
 uuv_dave/launch/uuv_dave_electrical_mate.launch             |  46 +++++++++++++++
 uuv_dave/models/plug/model.config                           |  16 +++++
 uuv_dave/models/plug/model.sdf                              |  51 ++++++++++++++++
 uuv_dave/models/socket_box/model.config                     |  16 +++++
 uuv_dave/models/socket_box/model.sdf                        | 132 ++++++++++++++++++++++++++++++++++++++++++
 uuv_dave/worlds/uuv_dave_electrical_mating.world            | 149 +++++++++++++++++++++++++++++++++++++++++++++++
 uuv_mating/CMakeLists.txt                                   |  53 +++++++++++++++++
 uuv_mating/models/Hybrid-Connector-Inner-sans-animation.dae | 140 ++++++++++++++++++++++++++++++++++++++++++++
 uuv_mating/models/Hybrid-Connector-Outer.dae                | 151 +++++++++++++++++++++++++++++++++++++++++++++++
 uuv_mating/models/Inner-Plug.png                            | Bin 0 -> 457702 bytes
 uuv_mating/models/Outer-Plug.png                            | Bin 0 -> 414175 bytes
 uuv_mating/models/untitled.dae                              | 101 ++++++++++++++++++++++++++++++++
 uuv_mating/models/untitled_out.dae                          | 188 +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
 uuv_mating/package.xml                                      |  35 +++++++++++
 uuv_mating/src/uuv_mating.cc                                | 434 ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
```
Related issue: issue # & (link to issue)
# Overview
Underwater electrical lead connection is a common task performed by UUV. A video of this task being performed can be found [here](https://www.youtube.com/watch?v=lMfnwZiPp2s&feature=youtu.be).  
The `uuv_mating_plugin ` plugin in the `uuv_mating` package provides the mating/unmating functionality.
# Getting Started  
To get started with a world with a socket and a plug to connect please run the following command. `insert command`.  
`insert picture`  
In this world you will notice a that there is a plug at the sea bed next to a an electrical box with a socket/receptacle on one of its faces. Using the UUV's manipulator arm you can pickup and push the plug against the socket to connect them together, then later on pull on it to disconnect them.  
 
This world demonstrates the functionality of the `uuv`
# Under the hood  
There are three states for the plug as represented by the following diagram. 
<img width="758" alt="plug_mating_state_machine" src="https://user-images.githubusercontent.com/13877149/90967917-de6a2a80-e4b3-11ea-8e8f-69ef51f440dc.png">
## Free state
When the plug is not close to the socket, it is in the free state and is not physically bound to socket. The plug transitions from this state to the joined state when it is aligned with the socket and is within close proximity.
## Joined state
When the plug is in this state, it is bound to the socket with a prismatic joint. The plug can be pushed towards the the socket. Once enough force is applied to the socket from the plug, the plug goes into the the fixed state.
## Fixed state 
When the plug is in this state, it is fixed to the socket and all of it's degrees of freedoms are locket. To release the plug from the socket, a pulling force on the plug must be applied using the UUV's manipulator arm's fingers. Once enough force is applied, the plug goes into the free state.

# Limitation
1. The current plug-in is not designed to support multiple plugs and sockets. 
2. To go from the `Fixed` to `Free` state, the force that needs to be applied from the plug needs to come from a link that contains the name `finger_tips`.  


# Future Improvements 
1. Allow for more than one plug/socket, to be functional in this world. 
