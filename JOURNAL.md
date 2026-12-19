# Precision Electric Vehicle — Project Journal

A motorized car aimed at traveling a set distance and speed as accurately as possible.

---

## November 1, 2026 — Initial Design

Created initial sketches of the vehicle. Noted preexisting materials (main motor: JGB37-520 + Arduino Uno). Researching polyurethane with TPU or solid hubs. Lots of YouTube for inspiration and research.

<img width="1600" height="812" alt="Initial design" src="https://github.com/user-attachments/assets/ae48aa9b-4f8f-4148-b2c3-d2fcf3ee8bc3" />

**Total time spent: 2h**

---

## November 3, 2026 — Further Research on the Topic

I wanted to make this vehicle similar to a kit found on the internet. I made a few design changes, though. Instead of using a gear drive, the car will use belts and pulleys. I also opted to use a motor with a built-in encoder instead of separate items.

**Reference:** [Electric Champion Kit — Unphayzed](https://unphayzed.com/product/electric-champion-kit-2026-3d-printed-parts/)

<img width="2000" height="2000" alt="Research" src="https://github.com/user-attachments/assets/851ef804-a44f-408b-bf1c-c23c05cc8fc5" />

**Total time spent: 2h**

---

## November 6, 2026 — First CAD Iteration

I made a quick Onshape draft, which was super thick and unoptimized. It used custom polyurethane wheels, which I deemed had too soft of a hub. The motor also had to be turned.

<img width="770" height="443" alt="First CAD iteration" src="https://github.com/user-attachments/assets/9aad4dae-e3f5-4bc4-9ef7-4c471afb9ff5" />

**Total time spent: 3h (provisional estimate)**

---

## November 9, 2026 — CAD V2

I ended up slimming the pieces a little more and adding a steering component. I also caved and ended up using similar but smaller wheels like the kit. I still need to fix the motor mounting situation.

<img width="744" height="535" alt="CAD V2" src="https://github.com/user-attachments/assets/0a1cad53-99f0-414b-a592-a428d96377c5" />

**Total time spent: 3h**

---

## November 12, 2026 — CAD Improvements

I ended up taking inspiration from a YouTube video and improved my motor mount. It can tension the belt without the need for an idler. It took a bit to figure out, but it works great!

<img width="712" height="643" alt="Motor mount improvement" src="https://github.com/user-attachments/assets/0a789d82-c482-4c4a-bcd5-763aaa3a036c" />

<img width="386" height="330" alt="Motor mount detail" src="https://github.com/user-attachments/assets/9c243213-f9ad-4450-bc26-737fbc630ad5" />

**Total time spent: 2h**

---

## November 15, 2026 — CAD V3

After the first big draft, I wanted to slim the vehicle even more and lower the center of gravity. I also finally added the electronics to the CAD too.

<img width="859" height="565" alt="CAD V3" src="https://github.com/user-attachments/assets/670bcb93-827d-42a2-852b-6aec472a6366" />

**Total time spent: 3h**

---

## November 18, 2026 — Electronics

I ordered the electronics and tested them together. Now the boring part. CODE. ;(( I am not the best coder and especially not great with Arduino. Time to get to it.

I also started laying out the wiring for a diagram in the future.

<img width="1500" height="2000" alt="Electronics" src="https://github.com/user-attachments/assets/255eb633-d6ad-4e28-af6b-48f1db5bf417" />

**Total time spent: 2h**

---

## November 21, 2026 — Assembly

After many, many, MANY hours of CAD, I am finally starting to assemble. I started with cutting all of my carbon to size and the motor mount. I have to use TPU belts while I wait for the ones I ordered to come.

**Video of it running:** [Watch on Google Drive](https://drive.google.com/file/d/1CDlrmVedjU61YRMp5mefp6bdjOI59pzR/view?usp=drive_link)

<img width="1500" height="2000" alt="Assembly" src="https://github.com/user-attachments/assets/bb3802f2-a33e-498f-aff2-a159e2d6b4a1" />

**Total time spent: 5h**

---

## November 23, 2026 — Almost Finished Assembly

I finished most of the build and started writing some Arduino code with the help of GPT :) I have only started to get it moving, but not accurately. Time flies........

<img width="1139" height="2000" alt="Almost finished assembly" src="https://github.com/user-attachments/assets/80cc1ceb-da49-44cd-a2e1-7cf8b28ca56b" />

**Total time spent: 3h**

---

## November 25, 2026 — Scope

Added scope mount into CAD and still working on code. LOTS OF ITERATING. This code is difficult as I am going for accuracy. I have to figure out a lot of unit conversions and jazz.

<img width="581" height="372" alt="Scope mount" src="https://github.com/user-attachments/assets/e057c2ee-1604-42dd-8cc7-b8021000c948" />

<img width="2000" height="1500" alt="CAD detail" src="https://github.com/user-attachments/assets/16e3e55d-3e58-40ff-96dd-931936e24176" />

<img width="1500" height="2000" alt="CAD detail" src="https://github.com/user-attachments/assets/31d03154-49ac-473b-9f8e-408d6cb8185c" />

**Total time spent: 4h**

---

## November 27, 2026 — Tidying up CAD, Repo, Diagrams/Pictures

I didn't realize how long making a repo and diagrams would take. I should probably do it in chunks next time. I might add another encoder later on for better accuracy and ease of coding. Still haven't finished code :(

<img width="1009" height="754" alt="Documentation" src="https://github.com/user-attachments/assets/f4d49af0-3a5e-4da3-8b4e-f04694cf1ef1" />

<img width="908" height="510" alt="CAD and documentation" src="https://github.com/user-attachments/assets/525a3089-781a-40a3-aa9e-392e4cf0b818" />

**Total time spent: 2h**

---

## November 30, 2026 — Code That Is Semi-Decent 😍

With the help of Mr. GPT and Professor YouTube, I was able to write some code that is semi-decent. It still has some work cut out, but it is getting somewhere. :)

I also added a start button.

<img width="1856" height="915" alt="Arduino code" src="https://github.com/user-attachments/assets/dd290d9f-16db-4d63-b33e-e8a047e18466" />

**Total time spent: 3h**

---

## December 3, 2026 — Steering Mechanism: Caliper-Based Steering

I began developing a new steering mechanism that utilizes calipers to control the vehicle's direction. The design aims to provide precise and repeatable steering adjustments while keeping the mechanism compact and lightweight.

I incorporated the calipers into the CAD assembly and started working through the geometry and mounting requirements to ensure smooth operation without interfering with the rest of the vehicle.

I AM PLANNING TO BUILD THIS SOON.

<img width="444" height="390" alt="Caliper steering mechanism" src="https://github.com/user-attachments/assets/1a7007a3-6445-48f6-852a-4b87981f8ad0" />

<img width="762" height="998" alt="Caliper steering CAD" src="https://github.com/user-attachments/assets/b1ccb442-54bf-42f4-bd6f-d3fa4ef105e2" />

**Total time spent: 2h**
---

## December 10, 2026 — Complete CAD Redesign for the New Science Olympiad Season

After spending a pretty substantial amount of time working on the original vehicle, I decided it was time for a complete redesign. With the new Science Olympiad season coming up, I wanted to rethink the entire layout rather than continue making small changes to a design that was becoming increasingly difficult to work with.

I spent a long CAD session rebuilding the vehicle from the ground up. I reworked the chassis layout, component placement, mounting points, and overall geometry to create a more organized and practical design. I also focused on making the different mechanical systems fit together more cleanly, especially the steering components, drivetrain, and electronics.

One of the biggest goals was to make the vehicle more compact and better integrated. Instead of treating each component as its own separate problem, I wanted the entire assembly to work as one system. This meant reconsidering how everything was positioned and how the mechanical components interacted with each other.

The new design is a pretty significant departure from the original. There is still plenty of work to do, but I think this gives me a much better foundation going into the new season. Hopefully, this version will be easier to manufacture, assemble, adjust, and ultimately tune for accuracy.

Lots of CAD, lots of redesigning, and probably way too much time staring at Onshape. But definitely worth it.

<img width="530" height="472" alt="image" src="https://github.com/user-attachments/assets/ef424925-f084-465e-b62d-5641114e3982" />


**Total time spent: 5h**

---

## December 12, 2026 — Hardware Details, Heat-Set Inserts & Stopper Blocks

After finishing the major CAD redesign, I went back through the assembly and started refining some of the smaller details needed to make the vehicle actually buildable. I added locations for heat-set inserts throughout the design so that components can be securely fastened and removed without relying on screws threading directly into printed plastic.

I also designed and integrated stopper blocks into the assembly. These help define the mechanical limits of the moving components and provide more consistent positioning. Along with that, I spent time detailing the hardware, including fasteners, mounting points, and other small components that are easy to overlook but make a big difference during assembly.

This was mostly a refinement session rather than another major redesign, but it helped bring the CAD closer to a complete, manufacturable assembly. There are still some details to work through, but the overall design is coming together.

<img width="727" height="657" alt="image" src="https://github.com/user-attachments/assets/3132f125-e4d6-4cfa-8ca0-f66e04d38d7b" />

**Total time spent: 2h**

---

## December 13, 2026 — Battery Tray, Bottle Pusher & Tolerance Refinements

I continued refining the redesigned vehicle, focusing on a few components that needed more attention before moving further into manufacturing and assembly.

One of the main additions was a dedicated battery tray. I reworked the layout to give the battery a more defined mounting location while keeping it integrated with the rest of the chassis. I also redesigned the bottle pusher to improve its geometry and overall fit, making it more practical and reliable for the new Science Olympiad season.

A significant part of this session was dialing in tolerances throughout the assembly. I went back through the CAD and adjusted clearances, fits, and mounting interfaces so that the printed components and hardware would fit together properly. This is especially important for parts that need to move freely or line up precisely during assembly.

The design is starting to feel much more complete. Rather than just getting the overall shape figured out, I'm now working through the little details that will determine how well the actual vehicle performs.

<img width="777" height="616" alt="image" src="https://github.com/user-attachments/assets/4a84cbb4-6da4-40a3-b5ef-3da3db0e739d" />

**Total time spent: 3h**
---

## December 14, 2026 — Beginning Chassis Construction

After making significant progress on the CAD, I finally started transitioning from the digital design to the physical build. I began assembling the chassis, using the updated CAD as a reference for component placement, alignment, and overall geometry.

This is an exciting milestone because it is the first real step toward turning the redesigned vehicle into something tangible. I started working through the chassis structure and fitting the major components together, checking that the physical parts lined up with the design.

There will definitely be some adjustments as I move from CAD to the actual build, especially when it comes to tolerances and hardware fitment. Still, it's great to finally get started on the physical construction!
<img width="554" height="730" alt="image" src="https://github.com/user-attachments/assets/9c9bfdb2-db9b-4a1f-9586-c5b5ea0f6af5" />
<img width="552" height="729" alt="image" src="https://github.com/user-attachments/assets/d4e53936-db6d-487b-94d4-cee51eca4754" />
PAST
<img width="547" height="731" alt="image" src="https://github.com/user-attachments/assets/ab25d4ee-a536-400d-83ed-afd37eeec09d" />

**Total time spent: 2.5h**

---

## December 15, 2026 — Component Mounting & Initial Fitment Issues

I continued working on the physical assembly by mounting the components I already had available onto the chassis. This gave me a much better idea of how everything would fit together outside of CAD and helped me evaluate the actual layout.

As I started installing the components, I noticed a few issues with the CAD that weren't immediately obvious in the digital assembly. Some mounting locations and clearances needed adjustments, and a few areas of the design didn't translate perfectly to the physical parts.

This was a useful reality check. Even though the assembly looked good in Onshape, actually putting everything together revealed some things I need to go back and fix. I'll be making revisions to the CAD based on these fitment issues before continuing with the rest of the build.
<img width="550" height="729" alt="image" src="https://github.com/user-attachments/assets/c1918ae2-9fd3-4a2e-8500-948247e48dcc" />
<img width="969" height="732" alt="image" src="https://github.com/user-attachments/assets/ff4d5cf1-5b1a-4480-8cbf-ce0b1f731cd2" />
<img width="549" height="728" alt="image" src="https://github.com/user-attachments/assets/10d1d58c-ce43-4038-8025-48f7cf84e043" />

**Total time spent: 1h**
---

## December 16, 2026 — Hardware Installation & Initial Wiring

Continued assembling the vehicle and made some more progress on the physical build. I installed the heat-set inserts into the chassis and mounted the remaining components that I had available. This helped bring the assembly much closer to the intended CAD design and made the overall structure feel more complete.

Once the mechanical components were in place, I started working on the wiring. I began figuring out how to route the connections between the Arduino, motor driver, battery, and other electronics while keeping everything organized and accessible.

Wiring is definitely going to take some planning, especially with the limited space available on the chassis. I still have some connections and layout decisions to work through, but it's nice to finally be moving beyond CAD and into the electronics side of the build.
<img width="971" height="726" alt="image" src="https://github.com/user-attachments/assets/8f81540f-1f5f-47ba-a636-c7221eb0fa58" />
<img width="970" height="727" alt="image" src="https://github.com/user-attachments/assets/625b0ba5-d2c1-44b2-bae5-068e3317efb0" />
<img width="547" height="728" alt="image" src="https://github.com/user-attachments/assets/f477c5bb-43f7-4f96-94a7-7334b4773f17" />
<img width="970" height="723" alt="image" src="https://github.com/user-attachments/assets/df4fa9f5-1406-4168-b28c-14906a976280" />
<img width="547" height="725" alt="image" src="https://github.com/user-attachments/assets/38cf0b74-fafc-4b92-b82f-994812fd26d5" />

**Total time spent: 3h**
---

## December 17, 2026 — First Successful Run & New Code

Big milestone today: the redesigned vehicle finally runs! After all the CAD work, assembly, hardware installation, and wiring, I was finally able to get everything working together and see the vehicle move under its own power.

I also spent time developing and implementing a new version of the Arduino code to work with the updated mechanical and electronic setup. There is still quite a bit of tuning to do, particularly when it comes to getting the vehicle to travel the intended distance and maintain consistent performance.

Although it isn't quite where I want it to be yet, getting a successful run is a huge step forward. Now the focus shifts toward refining the code, adjusting the control parameters, and testing repeatedly to improve accuracy and repeatability.

The vehicle is officially alive! Now I just need to make it behave.
[https://drive.google.com/file/d/1a4HCvbg-Dk2I-9-ywsfdZOPbya-2asB-/view?usp=sharing](https://drive.google.com/drive/home)
<img width="4032" height="3024" alt="IMG_7866" src="https://github.com/user-attachments/assets/4f8ef9b5-395f-41a5-b35a-ae3bcc40b178" />



**Total time spent: 3**
