# Precision Electric Vehicle — Project Journal

A motorized car aimed at traveling a set distance and speed as accurately as possible.

---

## November 1, 2026 — Initial Design

Created initial sketches of the vehicle. Noted preexisting materials (main motor: JGB37-520 + Arduino Uno). Researching polyurethane with TPU or solid hubs. Lots of YouTube for inspiration and research.

<img width="1600" height="812" alt="image" src="https://github.com/user-attachments/assets/29bb190f-55bc-48e2-a029-1052783dd67b" />

**Total time spent: 2h**

---

## November 3, 2026 — Further Research on the Topic

I wanted to make this vehicle similar to a kit found on the internet. I made a few design changes, though. Instead of using a gear drive, the car will use belts and pulleys. I also opted to use a motor with a built-in encoder instead of separate items.

**Reference:** [Electric Champion Kit — Unphayzed](https://unphayzed.com/product/electric-champion-kit-2026-3d-printed-parts/)

<img width="2000" height="2000" alt="image" src="https://github.com/user-attachments/assets/92eeeb55-60ea-479b-9655-78e7ca61e005" />

**Total time spent: 2h**

---

## November 6, 2026 — First CAD Iteration

I made a quick Onshape draft, which was super thick and unoptimized. It used custom polyurethane wheels, which I deemed had too soft of a hub. The motor also had to be turned.

<img width="770" height="443" alt="image" src="https://github.com/user-attachments/assets/7d9868c8-cd69-412e-bf68-7fecad058917" />

**Total time spent: 3h (provisional estimate)**

---

## November 9, 2026 — CAD V2

I ended up slimming the pieces a little more and adding a steering component. I also caved and ended up using similar but smaller wheels like the kit. I still need to fix the motor mounting situation.

<img width="744" height="535" alt="image" src="https://github.com/user-attachments/assets/902297a7-d47c-435a-860c-a832b1ef0446" />

**Total time spent: 3h**

---

## November 12, 2026 — CAD Improvements

I ended up taking inspiration from a YouTube video and improved my motor mount. It can tension the belt without the need for an idler. It took a bit to figure out, but it works great!

<img width="712" height="643" alt="image" src="https://github.com/user-attachments/assets/df0c0511-a02a-48ef-b878-85a386cf3f62" />

<img width="386" height="330" alt="image" src="https://github.com/user-attachments/assets/a814ea6f-aee8-4cab-bb09-608dd3b0ab70" />

**Total time spent: 2h**

---

## November 15, 2026 — CAD V3

After the first big draft, I wanted to slim the vehicle even more and lower the center of gravity. I also finally added the electronics to the CAD too.

<img width="859" height="565" alt="image" src="https://github.com/user-attachments/assets/b70d8a0a-446a-42ee-a6e2-33b4d4e45198" />

**Total time spent: 3h**

---

## November 18, 2026 — Electronics

I ordered the electronics and tested them together. Now the boring part. CODE. ;(( I am not the best coder and especially not great with Arduino. Time to get to it.

I also started laying out the wiring for a diagram in the future.

<img width="1500" height="2000" alt="image" src="https://github.com/user-attachments/assets/2edd25d8-2647-4415-895d-963a92374954" />

**Total time spent: 2h**

---

## November 21, 2026 — Assembly

After many, many, MANY hours of CAD, I am finally starting to assemble. I started with cutting all of my carbon to size and the motor mount. I have to use TPU belts while I wait for the ones I ordered to come.

**Video of it running:** [Watch on Google Drive](https://drive.google.com/file/d/1CDlrmVedjU61YRMp5mefp6bdjOI59pzR/view?usp=drive_link)

<img width="1500" height="2000" alt="image" src="https://github.com/user-attachments/assets/a50162c7-59b0-4e95-be7f-f56518190e67" />

**Total time spent: 5h**

---

## November 23, 2026 — Almost Finished Assembly

I finished most of the build and started writing some Arduino code with the help of GPT :) I have only started to get it moving, but not accurately. Time flies........

<img width="1139" height="2000" alt="image" src="https://github.com/user-attachments/assets/c3eead54-e333-4cdf-9a7f-b556f143e337" />

**Total time spent: 3h**

---

## November 25, 2026 — Scope

Added scope mount into CAD and still working on code. LOTS OF ITERATING. This code is difficult as I am going for accuracy. I have to figure out a lot of unit conversions and jazz.

<img width="581" height="372" alt="image" src="https://github.com/user-attachments/assets/115d3744-9c14-4c11-af0b-bb53b65cb776" />

<img width="2000" height="1500" alt="image" src="https://github.com/user-attachments/assets/01817cb1-47f8-4e5e-9522-263cb42422fa" />

<img width="1500" height="2000" alt="image" src="https://github.com/user-attachments/assets/7b4d65ba-2f1f-4666-8e5e-2b85b286c4a4" />

**Total time spent: 4h**

---

## November 27, 2026 — Tidying up CAD, Repo, Diagrams/Pictures

I didn't realize how long making a repo and diagrams would take. I should probably do it in chunks next time. I might add another encoder later on for better accuracy and ease of coding. Still haven't finished code :(

<img width="1009" height="754" alt="image" src="https://github.com/user-attachments/assets/39826e0c-fd1c-4e09-93eb-a8f8b5d008db" />

<img width="908" height="510" alt="image" src="https://github.com/user-attachments/assets/a2242036-b7ca-423d-b3b2-e3666a7190a2" />

**Total time spent: 2h**

---

## November 30, 2026 — Code That Is Semi-Decent 😍

With the help of Mr. GPT and Professor YouTube, I was able to write some code that is semi-decent. It still has some work cut out, but it is getting somewhere. :)

I also added a start button.

<img width="1856" height="915" alt="image" src="https://github.com/user-attachments/assets/91bdff65-f662-4b03-b7e8-360884a7aff9" />

**Total time spent: 3h**

---

## December 3, 2026 — Steering Mechanism: Caliper-Based Steering

I began developing a new steering mechanism that utilizes calipers to control the vehicle's direction. The design aims to provide precise and repeatable steering adjustments while keeping the mechanism compact and lightweight.

I incorporated the calipers into the CAD assembly and started working through the geometry and mounting requirements to ensure smooth operation without interfering with the rest of the vehicle.

I AM PLANNING TO BUILD THIS SOON.

<img width="444" height="390" alt="image" src="https://github.com/user-attachments/assets/9d6dd4bc-c7b3-4703-92e0-2bd986d46153" />

<img width="762" height="998" alt="image" src="https://github.com/user-attachments/assets/62e2b13a-53cf-4032-8923-23a71bfafd66" />

**Total time spent: 2h**
---

## December 10, 2026 — Complete CAD Redesign for the New Science Olympiad Season

After spending a pretty substantial amount of time working on the original vehicle, I decided it was time for a complete redesign. With the new Science Olympiad season coming up, I wanted to rethink the entire layout rather than continue making small changes to a design that was becoming increasingly difficult to work with.

I spent a long CAD session rebuilding the vehicle from the ground up. I reworked the chassis layout, component placement, mounting points, and overall geometry to create a more organized and practical design. I also focused on making the different mechanical systems fit together more cleanly, especially the steering components, drivetrain, and electronics.

One of the biggest goals was to make the vehicle more compact and better integrated. Instead of treating each component as its own separate problem, I wanted the entire assembly to work as one system. This meant reconsidering how everything was positioned and how the mechanical components interacted with each other.

The new design is a pretty significant departure from the original. There is still plenty of work to do, but I think this gives me a much better foundation going into the new season. Hopefully, this version will be easier to manufacture, assemble, adjust, and ultimately tune for accuracy.

Lots of CAD, lots of redesigning, and probably way too much time staring at Onshape. But definitely worth it.

<img width="530" height="472" alt="image" src="https://github.com/user-attachments/assets/b87861aa-8dd1-40d9-9333-91eee10c0dbc" />


**Total time spent: 5h**

---

## December 12, 2026 — Hardware Details, Heat-Set Inserts & Stopper Blocks

After finishing the major CAD redesign, I went back through the assembly and started refining some of the smaller details needed to make the vehicle actually buildable. I added locations for heat-set inserts throughout the design so that components can be securely fastened and removed without relying on screws threading directly into printed plastic.

I also designed and integrated stopper blocks into the assembly. These help define the mechanical limits of the moving components and provide more consistent positioning. Along with that, I spent time detailing the hardware, including fasteners, mounting points, and other small components that are easy to overlook but make a big difference during assembly.

This was mostly a refinement session rather than another major redesign, but it helped bring the CAD closer to a complete, manufacturable assembly. There are still some details to work through, but the overall design is coming together.

<img width="727" height="657" alt="image" src="https://github.com/user-attachments/assets/a3b987e9-79e0-435f-afcc-b28332adbebf" />

**Total time spent: 2h**

---

## December 13, 2026 — Battery Tray, Bottle Pusher & Tolerance Refinements

I continued refining the redesigned vehicle, focusing on a few components that needed more attention before moving further into manufacturing and assembly.

One of the main additions was a dedicated battery tray. I reworked the layout to give the battery a more defined mounting location while keeping it integrated with the rest of the chassis. I also redesigned the bottle pusher to improve its geometry and overall fit, making it more practical and reliable for the new Science Olympiad season.

A significant part of this session was dialing in tolerances throughout the assembly. I went back through the CAD and adjusted clearances, fits, and mounting interfaces so that the printed components and hardware would fit together properly. This is especially important for parts that need to move freely or line up precisely during assembly.

The design is starting to feel much more complete. Rather than just getting the overall shape figured out, I'm now working through the little details that will determine how well the actual vehicle performs.

<img width="777" height="616" alt="image" src="https://github.com/user-attachments/assets/9aadbec4-480e-4a38-af67-2bab1b943ccc" />

**Total time spent: 3h**
---

## December 14, 2026 — Beginning Chassis Construction

After making significant progress on the CAD, I finally started transitioning from the digital design to the physical build. I began assembling the chassis, using the updated CAD as a reference for component placement, alignment, and overall geometry.

This is an exciting milestone because it is the first real step toward turning the redesigned vehicle into something tangible. I started working through the chassis structure and fitting the major components together, checking that the physical parts lined up with the design.

There will definitely be some adjustments as I move from CAD to the actual build, especially when it comes to tolerances and hardware fitment. Still, it's great to finally get started on the physical construction!

<img width="554" height="730" alt="image" src="https://github.com/user-attachments/assets/fcf77f42-20cb-47d0-9d5a-f58b868aafd8" />
<img width="552" height="729" alt="image" src="https://github.com/user-attachments/assets/8acbff9c-a8cc-46eb-bac9-07ac0bea9c20" />
<img width="547" height="731" alt="image" src="https://github.com/user-attachments/assets/b2124052-2e34-4116-88c2-716333e38326" />

**Total time spent: 2.5h**

---

## December 15, 2026 — Component Mounting & Initial Fitment Issues

I continued working on the physical assembly by mounting the components I already had available onto the chassis. This gave me a much better idea of how everything would fit together outside of CAD and helped me evaluate the actual layout.

As I started installing the components, I noticed a few issues with the CAD that weren't immediately obvious in the digital assembly. Some mounting locations and clearances needed adjustments, and a few areas of the design didn't translate perfectly to the physical parts.

This was a useful reality check. Even though the assembly looked good in Onshape, actually putting everything together revealed some things I need to go back and fix. I'll be making revisions to the CAD based on these fitment issues before continuing with the rest of the build.
<img width="550" height="729" alt="image" src="https://github.com/user-attachments/assets/3c145fb2-8e63-44d7-a6c9-df44dd5a1ed8" />
<img width="969" height="732" alt="image" src="https://github.com/user-attachments/assets/afd4e94a-3663-4900-85e4-5962e90c9a7a" />
<img width="549" height="728" alt="image" src="https://github.com/user-attachments/assets/ea33bcc7-e2f3-4d31-863b-3715bfc9fb68" />

**Total time spent: 1h**
---

## December 16, 2026 — Hardware Installation & Initial Wiring

Continued assembling the vehicle and made some more progress on the physical build. I installed the heat-set inserts into the chassis and mounted the remaining components that I had available. This helped bring the assembly much closer to the intended CAD design and made the overall structure feel more complete.

Once the mechanical components were in place, I started working on the wiring. I began figuring out how to route the connections between the Arduino, motor driver, battery, and other electronics while keeping everything organized and accessible.

Wiring is definitely going to take some planning, especially with the limited space available on the chassis. I still have some connections and layout decisions to work through, but it's nice to finally be moving beyond CAD and into the electronics side of the build.
<img width="971" height="726" alt="image" src="https://github.com/user-attachments/assets/b480a354-0a42-402c-8bfa-35da44cbc30e" />
<img width="970" height="727" alt="image" src="https://github.com/user-attachments/assets/f520feab-f47f-4974-a57f-d700046b187c" />
<img width="547" height="728" alt="image" src="https://github.com/user-attachments/assets/9e475c6f-6e22-4dbe-bee5-5a8c78b55c89" />
<img width="970" height="723" alt="image" src="https://github.com/user-attachments/assets/1e73732b-89b1-4f8a-b755-a59f69ef9fdd" />
<img width="547" height="725" alt="image" src="https://github.com/user-attachments/assets/af2df56f-5de8-4cb8-873f-5f08683f2c3b" />

**Total time spent: 3h**
---

## December 17, 2026 — First Successful Run & New Code

Big milestone today: the redesigned vehicle finally runs! After all the CAD work, assembly, hardware installation, and wiring, I was finally able to get everything working together and see the vehicle move under its own power.

I also spent time developing and implementing a new version of the Arduino code to work with the updated mechanical and electronic setup. There is still quite a bit of tuning to do, particularly when it comes to getting the vehicle to travel the intended distance and maintain consistent performance.

Although it isn't quite where I want it to be yet, getting a successful run is a huge step forward. Now the focus shifts toward refining the code, adjusting the control parameters, and testing repeatedly to improve accuracy and repeatability.

The vehicle is officially alive! Now I just need to make it behave.
[https://drive.google.com/file/d/1a4HCvbg-Dk2I-9-ywsfdZOPbya-2asB-/view?usp=sharing](https://drive.google.com/drive/home)



**Total time spent: 3**
