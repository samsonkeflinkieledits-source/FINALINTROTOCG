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

Water: 
I used a scrolling water shader effect. A scrolling shader effect allows you to offset the UV so that it looks like the textures are moving, giving you a real time animated effect. It first starts with creating 2 float's, scrollX and scrollY allows you to move the UV's on the x and y axes. I then combine both and multiply it with Time and add the UV to it. Lastly, I add a texture and hook it to a sample texture and added it to baseColor. 
<img width="1297" height="581" alt="image" src="https://github.com/user-attachments/assets/53ea9187-a7ef-4410-86c2-8a649402b2ab" />
<img width="436" height="398" alt="Screenshot 2026-12-16 141726" src="https://github.com/user-attachments/assets/815d19ed-05a9-45a2-9c85-55000098cfb6" />

Color Shader:

I added my first ever shader to this project which is just a basic color shader. This color shader allows you to alter the rbg values to change the color of the object.

<img width="350" height="271" alt="image" src="https://github.com/user-attachments/assets/367e0f0a-04e1-4567-b2b6-5dc094f02b8b" />

<img width="482" height="452" alt="image" src="https://github.com/user-attachments/assets/90b47fa4-4cfa-4e81-b8f2-3870703aa790" />


Post processing effects: 

I added a film grain effect which allows the camera view to have a static effect on it. I thought it was a nice touch given the game is pretty old. I also added  vigenette which darkens the corners of the camera view.






