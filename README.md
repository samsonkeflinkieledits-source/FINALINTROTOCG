# FINALINTROTOCG

Hologram:

I added a hologram effect to the balls. A hologram is a shader effect that makes object semi transparent( Changing the alpha value) and sharpening the edges of the object which can be done by rim lighting. Rim lighting computes the dot product withe surface normal. In my photo it shows, me first find the normal vector and view direction  I put in the frenal effect and add a float called Fresnel power which lets me tweak its power. I then multiply it with the Fresnel color and added it with a sample texture. In my second branch, I started with a UV and split it and multiply it with "_line Frequency. I also have a time node that multiply with "_LineSpeed", After that I add both of them and sine(overtime) it. I step it and multiply it with "LineColor". Lastly I add them both and put it in the fragmanet shader(baseColor) and add a float called "transparency" and put it in the alpha channel.
<img width="1432" height="832" alt="image" src="https://github.com/user-attachments/assets/20593613-d722-4b34-85de-3d1f6ae5fa86" />
<img width="337" height="330" alt="image" src="https://github.com/user-attachments/assets/d270211b-8a9e-4df2-ae69-37506754ccbc" />
