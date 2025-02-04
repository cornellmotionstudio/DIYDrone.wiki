# Quadcopter Pop-Up Workshop Ideas

### Workshop Goals  
**Main Goal**  

Get the students to build something that produces a measurable, satisfactory result. In our case, this is assembling either a **Dylan**, or a **Jackson** and flashing it with flight software. Then, the students can test out their drone using a 3D gimbal, or even fly it under our supervision depending on the number of students.


**Secondary Goals**  
- Learn overall drone system functioning, assembly, soldering, and software setup.  
- Connect quadcopter dynamics to MAE concepts.  

### Things to Prioritize for the Pop-Ups:
- Make the activity robust: Reduce failure points and streamline steps
  - For Ex: Dedicated computer for flashing Betaflight to prevent software setup delays
- Time constraints: With only a month available, prioritize existing resources and avoid creating unnecessary components
- Minimize complexity: Use pre-made materials where possible
- Optimize for the target audience: Assume no prior knowledge but leverage MAE-related concepts where relevant 


### Jackson or Dylan?

They are virtually identical hardware-wise so transitioning a Dylan into a Jackson and vice-versa should not be overly difficult. If we proceed with Jackson, it might be easier to pre-solder some parts of the PCB.

> [!NOTE] 
> How close to a final state/robust is Jackson? Can it reliably fly whilst attached to a gimbal?


## Proposed Activity 1: Drone Assembly 

> [!NOTE] 
> Students can be broken up into pairs, and 1 student can work on this part

- Have LEGO-like instructions from which students can assemble drone from
- Pre-sort parts into unique bins for each student
- Prepare 3D-printed frame parts

### 1. Frame Assembly (~ 30mins)
- Have students assemble the frame & attach motors

### 2. Soldering Motors to the ESC (~ 30mins - 1hr)
- Have students solder motors to the ESC
- Soldering crash course: Basics + continuity testing 
  - Helpful to have a soldering kit on which the students can practice
- Short-circuit prevention:  
  - Use [smoke-stoppers](https://www.amazon.com/VIFLY-ShortSaver-Electronic-Short-Circuit-Available/dp/B088TVVNVM?crid=315V1YFF7MSX4&dib=eyJ2IjoiMSJ9.0ml8ilXaR_BbyTbBuHwsfyBNviNog2e1qQ_rCm-0_rIfrVNN4SyVl7ucD49Zt6n6YKqhakLam5Oxr7lymBmEFOk1NdxEmcFnUQo_BxbD5yL7fFR0of6SboEKM9Mn92Vb2g9ZDv_ktvo0UZVL7FliiR8xiGijKoZEN-v2grrm1ikwzMsNDI6Kq4YHVt2KMbYOswaMo0Fk3NfC6jcH8dYQSl2ffDAIKDbpnkJznx4nH1WtWsjwbZfY5vSEAfOluNH-A99qaMOGd2y5J5iyPbYCrs3fBZxCuphV9FpHalkWFs01OBFjKymLX_J5yfJSGG-W4f9AOHvVx32oL3AI__jefCL1xSGk7o3jpLUM6iER7L5m8BNkeaKJJZ4HMUcgQ2CYeDTumHX2bqBJtyEA-MJ57EJgc1j-A5F-pPLaMSZWiCrPc8UHQH997mMeJY6lMu-R.fliacSj4rtfTZFvGw3gtoXlcg46sde-BpoxdZIqYR3A&dib_tag=se&keywords=smoke+stopper&qid=1738683286&sprefix=smoke+stopp%2Caps%2C126&sr=8-3#customerReviews)


## Proposed Activity 2 Jackson Version:

> [!NOTE] 
> The other student can work on this part

### 1. Soldering Components to PCB (~ 30-45 mins)
- Student can solder Pi Pico and IMU to PCB

### 2. Flashing Firmware (~ 15 mins)
- On lab desktop, students flash firmware onto Pi Pico

### 3. Binding Radio (~ 30-45 mins)
- **My only concern is how easy is it to bind the radio?/how bulletproof is this?**

## Proposed Activity 2 Dylan Version:

> [!NOTE] 
> The other student can work on this part

### 1. Setting Up Betaflight (~ 30-45 mins) 
- Quick overview of quadcopter aerodynamics  
- Pre-loaded firmware and configurations that work best from our findings 
- Cool to see gyroscope outputting data in real-time in betaflight & other sensors
- Students spin up motors to verify that they are spinning in the right direction

### 2. Connecting & Calibrating the Drone (~ 15 mins) 
- Connect drone to radio
- Verify the drone's radio is receiving signals in BetaFlight  
- Could have student assemble the gimbal if doing gimbal approach?

## Proposed Activity 3: Integrating Activity 1 & 2

> [!NOTE] 
> Students combine to work together on this part

### 1. Combining Activities 1 & 2 (~ 30mins - 1hr)
- Integrate parts from 1 & 2, leading to a completely assembled drone

### 2. End Result: Controlling the Drone (~ 15-30mins):
- Attach drone to a gimbal and have the students control it
- Or alternatively, have the students fly the drone (if Dylan) under supervision by one of us
  - Although I do not think that this is the best of ideas


### Preparation strategy: 
- We practice doing these activities twice:  
  - First time to document.  
  - Second time to time ourselves.  
- Scheduling: Best dates are March 3rd or 24th  