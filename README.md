# FINALINTROTOCG

Hologram:

I added a hologram effect to the balls. A hologram is a shader effect that makes object semi transparent( Changing the alpha value) and sharpening the edges of the object which can be done by rim lighting. Rim lighting computes the dot product withe surface normal. In my photo it shows, me first find the normal vector and view direction  I put in the frenal effect and add a float called Fresnel power which lets me tweak its power. I then multiply it with the Fresnel color and added it with a sample texture. In my second branch, I started with a UV and split it and multiply it with "_line Frequency. I also have a time node that multiply with "_LineSpeed", After that I add both of them and sine(overtime) it. I step it and multiply it with "LineColor". Lastly I add them both and put it in the fragmanet shader(baseColor) and add a float called "transparency" and put it in the alpha channel.
<img width="1432" height="832" alt="image" src="https://github.com/user-attachments/assets/20593613-d722-4b34-85de-3d1f6ae5fa86" />
<img width="337" height="330" alt="image" src="https://github.com/user-attachments/assets/d270211b-8a9e-4df2-ae69-37506754ccbc" />

Tint/Lerp: 
I added a Tint shader effect to the rails. A tint is a effect that allows you to color a object slightly. In my image I show that I start with Time which allows me to do stuff for more than a single frame. I then multiple it with a float called time which allows me to change it in the inspector. I then add it to sine which does it over and over again and put it in a lerp node. lerp is linear interpolation which allows me to take to points and move them over a set period of time. A-- tint color one, B-- tint color two, T-- over time. I create a second branch that takes a texture2d and puts into a sample texture2d and adds both branches and puts it in the fragment shader.
<img width="660" height="358" alt="Screenshot 2026-12-16 134839" src="https://github.com/user-attachments/assets/fbf134bd-8fed-462d-8d49-155f9a0c16b3" />
<img width="651" height="351" alt="Screenshot 2026-12-16 134843" src="https://github.com/user-attachments/assets/664e2b58-707f-4f62-a1af-4857ca0e8d47" />
<img width="1526" height="762" alt="image" src="https://github.com/user-attachments/assets/150207b7-86a3-44b2-98cb-145ed8a5df50" />



