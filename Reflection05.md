# Week 5 Reflection
### Summary of accomplishments, tasks worked on, tasks completed
  * Configured Black Wan DHCP Server for Fog
  * Set up FOG (three times)
  * Created Windows Image
  * Imaged test laptop to verify image worked
### Issues encountered and how you addressed them
  * The firewall/router we were using did not have any options on the web client to set DHCP boot flags for FOG.  I had to go into the remote console and add them manually to the DHCP config file entry
  * In order to change the FOG IP address, you essentially need to comletely tear down the stack and recompile from source.  I had forgotten to change the IP from DHCP to static, so when I set up FOG I realized after I had gotten everyting set up, and pulled the windows image from the VM that I had to basically redo the entire thing.  I tried to recompile to change the IP address which worked, but then broke the image deployment.  After talking with Devin, I decided it would be easier to just create a new VM and redeploy FOG.
### Skills acquired or strengthened and lessons learned
  * How to set up fog, since I had to do it 3 times
  * Creating base images from VMs 
  * DHCP flags for network boot
  * Deploying images to physical hardware
### Thoughts/ideas that may impact the next week of work on your Capstone
  * Delays in setting up FOG delayed imaging of laptops, which took multiple days.  